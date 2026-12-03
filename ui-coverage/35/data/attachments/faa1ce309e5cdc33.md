# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/product/showroom-domain-smoke.spec.ts >> Showroom domain smoke (wlw) >> loads showroom on Austria (https://www.wlw-staging.at)
- Location: ui/tests/product/showroom-domain-smoke.spec.ts:15:11

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('[data-test="breadcrumbs"]').first()
Expected: visible
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('[data-test="breadcrumbs"]').first() with timeout 60000ms
  - waiting for locator('[data-test="breadcrumbs"]').first()
    - waiting for "https://www.wlw-staging.at/de/showroom/cnc" navigation to finish...
    - navigated to "https://www.wlw-staging.at/de/showroom/cnc"

```

```yaml
- banner:
  - img
  - textbox "Search form":
    - /placeholder: ""
  - text: kabel und stecker sandwichplatten wand 20 mm snow globe kabel und stecker
  - button "Search"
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
  - button "AT"
- heading "Es ist ein Fehler aufgetreten" [level=1]
- paragraph: Ein interner Fehler ist aufgetreten oder Ihre Internetverbindung ist instabil.
- paragraph:
  - text: Bitte nutzen Sie die Suche oder klicken Sie
  - link "hier":
    - /url: /
  - text: ", um die Startseite aufzurufen"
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
  7  |  * Product listing screen shared by CPV (`/showroom-cate/`) and Showroom (`/showroom/`).
  8  |  * Cypress kept two byte-identical POMs; here one screen takes the path from `config/buyer-pages.ts`.
  9  |  */
  10 | export class ProductListingPage {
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
  21 |     return this.page.locator('[data-test="product-search-results"]').first();
  22 |   }
  23 | 
  24 |   productCards(): Locator {
  25 |     return this.page.locator('[data-test="product"]');
  26 |   }
  27 | 
  28 |   productNames(): Locator {
  29 |     return this.page.locator('[data-test="product-name"]');
  30 |   }
  31 | 
  32 |   companyNames(): Locator {
  33 |     return this.page.locator('[data-test="company-name"]');
  34 |   }
  35 | 
  36 |   filterControls(): Locator {
  37 |     return this.page.locator(
  38 |       '[data-test="multi-checkbox-filter-item"], [data-test="location-filter"], [data-test="detect-location"], [data-test="filter-sorting"]',
  39 |     );
  40 |   }
  41 | 
  42 |   pagination(): Locator {
  43 |     return this.page.locator('[data-test="pagination"]').first();
  44 |   }
  45 | 
  46 |   quotesEntry(): Locator {
  47 |     return this.page.locator('[data-test="quotes-entry"]').first();
  48 |   }
  49 | 
  50 |   firstProductCard(): Locator {
  51 |     return this.productCards().first();
  52 |   }
  53 | 
  54 |   /** Card content overlays the anchor, so the click is forced (Cypress forced it too). */
  55 |   firstProductLink(): Locator {
  56 |     return this.firstProductCard().locator('a[href]').first();
  57 |   }
  58 | 
  59 |   /** Accepts a relative path (product staging host) or an absolute domain-smoke URL. */
  60 |   async open(pathOrUrl: string = buyerPages(this.product).showroom): Promise<void> {
  61 |     await this.page.goto(pathOrUrl, { waitUntil: 'domcontentloaded' });
  62 |     await dismissCookieBanner(this.page);
> 63 |     await expect(this.breadcrumbs()).toBeVisible({ timeout: 60_000 });
     |                                      ^ Error: expect(locator).toBeVisible() failed
  64 |   }
  65 | 
  66 |   /**
  67 |    * Listing cards open the PDP in a new tab (`target="_blank"`), so the popup is returned.
  68 |    * Card content overlays the anchor, hence the forced click (Cypress forced it too).
  69 |    */
  70 |   async openFirstProduct(): Promise<Page> {
  71 |     const link = this.firstProductLink();
  72 |     await link.scrollIntoViewIfNeeded();
  73 |     const [popup] = await Promise.all([
  74 |       this.page.waitForEvent('popup'),
  75 |       // eslint-disable-next-line playwright/no-force-option -- click is covered by a staging overlay
  76 |       link.click({ force: true }),
  77 |     ]);
  78 |     await popup.waitForLoadState('domcontentloaded');
  79 |     return popup;
  80 |   }
  81 | }
  82 | 
```