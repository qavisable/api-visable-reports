# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/search/company-search.spec.ts >> shows company search results
- Location: ui/tests/search/company-search.spec.ts:24:5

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
    - waiting for "https://www.europages-staging.de/en/search/cnc" navigation to finish...
    - navigated to "https://www.europages-staging.de/en/search/cnc"

```

```yaml
- banner:
  - img
  - textbox "Search form":
    - /placeholder: What are you looking for?
  - button "Search":
    - img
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
- heading "An error has occurred" [level=1]
- paragraph: An internal error has occured or your internet connection is unstable.
- paragraph:
  - text: Please use the search or click
  - link "here":
    - /url: /
  - text: to go to the homepage
- heading "The europages app is here!" [level=2]
- text: Use our improved supplier search or create inquiries on the go with the new europages app.
- heading "Download in the App Store" [level=3]
- link "Apple Store":
  - /url: https://europages.test-app.link/websiteCSERPBanner?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Feuropages-b2b-sourcing%2Fid6459474480%3Fl%3Den
  - img "App Store"
- link "Google Play Store":
  - /url: https://europages.test-app.link/websiteCSERPBanner?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.ep%26hl%3Den
  - img "Google Play"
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