# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/search/company-search.spec.ts >> shows pagination
- Location: ui/tests/search/company-search.spec.ts:47:5

# Error details

```
Error: expect(locator).toBeAttached() failed

Locator: locator('[data-test="company"]').first()
Expected: attached
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "toBeAttached" locator('[data-test="company"]').first() with timeout 60000ms
  - waiting for locator('[data-test="company"]').first()

```

```yaml
- banner:
  - img
  - textbox "Search form":
    - /placeholder: Wonach suchen Sie?
  - button "Search":
    - img
  - button "Angebotsanfrage":
    - img
    - text: Angebotsanfrage
  - button "Anfragenportal":
    - img
    - text: Anfragenportal
  - button "Werden Sie Lieferant":
    - img
    - text: Werden Sie Lieferant
  - button:
    - img
  - button "account Anmelden":
    - img "account"
    - text: Anmelden
  - button "DE"
- heading "Es ist ein Fehler aufgetreten" [level=1]
- paragraph: Ein interner Fehler ist aufgetreten oder Ihre Internetverbindung ist instabil.
- paragraph:
  - text: Bitte nutzen Sie die Suche oder klicken Sie
  - link "hier":
    - /url: /
  - text: ", um die Startseite aufzurufen"
- heading "Die App ist da!" [level=2]
- text: Nutzen Sie unsere verbesserte Anbietersuche oder erstellen Sie Ihre Anfragen jetzt auch mobil mit der neuen wlw-App für Einkäufer.
- heading "Jetzt im App Store herunterladen" [level=3]
- link "Apple Store":
  - /url: https://wlw.test-app.link/websiteCSERPBanner?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fde%2Fapp%2Fwer-liefert-was-wlw%2Fid1531873496%3Fl%3Dde
  - img "App Store"
- link "Google Play Store":
  - /url: https://wlw.test-app.link/websiteCSERPBanner?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.wlw%26hl%3Dde
  - img "Google Play"
- contentinfo:
  - img
  - text: Newsletter für Einkäufer abonnieren und informiert bleiben.
  - textbox "Ihre E‑Mail‑Adresse"
  - link "Abonnieren":
    - /url: https://mail.wlw.com/newsletter-registrierung?email=&visable_lead_source=Buyer_wlw_subscribe_bar
  - text: Beginnen Sie mit
  - img
  - text: Heute. Nutzen Sie das volle Potenzial des führenden B2B-Marktplatzes der DACH-Region. Starten Sie jetzt kostenlos.
  - button "Firma eintragen":
    - img
    - text: Firma eintragen
  - button "Schalten Sie unsere exklusiven Vorteile frei":
    - img
    - text: Schalten Sie unsere exklusiven Vorteile frei
  - button "account Anmelden":
    - img "account"
    - text: Anmelden
  - text: "Laden Sie unsere App aus den App-Stores herunter:"
  - link:
    - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fde%2Fapp%2Fwer-liefert-was-wlw%2Fid1531873496%3Fl%3Dde
    - img
  - link:
    - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.wlw%26hl%3Dde
    - img
  - text: Für Einkäufer
  - list:
    - listitem:
      - link "Angebotsanfrage":
        - /url: /de/rfq
    - listitem:
      - link "Inside Business":
        - /url: https://www.wlw.de/de/inside-business/start
    - listitem:
      - link "Hilfe-Center für Einkäufer":
        - /url: https://hilfe.wlw.de/einkaeufer
  - text: Für Anbieter
  - list:
    - listitem:
      - link "Firma eintragen":
        - /url: /de/supplier-registration
    - listitem:
      - link "Visable Online Marketing":
        - /url: https://www.visable.com/de_de/online-marketing
    - listitem:
      - link "Hilfe-Center für Anbieter":
        - /url: https://hilfe.wlw.de/de/anbieter
    - listitem:
      - link "Anbieter Erfolgsgeschichten":
        - /url: https://www.wlw.de/de/inside-business/fuer-lieferanten/erfolgsstorys
  - text: Mehr über Visable
  - list:
    - listitem:
      - link "Presse":
        - /url: https://www.visable.com/de_de/ueber-uns/presse
    - listitem:
      - link "Kontakt":
        - /url: https://www.visable.com/de_de/kontakt
    - listitem:
      - link "Karriere":
        - /url: https://www.visable.com/de_de/karriere
    - listitem:
      - link "Über uns":
        - /url: https://www.visable.com/de_de/ueber-uns
  - text: Vertrauen und Partner
  - link "BME Zertifiziert mit dem BME-Gütesiegel":
    - /url: https://www.bme.de/services/siegel/Anbietersuche-wlw
    - img "BME"
    - text: Zertifiziert mit dem BME-Gütesiegel
  - text: Diese Website ist durch reCAPTCHA geschützt
  - img
  - text: Partner des Marktplatzes
  - link "linkedin":
    - /url: https://www.linkedin.com/company/wer-liefert-was-gmbh
    - img "linkedin"
  - link:
    - /url: https://www.facebook.com/werliefertwas
    - img
  - link:
    - /url: https://www.youtube.com/user/werliefertwasde
    - img
  - link:
    - /url: https://x.com/wlw_vonvisable
    - img
  - list:
    - listitem:
      - link "Allgemeine Geschäftsbedingungen":
        - /url: /de/unternehmen/rechtliche-hinweise/agb
    - listitem:
      - link "Allgemeine Bedingungen für die Nutzung":
        - /url: /de/unternehmen/rechtliche-hinweise/nutzungsbedingungen
    - listitem:
      - link "Datenschutzbestimmungen":
        - /url: /de/unternehmen/rechtliche-hinweise/datenschutz
    - listitem:
      - link "Impressum":
        - /url: /de/unternehmen/rechtliche-hinweise/impressum
```

