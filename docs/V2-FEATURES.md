# Requested V2 features

V2 is merged into main and the website is published. Android export and the
owner's import were validated. A stable signed APK is available; native Google
acceptance remains pending. The table below records the original development
checklist. No automatic production data migration occurred.

| Request | Implementation | Remaining validation |
|---|---|---|
| Personal accounts for up to ten users | Firebase uid isolation, owner rules, session-scoped keys and shared collection subscriptions | Actual production rules and accounts before cutover |
| Custom banks | Create/rename accounts and change their colors; stable references across historical transactions | User acceptance |
| Light mode | Light/dark toggle available from login onwards, persistent device preference, semantic colors for all screens and chart tooltips | Physical Android |
| History name search | Accent/case-insensitive multi-word description search combined with existing filters; no effect on export/chart data | User acceptance |
| Old application export import | XLSX/CSV picker, validation, bank mapping, preview, confirmation and create-only encrypted writes | Rehearse with the owner's actual export privately |
| Android export | Browser download and file sharing plus Android native document save/share | Firebase Android setup, release signing and actual device checks |
| Calculations in amount fields | +, -, multiplication, division, parentheses, French decimals, exact final cent rounding; add and edit forms | User acceptance |

## Import behavior

The UI import consumes the **plain Excel export from V1** (Type, Montant, Banque, Catégorie, Description, Date), not a Firestore encrypted backup. It can populate an already-configured V2 vault using its current encryption key. The separate migration tool preserves a complete encrypted V1 vault, including its original crypto settings. Choose one route; do not blindly perform both.

No source file or existing transaction is modified. The user explicitly confirms an import preview. Invalid records block the entire import; blank rows are ignored, formulas rejected, unknown categories become `Non classé`. UTF-8 and Windows-1252 CSV are supported; dates may be French, ISO days or Excel serial dates. No history date range is dropped. Files over 10 MB or sheets over 50,000 rows/50 columns are rejected rather than truncated.

Identical rows use occurrence counts so two identical legitimate transactions in the same file can be preserved. Existing identical transactions are skipped by content; known import IDs remain skipped even after editing. Deterministic IDs and read-before-create transactions permit resuming partially completed batches without overwriting records. Batches hold at most 100 documents, with accounts/categories created before transactions. Imports can be partially committed on network failure; the UI says so and permits retry. Do not delete imported records to resume an import.

Without transaction IDs in the V1 Excel format, an identical new real-world transaction cannot be distinguished from an already imported transaction. The preview explicitly reports skipped rows. Imported dates have day precision because the V1 export only contains calendar dates. Bank mapping is important: mapping the same source to a different destination treats those as different transactions.

No quota-based cap of ten users is enforced; ten is the intended audience, not a Firebase authorization rule. Firestore reads/storage must still be observed with actual usage. Historical data is kept intact.

