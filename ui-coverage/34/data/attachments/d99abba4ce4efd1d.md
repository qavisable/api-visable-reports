# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/product/category-listing.spec.ts >> navigates away from the CPV when clicking the first product
- Location: ui/tests/product/category-listing.spec.ts:47:5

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
    - waiting for "https://www.europages-staging.de/en/showroom-cate/metal%20and%20metal%20products-100068" navigation to finish...
    - navigated to "https://www.europages-staging.de/en/showroom-cate/metal%20and%20metal%20products-100068"

```

```yaml
- banner:
  - img
  - textbox "Search form":
    - /placeholder: ""
  - text: wholesale bale clothing reinforcing steel disposable wooden cutlery wholesale bale clothing
  - button "Search"
  - button "Get quotes":
    - img
    - text: Get quotes
  - button "Request Hub":
    - img
    - text: Request Hub
  - button "Become a supplier":
    - img
    - text: Become a supplier
  - button:
    - img
  - button "account Sign in":
    - img "account"
    - text: Sign in
  - button "DE"
  - text: We prioritize suppliers and products that deliver to your country (
  - strong: Germany
  - text: ). To change this, please change your country.
  - button "Keep"
  - button "Change"
- heading "An error has occurred" [level=1]
- paragraph: An internal error has occured or your internet connection is unstable.
- paragraph:
  - text: Please use the search or click
  - link "here":
    - /url: /
  - text: to go to the homepage
- contentinfo:
  - text: Start with
  - img
  - text: today. Use the full potential of Europe's leading B2B marketplace. Start now for free.
  - button "List my company":
    - img
    - text: List my company
  - button "Unlock our exclusive benefits":
    - img
    - text: Unlock our exclusive benefits
  - button "account Sign in to account":
    - img "account"
    - text: Sign in to account
  - text: "Download our app from the App stores:"
  - link "Download_on_the_App_Store_Badge_US-UK_RGB_blk_4SVG_092917":
    - /url: https://europages.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Feuropages-b2b-sourcing%2Fid6459474480%3Fl%3Den
    - img "Download_on_the_App_Store_Badge_US-UK_RGB_blk_4SVG_092917"
  - link:
    - /url: https://europages.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.ep%26hl%3Den
    - img
  - text: For Buyers
  - list:
    - listitem:
      - link "Request for Quotes":
        - /url: /en/rfq
    - listitem:
      - link "Inside Business":
        - /url: https://www.europages.co.uk/inside-business/start
    - listitem:
      - link "Help Center for Buyers":
        - /url: https://help.europages.com/en/purchaser
    - listitem:
      - link "Buyers Success Stories":
        - /url: https://www.europages.co.uk/inside-business/introduction-to-europages/interviews
  - text: For Suppliers
  - list:
    - listitem:
      - link "List your company":
        - /url: /en/supplier-registration
    - listitem:
      - link "Visable Media Services":
        - /url: https://www.visable.com/en_int/online-marketing
    - listitem:
      - link "Help Center for Suppliers":
        - /url: https://help.europages.com/en/supplier
    - listitem:
      - link "Suppliers Success Stories":
        - /url: https://www.europages.co.uk/inside-business/introduction-to-europages/customer-testimonial
  - text: More about Visable
  - list:
    - listitem:
      - link "Press":
        - /url: https://www.visable.com/en_int/about-us/press
    - listitem:
      - link "Contact":
        - /url: https://www.visable.com/en_int/contact-us
    - listitem:
      - link "Career":
        - /url: https://www.visable.com/en_int/career
    - listitem:
      - link "About us":
        - /url: https://www.visable.com/en_int/about-us
  - text: Trust and partners
  - link "BME Certified with BME Seal of Approval":
    - /url: https://www.bme.de/services/siegel/anbietersuche-europages
    - img "BME"
    - text: Certified with BME Seal of Approval
  - text: This site is protected by reCAPTCHA
  - img
  - text: Partner of the marketplace
  - link "linkedin":
    - /url: https://www.linkedin.com/company/europages
    - img "linkedin"
  - link:
    - /url: https://www.facebook.com/europages
    - img
  - link:
    - /url: https://www.youtube.com/user/europagesvideo
    - img
  - link:
    - /url: https://x.com/europages
    - img
  - list:
    - listitem:
      - link "General Conditions of Use":
        - /url: https://www.europages.co.uk/company/legal-notice/terms-of-use
    - listitem:
      - link "Privacy policy":
        - /url: https://www.europages.co.uk/company/legal-notice/privacy-policy-1
    - listitem:
      - link "Privacy notice":
        - /url: https://www.europages.co.uk/company/legal-notice/privacy-notice
    - listitem:
      - link "Cookie policy":
        - /url: https://www.europages.co.uk/company/legal-notice/cookie-policy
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