# Test source

```ts
  1  | import { expect, type Locator, type Page } from '@playwright/test';
  2  | import { buyerPages } from '../../../config/buyer-pages';
  3  | import type { ProductFamily } from '../../../config/platforms';
  4  | import { dismissCookieBanner } from '../../../fixtures/staging-traps';
  5  | 
  6  | /**
  7  |  * Static company search results page (CSERP) — port of Cypress `WlwCserpPage` / `EpCserpPage`.
  8  |  * Both staging frontends render the same `data-test` contract.
  9  |  */
  10 | export class CompanySearchPage {
  11 |   constructor(
  12 |     private readonly page: Page,
  13 |     private readonly product: ProductFamily,
  14 |   ) {}
  15 | 
  16 |   breadcrumbs(): Locator {
  17 |     return this.page.locator('[data-test="breadcrumbs"]').first();
  18 |   }
  19 | 
  20 |   resultContainer(): Locator {
  21 |     return this.page.locator('[data-test="search-results"]').first();
  22 |   }
  23 | 
  24 |   companyCards(): Locator {
  25 |     return this.page.locator('[data-test="company"]');
  26 |   }
  27 | 
  28 |   companyNames(): Locator {
  29 |     return this.page.locator('[data-test="company-name"]');
  30 |   }
  31 | 
  32 |   filterControls(): Locator {
  33 |     return this.page.locator(
  34 |       '[data-test="filter-top-item"], [data-test="location-filter"], [data-test="filter-location"]',
  35 |     );
  36 |   }
  37 | 
  38 |   pagination(): Locator {
  39 |     return this.page.locator('[data-test="pagination"]').first();
  40 |   }
  41 | 
  42 |   firstCard(): Locator {
  43 |     return this.companyCards().first();
  44 |   }
  45 | 
  46 |   cardActions(): Locator {
  47 |     return this.firstCard().locator('[data-test="contact-button"], [data-test="portfolio-button"]');
  48 |   }
  49 | 
  50 |   async open(path: string = buyerPages(this.product).companySearch): Promise<void> {
  51 |     await this.page.goto(path, { waitUntil: 'domcontentloaded' });
  52 |     await dismissCookieBanner(this.page);
> 53 |     await expect(this.companyCards().first()).toBeAttached({ timeout: 60_000 });
     |                                               ^ Error: expect(locator).toBeAttached() failed
  54 |   }
  55 | }
  56 | 
```