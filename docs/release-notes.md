# Release notes

Elke wijziging aan de webshop staat hier, nieuwste bovenaan. Grotere wijzigingen hebben daarnaast
een eigen plan-document in [`docs/plans/`](plans/).

## 2026-12-04 — Admin kan niet-bevestigde klantaccounts verwijderen

- In klantenbeheer toont de detailpagina van een klant met status `UNCONFIRMED` nu een knop
  **Account verwijderen** (met verplichte bevestigings-checkbox).
- Verwijderen kan alleen voor accounts die nooit bevestigd zijn; dit wordt server-side gecontroleerd.
  Bevestigde klanten verwijderen hun account zelf via *Mijn account*.
- Geen infrastructuurwijziging nodig (de benodigde Cognito-permissie bestond al).
- Documentatie: release notes (dit document) en plan-documenten in `docs/plans/` geïntroduceerd. Het
  eerdere plan voor klantaccounts, Cognito en de admin-backoffice is verplaatst naar
  [`plans/2026-10-01-customer-accounts-cognito-admin-backoffice.md`](plans/2026-10-01-customer-accounts-cognito-admin-backoffice.md).

Plan: [`plans/2026-12-04-admin-delete-unconfirmed-customer.md`](plans/2026-12-04-admin-delete-unconfirmed-customer.md)
