# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/requests/qdr-popup-cr.spec.ts >> QDR popup — QDR-FU-CR >> 1257 — logged-in long QDR→RFQ form in popup
- Location: ui/tests/requests/qdr-popup-cr.spec.ts:61:7

# Error details

```
Error: contact supplier button did not render on /en/products?q=ANYTHERM+AG
```

# Page snapshot

```yaml
- heading "503 Service Temporarily Unavailable" [level=1] [ref=f3e3]
```

# Test source

```ts
  1  | import type { Page } from '@playwright/test';
  2  | import { QDR_POPUP_PSERP_COMPANY, QDR_POPUP_PSERP_PATH } from '../../config/qdr-popup';
  3  | import { dismissCookieBanner } from '../../fixtures/staging-traps';
  4  | import { ContactSupplierDrawer } from '../pages/requests/contact-supplier-drawer.page';
  5  | 
  6  | export async function openPserpQdrDrawer(
  7  |   page: Page,
  8  |   path = QDR_POPUP_PSERP_PATH,
  9  | ): Promise<ContactSupplierDrawer> {
  10 |   const drawer = new ContactSupplierDrawer(page);
  11 |   const contactName = /contact supplier|firma kontaktieren|kontaktieren/i;
  12 |   const contact = page.getByRole('button', { name: contactName }).first();
  13 |   // The PSERP result card occasionally renders without the contact button; reload before giving up.
  14 |   let rendered = false;
  15 |   for (let attempt = 0; attempt < 3; attempt += 1) {
  16 |     await page.goto(path, { waitUntil: 'domcontentloaded' });
  17 |     await dismissCookieBanner(page);
  18 |     rendered = await contact
  19 |       .waitFor({ state: 'visible', timeout: 45_000 })
  20 |       .then(() => true)
  21 |       .catch(() => false);
  22 |     if (rendered) break;
  23 |   }
> 24 |   if (!rendered) throw new Error(`contact supplier button did not render on ${path}`);
     |                        ^ Error: contact supplier button did not render on /en/products?q=ANYTHERM+AG
  25 | 
  26 |   const marked = await page.evaluate((companyName) => {
  27 |     const re = new RegExp(companyName.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'), 'i');
  28 |     const buttons = Array.from(document.querySelectorAll('button')).filter((b) =>
  29 |       /contact supplier|firma kontaktieren|kontaktieren/i.test(b.textContent || ''),
  30 |     );
  31 |     for (const button of buttons) {
  32 |       let el: HTMLElement | null = button.parentElement;
  33 |       let depth = 0;
  34 |       while (el && depth < 8) {
  35 |         const text = el.textContent || '';
  36 |         if (re.test(text) && text.length < 2000) {
  37 |           button.setAttribute('data-qdr-target', '1');
  38 |           return true;
  39 |         }
  40 |         el = el.parentElement;
  41 |         depth += 1;
  42 |       }
  43 |     }
  44 |     return false;
  45 |   }, QDR_POPUP_PSERP_COMPANY);
  46 |   if (!marked) throw new Error(`contact button for ${QDR_POPUP_PSERP_COMPANY} not found`);
  47 | 
  48 |   // eslint-disable-next-line playwright/no-force-option -- click is covered by a staging overlay
  49 |   await page.locator('[data-qdr-target="1"]').click({ force: true });
  50 |   await drawer.expectOpen();
  51 |   return drawer;
  52 | }
```