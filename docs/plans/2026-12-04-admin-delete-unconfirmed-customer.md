# Admin: niet-bevestigde klant verwijderen

## Context
In klantenbeheer (`/admin/customers`) staan ook accounts die nooit bevestigd zijn (Cognito-status
`UNCONFIRMED`), bijvoorbeeld door een tikfout in het e-mailadres of een afgebroken registratie. Een
admin moet zo'n account kunnen verwijderen. Bevestigde klanten vallen buiten scope: die verwijderen
hun eigen account via `/account/delete` (AVG Art. 17, met wachtwoord-herverificatie).

## Aanpak

### 1. Route — `app/routes/admin.py`
`POST /admin/customers/<email>/delete` → `delete_unconfirmed_customer(email)`:
- CSRF-check via `verify_csrf_token`, anders `400`.
- `cognito.get_user(email)`; onbekend → `404`.
- **Server-side check** op status `UNCONFIRMED`; anders foutmelding en terug naar de detailpagina.
  De knop verbergen is niet de beveiliging.
- `cognito.admin_delete_user(email)` (bestond al; IAM-permissie `cognito-idp:AdminDeleteUser` staat
  al in `terraform/main.tf`, dus geen Terraform-wijziging).
- `single_table.delete_user_profile(sub)` defensief (normaal een no-op: een niet-bevestigde gebruiker
  kan niet inloggen en dus geen profiel hebben).
- Succesmelding en redirect naar `/admin/customers`.
- Toegang alleen voor admins via de bestaande `require_admin`-gate (404 voor anderen).

### 2. Template — `app/templates/admin/customer_detail.html`
Alleen bij status `UNCONFIRMED`: een blok met uitleg, een verplichte bevestigings-checkbox en een
rode knop "Account verwijderen". Bewust **geen** JavaScript-`confirm()`: de Content-Security-Policy
(`app/main.py`) staat geen inline event handlers toe; de `required`-checkbox werkt zonder JS.

### 3. Docstring `cognito.admin_delete_user`
Aangevuld met het tweede gebruik (admin-opruiming) en waarom daar geen wachtwoord nodig is.

## Tests — `tests/integration/test_admin_customers.py`
1. Admin verwijdert een niet-bevestigde klant → redirect, account weg uit Cognito en uit de lijst.
2. Verwijderknop alleen zichtbaar bij een niet-bevestigde klant.
3. Verwijderen van een bevestigde klant wordt geweigerd; account blijft bestaan.
4. Ontbrekend CSRF-token → `400`.
5. Niet-admin → `404`.

## Verificatie
- `uv run pytest tests/integration` (149 passed, 1 xfailed).
- Handmatig lokaal: registreer zonder te bevestigen, log in als admin, open de klant, vink de
  bevestiging aan, verwijder en controleer de klantenlijst.