The import reader uses the [official SheetJS distribution](https://docs.sheetjs.com/docs/getting-started/installation/nodejs/), since the registry version previously used by the app was older. Other existing dependency audit alerts are not all resolved by this change.

## Email accounts

Email/password signup, sign-in, address verification and password-reset requests work with any email provider. Verification precedes vault setup. Existing Google sign-in remains available. Account passwords and vault passphrases are separate; resetting the former does not recover the latter. Firebase's hosted action page handles verification/reset links, then the user returns to the app. Enable the Email/Password provider in Firebase Console before release, configure password policy (at least 12 characters), French mail templates, authorized domains and email enumeration protection. Test actual message delivery before inviting users. Production activation is not performed by the code change.

For an existing Google account, use its same address and “Mot de passe oublié” to establish email/password access; do not create another user or move records based only on a typed email address. The automated emulator test checks that this flow keeps the same uid. Confirm this once in the release acceptance environment as well.

## Poulpécule identity and transfer compatibility

The supplied Poulpécule logo is used in the web header, login/unlock, PWA metadata and Android icon/splash. Light and dark palettes use forest/leaf greens, rounded cards and a four-item navigation. Accounts, categories and theme controls live in Settings. The theme preference persists across reloads.

The actual legacy workbook revealed a third operation type, `Transfert`, with a `BanqueDest` column. Transfers remain single records; imports map both accounts and reject missing/same destinations. Balances and full-history graphs debit the source and credit the destination, while transfers do not count as income or expenditure. Editing, account filtering, export and comparison preserve the destination. Existing income/expense import IDs remain unchanged. The private workbook was validated offline: 387 records including 13 transfers, with an identical export/reimport comparison. It is not stored in git and was not written to Firebase by this validation.

## Configurable budget and dashboard

Categories can be assigned to Charges, Épargne, Plaisirs, savings withdrawal or outside-budget. Existing recognizable names are inferred until explicitly overridden; new vaults receive the three default categories. Transfers assigned to a budget group count once as allocations. Savings withdrawals reduce net savings and are excluded from revenue when represented as incoming funds. Unclassified expenses are reported separately, never silently added to another group.

The legend uses percentage of period income and strict comparisons on cent amounts: savings >20%, pleasures <30%, charges <50%. Equality fails the target. With no positive income, percentages and target status are unavailable. The section stays visible for empty periods. The donut shows only positive group amounts; negative net savings remains in the legend.

Accounts and categories sort naturally in French. Dashboard card order and the optional trend values are encrypted under the user's config/dashboard document. Trend regression uses one closing point per day and elapsed time over all available history; the summary shows fitted value at the latest date and change per average month (30.4375 days). It is not a forecast. The theme preference remains device-local, now supporting live system changes. Eight named preset colors supplement the custom color selector.

## Dépenses remboursées

Dans Historique → Modifier, une **Sortie** peut être marquée « Dépense remboursée » avec la date du remboursement et la personne ou l'organisme qui a remboursé (texte libre, les noms déjà utilisés sont proposés).

- Par défaut, la dépense est remboursée **en entier** et **compte pour 0** : solde du compte, variation mensuelle, courbes, total des sorties, Charges et Plaisirs. Son montant d'origine reste enregistré et affiché (barré) dans l'historique.
- Depuis la 2.1.4, un **montant remboursé** peut être précisé (valeur ou calcul, comme le montant d'une dépense) : seule la part non remboursée compte alors partout (ex. 50 € dépensés, 30 € remboursés → 20 € comptés). Le laisser vide, ou saisir le montant total, signifie « remboursée en entier ». Il ne peut pas dépasser la dépense.
- Le remboursement reçu ne doit donc **pas** être saisi en plus comme une Entrée, sinon il serait compté deux fois.
- Données : `reimbursedAt` (AAAA-MM-JJ), `reimbursedBy` et, pour un remboursement partiel seulement, `reimbursedAmount`, chiffrés comme le reste de la transaction ; absents quand la dépense n'est pas remboursée. Seule une Sortie peut en avoir.
- Excel : trois colonnes `RemboursementDate`, `RemboursementPar` et `RemboursementMontant` en fin d'onglet Transactions. Date et personne se renseignent ensemble ; le montant est facultatif (vide = en entier) et exige les deux autres. Les exports 2.1.2 (11 colonnes) et 2.1.3 (13 colonnes) restent importables ; un fichier avec une colonne isolée en trop est refusé.

## Dates et fuseaux horaires

- Une opération est enregistrée à minuit UTC du jour choisi : c'est un **jour**, pas un instant. Il se lit toujours en UTC (`src/domain/calendar.js`), jamais avec `getMonth()` ou `toLocaleDateString()` sans `timeZone`, sinon changer de fuseau (ex. Paris → New York) décale les opérations de la veille et les fait changer de mois.
- Seule la date « aujourd'hui » (valeur par défaut des formulaires, mois affiché au démarrage, périodiques à générer) suit l'horloge locale de l'appareil.
- Ce jour est relu chaque minute et au retour dans l'application (`DataProvider`, 2.1.7) : passé minuit ou après un changement de fuseau, les périodiques du nouveau jour sont générées sans redémarrer.
- `npm test` rejoue les tests de dates sous plusieurs fuseaux (`npm run test:tz`).

## Suppression d'une occurrence périodique (2.1.6)

- Une transaction générée par une périodicité se supprime dans l'Historique comme les autres, après confirmation. Seule cette occurrence disparaît : la règle (active ou en pause, dates, montant) n'est pas modifiée, et les soldes et statistiques sont recalculés sans elle. Arrêter, mettre en pause ou supprimer la règle reste l'affaire de Paramètres → Périodiques.
- Le jour supprimé est mémorisé dans la règle (champ chiffré `skippedDays`, liste de jours AAAA-MM-JJ) ; sans cela, la génération automatique recréerait l'occurrence (identifiant déterministe `periodic_<règle>_<jour>`) au lancement suivant. Le jour retenu est celui de l'occurrence (`recurringOccurrence`), même si la date de la transaction a été modifiée à la main. La mémoire est écrite avant la suppression ; si celle-ci échoue, la transaction reste affichée.
- Modifier une règle conserve ses jours ignorés. Supprimer la règle les supprime avec elle.
- Excel : l'onglet « Transactions périodiques » a une 14e colonne facultative `JoursIgnorés` (jours séparés par « ; ») pour qu'une restauration ne ressuscite pas les occurrences supprimées. Les exports de 13 colonnes (≤ 2.1.5) restent importables.
