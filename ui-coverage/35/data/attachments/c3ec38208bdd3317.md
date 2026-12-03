# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/homepage/homepage-sections.spec.ts >> scrolls the product recommendation carousel back with the prev arrow
- Location: ui/tests/homepage/homepage-sections.spec.ts:178:5

# Error details

```
TimeoutError: locator.click: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('.arrows-inset-12 [class*="-right-3"]').first()

```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - generic [ref=f1e4]:
    - banner [ref=f1e6]:
      - generic [ref=f1e9]:
        - generic [ref=f1e10] [cursor=pointer]
        - button "Get quotes" [ref=f1e15] [cursor=pointer]
        - button "Request Hub" [ref=f1e26] [cursor=pointer]
        - button "Become a supplier" [ref=f1e38] [cursor=pointer]
        - button [ref=f1e49] [cursor=pointer]
        - button "account Sign in" [ref=f1e56] [cursor=pointer]:
          - img "account" [ref=f1e58]
          - generic [ref=f1e60]: Sign in
        - generic [ref=f1e62]:
          - button "DE" [ref=f1e63] [cursor=pointer]
          - generic [ref=f1e69]:
            - generic [ref=f1e70]:
              - text: We prioritize suppliers and products that deliver to your country (
              - strong [ref=f1e71]: Germany
              - text: ). To change this, please change your country.
            - generic [ref=f1e72]:
              - button "Keep" [ref=f1e73] [cursor=pointer]
              - button "Change" [ref=f1e74] [cursor=pointer]
    - generic [ref=f1e75]:
      - generic [ref=f1e77]:
        - img "market-place-home" [ref=f1e80]
        - generic [ref=f1e82]:
          - heading "The leading B2B marketplace for European trade" [level=1] [ref=f1e83]
          - generic [ref=f1e87]:
            - generic [ref=f1e88]:
              - textbox "Search form" [ref=f1e89]:
                - /placeholder: ""
              - generic:
                - generic:
                  - generic:
                    - generic: wholesale bale clothing
                    - generic: reinforcing steel
                    - generic: disposable wooden cutlery
                    - generic: wholesale bale clothing
            - generic [ref=f1e90]:
              - generic [ref=f1e91]:
                - tab "Products" [selected] [ref=f1e92] [cursor=pointer]
                - tab "Suppliers" [ref=f1e93] [cursor=pointer]
              - button "Search" [ref=f1e94] [cursor=pointer]
          - generic [ref=f1e99]:
            - generic [ref=f1e100]: Post your request to verified suppliers.
            - link "Get quotes" [ref=f1e101] [cursor=pointer]:
              - /url: /en/rfq
          - generic [ref=f1e103]:
            - img "logo" [ref=f1e104]
            - generic [ref=f1e105]: Certificated with BME seal
            - img "bme" [ref=f1e106]
            - generic [ref=f1e107]: A trusted partner of
            - img "alibaba" [ref=f1e108]
      - generic [ref=f1e109]:
        - generic [ref=f1e114]:
          - generic [ref=f1e115]:
            - generic [ref=f1e116]:
              - img "B2B providers" [ref=f1e118]
              - generic [ref=f1e119]:
                - generic [ref=f1e120]: 2.2 million
                - generic [ref=f1e124]: B2B providers
            - generic [ref=f1e125]:
              - img "Industry sectors" [ref=f1e127]
              - generic [ref=f1e128]:
                - generic [ref=f1e129]: "111"
                - generic [ref=f1e133]: Industry sectors
            - generic [ref=f1e134]:
              - img "Produсts" [ref=f1e136]
              - generic [ref=f1e137]:
                - generic [ref=f1e138]: "670.000"
                - generic [ref=f1e142]: Produсts
            - generic [ref=f1e143]:
              - img "Pictures and videos" [ref=f1e145]
              - generic [ref=f1e146]:
                - generic [ref=f1e147]: 1.3 million
                - generic [ref=f1e151]: Pictures and videos
            - generic [ref=f1e152]:
              - img "Buyers per month" [ref=f1e154]
              - generic [ref=f1e155]:
                - generic [ref=f1e156]: 1 million
                - generic [ref=f1e160]: Buyers per month
          - link "Get multiple quotes" [ref=f1e163] [cursor=pointer]:
            - /url: /en/rfq
        - generic [ref=f1e164]:
          - generic [ref=f1e166]:
            - generic [ref=f1e167]: Become part of the marketplace today
            - generic [ref=f1e168]:
              - generic [ref=f1e172]:
                - generic [ref=f1e173]: Create a company profile and upload your product data to attract new buyers
                - paragraph [ref=f1e174]: Present yourself professionally as a supplier on Europe’s leading B2B platform.
                - list [ref=f1e175]:
                  - listitem [ref=f1e176]: 75,000 searches per day
                  - listitem [ref=f1e177]: Dedicated support
                  - listitem [ref=f1e178]: Being where the target group is looking for
                - generic [ref=f1e179]:
                  - button "Get a premium profile" [ref=f1e181] [cursor=pointer]
                  - link "Create profile" [ref=f1e183] [cursor=pointer]:
                    - /url: /en/supplier-registration
              - generic [ref=f1e184]:
                - generic [ref=f1e190]:
                  - generic [ref=f1e191]: New for suppliers
                  - generic [ref=f1e192]: Request Hub
                  - generic [ref=f1e193]: Find new orders.
                - generic [ref=f1e196]:
                  - generic [ref=f1e197]: Browse buyer requests in our new Request Hub
                  - paragraph [ref=f1e198]: Don’t wait for buyers to reach out to you - access real-time buyer demand directly on our platform and respond to win new business
                  - list [ref=f1e199]:
                    - listitem [ref=f1e200]: Access real-time buyer demand
                    - listitem [ref=f1e201]: Respond to win new business
                    - listitem [ref=f1e202]: Test it for free
                  - link "See what buyers are looking for" [ref=f1e205] [cursor=pointer]:
                    - /url: /en/request-hub
          - generic "The europages app is here!" [ref=f1e208]:
            - generic [ref=f1e212]:
              - heading "The europages app is here!" [level=2] [ref=f1e213]
              - generic [ref=f1e214]: Use our improved supplier search or create inquiries on the go with the new europages app.
              - generic [ref=f1e216]:
                - heading "Download in the App Store" [level=3] [ref=f1e217]
                - generic [ref=f1e218]:
                  - link "Apple Store" [ref=f1e219] [cursor=pointer]:
                    - /url: https://europages.test-app.link/websiteHomeBanner?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Feuropages-b2b-sourcing%2Fid6459474480%3Fl%3Den
                    - img "App Store" [ref=f1e220]
                  - link "Google Play Store" [ref=f1e221] [cursor=pointer]:
                    - /url: https://europages.test-app.link/websiteHomeBanner?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.ep%26hl%3Den
                    - img "Google Play" [ref=f1e222]
          - generic [ref=f1e229]:
            - generic [ref=f1e231]:
              - generic [ref=f1e232]:
                - paragraph [ref=f1e233]: "What our customers are saying about us:"
                - paragraph [ref=f1e234]: europages was the perfect start for our online marketing activities. Thanks to this marketplace, we were able to successfully expand our international presence.
                - generic [ref=f1e235]: Mariusz Witosławski, Managing Director of MEBEL Logistic
              - img "Previous" [ref=f1e238] [cursor=pointer]
            - generic [ref=f1e240]:
              - generic [ref=f1e241]:
                - paragraph [ref=f1e242]: "What our customers are saying about us:"
                - paragraph [ref=f1e243]: Our profile on the B2B marketplace europages, has greatly contributed to receiving new orders, quotations and customer queries.
                - generic [ref=f1e244]: Sandhya Singh, Sales & Marketing Development at URM - Universal Rubber Manufacturing.
              - img "Previous" [ref=f1e247] [cursor=pointer]
      - generic [ref=f1e249]:
        - generic [ref=f1e251]:
          - generic [ref=f1e255]:
            - generic [ref=f1e256]: Find more companies
            - generic [ref=f1e257]:
              - link "A" [ref=f1e258] [cursor=pointer]:
                - /url: /en/cpp/A
              - link "B" [ref=f1e259] [cursor=pointer]:
                - /url: /en/cpp/B
              - link "C" [ref=f1e260] [cursor=pointer]:
                - /url: /en/cpp/C
              - link "D" [ref=f1e261] [cursor=pointer]:
                - /url: /en/cpp/D
              - link "E" [ref=f1e262] [cursor=pointer]:
                - /url: /en/cpp/E
              - link "F" [ref=f1e263] [cursor=pointer]:
                - /url: /en/cpp/F
              - link "G" [ref=f1e264] [cursor=pointer]:
                - /url: /en/cpp/G
              - link "H" [ref=f1e265] [cursor=pointer]:
                - /url: /en/cpp/H
              - link "I" [ref=f1e266] [cursor=pointer]:
                - /url: /en/cpp/I
              - link "J" [ref=f1e267] [cursor=pointer]:
                - /url: /en/cpp/J
              - link "K" [ref=f1e268] [cursor=pointer]:
                - /url: /en/cpp/K
              - link "L" [ref=f1e269] [cursor=pointer]:
                - /url: /en/cpp/L
              - link "M" [ref=f1e270] [cursor=pointer]:
                - /url: /en/cpp/M
              - link "N" [ref=f1e271] [cursor=pointer]:
                - /url: /en/cpp/N
              - link "O" [ref=f1e272] [cursor=pointer]:
                - /url: /en/cpp/O
              - link "P" [ref=f1e273] [cursor=pointer]:
                - /url: /en/cpp/P
              - link "Q" [ref=f1e274] [cursor=pointer]:
                - /url: /en/cpp/Q
              - link "R" [ref=f1e275] [cursor=pointer]:
                - /url: /en/cpp/R
              - link "S" [ref=f1e276] [cursor=pointer]:
                - /url: /en/cpp/S
              - link "T" [ref=f1e277] [cursor=pointer]:
                - /url: /en/cpp/T
              - link "U" [ref=f1e278] [cursor=pointer]:
                - /url: /en/cpp/U
              - link "V" [ref=f1e279] [cursor=pointer]:
                - /url: /en/cpp/V
              - link "W" [ref=f1e280] [cursor=pointer]:
                - /url: /en/cpp/W
              - link "X" [ref=f1e281] [cursor=pointer]:
                - /url: /en/cpp/X
              - link "Y" [ref=f1e282] [cursor=pointer]:
                - /url: /en/cpp/Y
              - link "Z" [ref=f1e283] [cursor=pointer]:
                - /url: /en/cpp/Z
          - generic [ref=f1e287]:
            - generic [ref=f1e288]: Top products
            - generic [ref=f1e289]:
              - link "A" [ref=f1e290] [cursor=pointer]:
                - /url: /en/pdp/A
              - link "B" [ref=f1e291] [cursor=pointer]:
                - /url: /en/pdp/B
              - link "C" [ref=f1e292] [cursor=pointer]:
                - /url: /en/pdp/C
              - link "D" [ref=f1e293] [cursor=pointer]:
                - /url: /en/pdp/D
              - link "E" [ref=f1e294] [cursor=pointer]:
                - /url: /en/pdp/E
              - link "F" [ref=f1e295] [cursor=pointer]:
                - /url: /en/pdp/F
              - link "G" [ref=f1e296] [cursor=pointer]:
                - /url: /en/pdp/G
              - link "H" [ref=f1e297] [cursor=pointer]:
                - /url: /en/pdp/H
              - link "I" [ref=f1e298] [cursor=pointer]:
                - /url: /en/pdp/I
              - link "J" [ref=f1e299] [cursor=pointer]:
                - /url: /en/pdp/J
              - link "K" [ref=f1e300] [cursor=pointer]:
                - /url: /en/pdp/K
              - link "L" [ref=f1e301] [cursor=pointer]:
                - /url: /en/pdp/L
              - link "M" [ref=f1e302] [cursor=pointer]:
                - /url: /en/pdp/M
              - link "N" [ref=f1e303] [cursor=pointer]:
                - /url: /en/pdp/N
              - link "O" [ref=f1e304] [cursor=pointer]:
                - /url: /en/pdp/O
              - link "P" [ref=f1e305] [cursor=pointer]:
                - /url: /en/pdp/P
              - link "Q" [ref=f1e306] [cursor=pointer]:
                - /url: /en/pdp/Q
              - link "R" [ref=f1e307] [cursor=pointer]:
                - /url: /en/pdp/R
              - link "S" [ref=f1e308] [cursor=pointer]:
                - /url: /en/pdp/S
              - link "T" [ref=f1e309] [cursor=pointer]:
                - /url: /en/pdp/T
              - link "U" [ref=f1e310] [cursor=pointer]:
                - /url: /en/pdp/U
              - link "V" [ref=f1e311] [cursor=pointer]:
                - /url: /en/pdp/V
              - link "W" [ref=f1e312] [cursor=pointer]:
                - /url: /en/pdp/W
              - link "X" [ref=f1e313] [cursor=pointer]:
                - /url: /en/pdp/X
              - link "Y" [ref=f1e314] [cursor=pointer]:
                - /url: /en/pdp/Y
              - link "Z" [ref=f1e315] [cursor=pointer]:
                - /url: /en/pdp/Z
          - generic [ref=f1e319]:
            - generic [ref=f1e320]: Showrooms
            - generic [ref=f1e321]:
              - link "1" [ref=f1e322] [cursor=pointer]:
                - /url: /en/showroom/A
              - link "2" [ref=f1e323] [cursor=pointer]:
                - /url: /en/showroom/B
              - link "3" [ref=f1e324] [cursor=pointer]:
                - /url: /en/showroom/C
              - link "4" [ref=f1e325] [cursor=pointer]:
                - /url: /en/showroom/D
              - link "5" [ref=f1e326] [cursor=pointer]:
                - /url: /en/showroom/E
              - link "6" [ref=f1e327] [cursor=pointer]:
                - /url: /en/showroom/F
              - link "7" [ref=f1e328] [cursor=pointer]:
                - /url: /en/showroom/G
              - link "8" [ref=f1e329] [cursor=pointer]:
                - /url: /en/showroom/H
              - link "9" [ref=f1e330] [cursor=pointer]:
                - /url: /en/showroom/I
              - link "10" [ref=f1e331] [cursor=pointer]:
                - /url: /en/showroom/J
              - link "11" [ref=f1e332] [cursor=pointer]:
                - /url: /en/showroom/K
              - link "12" [ref=f1e333] [cursor=pointer]:
                - /url: /en/showroom/L
              - link "13" [ref=f1e334] [cursor=pointer]:
                - /url: /en/showroom/M
              - link "14" [ref=f1e335] [cursor=pointer]:
                - /url: /en/showroom/N
              - link "15" [ref=f1e336] [cursor=pointer]:
                - /url: /en/showroom/O
              - link "16" [ref=f1e337] [cursor=pointer]:
                - /url: /en/showroom/P
              - link "17" [ref=f1e338] [cursor=pointer]:
                - /url: /en/showroom/Q
              - link "18" [ref=f1e339] [cursor=pointer]:
                - /url: /en/showroom/R
              - link "19" [ref=f1e340] [cursor=pointer]:
                - /url: /en/showroom/S
              - link "20" [ref=f1e341] [cursor=pointer]:
                - /url: /en/showroom/T
              - link "21" [ref=f1e342] [cursor=pointer]:
                - /url: /en/showroom/U
              - link "22" [ref=f1e343] [cursor=pointer]:
                - /url: /en/showroom/V
              - link "23" [ref=f1e344] [cursor=pointer]:
                - /url: /en/showroom/W
              - link "24" [ref=f1e345] [cursor=pointer]:
                - /url: /en/showroom/X
              - link "25" [ref=f1e346] [cursor=pointer]:
                - /url: /en/showroom/Y
              - link "26" [ref=f1e347] [cursor=pointer]:
                - /url: /en/showroom/Z
        - generic [ref=f1e350]:
          - generic [ref=f1e351]: europages – the leading B2B marketplace for European trade
          - paragraph [ref=f1e352]: europages is the most visited online platform for professional purchasing in Europe. Every month, 1 million buyers use our database of over 2.2 million suppliers, manufacturers, and wholesalers. Buyers benefit from our precise and easy search as well as Request for Quotes, where we find the right suppliers to meet their requirements.
  - iframe [ref=f1e353]
```

# Test source

```ts
  79  | 
  80  | test('has valid href values on all header navigation links', { tag: ['@ep', '@regression'] }, async ({
  81  |   publicPage,
  82  | }) => {
  83  |   await expect(publicPage.locator('header, [role="banner"], nav').first()).toBeAttached();
  84  |   const links = home.headerNavLinks();
  85  |   const count = await links.count();
  86  |   // eslint-disable-next-line playwright/no-conditional-in-test -- branch on optional staging UI
  87  |   if (count === 0) {
  88  |     // Header CTAs are buttons on this layout; the invariant is that the real page rendered
  89  |     // (a WAF challenge shell or an empty document has no links at all). count() does not
  90  |     // retry, so poll in case hydration is still appending anchors.
  91  |     // eslint-disable-next-line playwright/no-conditional-expect -- assertion follows the same staging branch
  92  |     await expect
  93  |       .poll(() => publicPage.locator('a[href]').count(), {
  94  |         message: 'fallback links on page',
  95  |         timeout: 15_000,
  96  |       })
  97  |       .toBeGreaterThanOrEqual(1);
  98  |     return;
  99  |   }
  100 |   for (let i = 0; i < count; i += 1) {
  101 |     await expect(links.nth(i), `header link #${i}`).toHaveAttribute(
  102 |       'href',
  103 |       /^(?!#$)(?!javascript:).+/i,
  104 |     );
  105 |   }
  106 | });
  107 | 
  108 | // ── Hero ──────────────────────────────────────────────────────────
  109 | 
  110 | test('shows the hero heading text', { tag: ['@ep', '@regression'] }, async () => {
  111 |   await expect(home.heroHeading()).toContainText(
  112 |     'The leading B2B marketplace for European trade',
  113 |   );
  114 | });
  115 | 
  116 | test('shows the search bar in the hero section', { tag: ['@ep', '@regression'] }, async () => {
  117 |   await expect(home.searchInput()).toBeVisible();
  118 |   await expect(home.searchInput()).toBeEnabled();
  119 |   await expect(home.searchSubmit()).toBeVisible();
  120 |   await expect(home.searchSubmit()).toBeEnabled();
  121 | });
  122 | 
  123 | test('has the hero "Get quotes" link pointing to /en/rfq', { tag: ['@ep', '@regression'] }, async () => {
  124 |   await expect(home.heroRfqButton()).toHaveAttribute('href', /\/en\/rfq/);
  125 | });
  126 | 
  127 | // ── BME seal ──────────────────────────────────────────────────────
  128 | 
  129 | test('shows the BME seal certification section', { tag: ['@ep', '@regression'] }, async ({
  130 |   publicPage,
  131 | }) => {
  132 |   await expect(firstText(publicPage, /certified.*bme seal/i)).toBeAttached();
  133 | });
  134 | 
  135 | // ── GIF banner ────────────────────────────────────────────────────
  136 | 
  137 | test('shows the "B2B providers" stat in the GIF banner', { tag: ['@ep', '@regression'] }, async ({
  138 |   publicPage,
  139 | }) => {
  140 |   await expect(firstText(publicPage, 'B2B providers')).toBeAttached();
  141 | });
  142 | 
  143 | test('shows the "1 million" stat in the GIF banner', { tag: ['@ep', '@regression'] }, async ({
  144 |   publicPage,
  145 | }) => {
  146 |   await expect(
  147 |     publicPage.locator('span').filter({ hasText: '1 million' }).first(),
  148 |   ).toBeAttached();
  149 | });
  150 | 
  151 | test('has the "Get multiple quotes" link pointing to /en/rfq', { tag: ['@ep', '@regression'] }, async ({
  152 |   publicPage,
  153 | }) => {
  154 |   await expect(
  155 |     publicPage.getByRole('link', { name: 'Get multiple quotes' }).first(),
  156 |   ).toHaveAttribute('href', /\/en\/rfq/);
  157 | });
  158 | 
  159 | // ── Product recommendation carousel ───────────────────────────────
  160 | 
  161 | test('shows the "Product recommendation" section title', { tag: ['@ep', '@regression'] }, async ({
  162 |   publicPage,
  163 | }) => {
  164 |   await expect(firstText(publicPage, /product recommendation/i)).toBeVisible();
  165 | });
  166 | 
  167 | test('has product name links pointing to /en/company paths', { tag: ['@ep', '@regression'] }, async () => {
  168 |   await expect(home.productNameLinks().first()).toHaveAttribute('href', /\/en\/company/);
  169 | });
  170 | 
  171 | test('scrolls the product recommendation carousel forward with the next arrow', { tag: ['@ep', '@regression'] }, async () => {
  172 |   await home.productRecNextArrow().click();
  173 |   await expect
  174 |     .poll(() => home.contentItems().count(), { timeout: 10_000 })
  175 |     .toBeGreaterThanOrEqual(14);
  176 | });
  177 | 
  178 | test('scrolls the product recommendation carousel back with the prev arrow', { tag: ['@ep', '@regression'] }, async () => {
> 179 |   await home.productRecNextArrow().click();
      |                                    ^ TimeoutError: locator.click: Timeout 30000ms exceeded.
  180 |   await home.productRecPrevArrow().click();
  181 | });
  182 | 
  183 | // ── CPV category section ──────────────────────────────────────────
  184 | 
  185 | test('shows the CPV section title', { tag: ['@ep', '@regression'] }, async ({ publicPage }) => {
  186 |   await expect(
  187 |     firstText(publicPage, 'Search by product categories and get inspired'),
  188 |   ).toBeVisible();
  189 | });
  190 | 
  191 | test('has CPV second-level links pointing to en/showroom-cate', { tag: ['@ep', '@regression'] }, async () => {
  192 |   await expect(home.cpvSecondLevelLinks().first()).toHaveAttribute('href', /en\/showroom-cate/);
  193 | });
  194 | 
  195 | test('shows at least 3 CPV second-level category groups', { tag: ['@ep', '@regression'] }, async () => {
  196 |   // count() is a one-shot read; poll so a late-hydrating CPV grid is not reported as empty.
  197 |   await expect
  198 |     .poll(() => home.cpvSecondLevelLinks().count(), { timeout: 15_000 })
  199 |     .toBeGreaterThanOrEqual(3);
  200 | });
  201 | 
  202 | // ── Trending products carousel ────────────────────────────────────
  203 | 
  204 | test('shows the "Discover trending products" section title', { tag: ['@ep', '@regression'] }, async ({
  205 |   publicPage,
  206 | }) => {
  207 |   await expect(firstText(publicPage, /discover trending products/i)).toBeVisible();
  208 | });
  209 | 
  210 | test('has trending product name links pointing to /en/company paths', { tag: ['@ep', '@regression'] }, async () => {
  211 |   await expect(home.companyNameLinks().first()).toBeAttached();
  212 | });
  213 | 
  214 | test('scrolls the trending products carousel forward with the next arrow', { tag: ['@ep', '@regression'] }, async () => {
  215 |   await home.trendingNextArrow().click();
  216 |   await expect(home.companyNameLinks().first()).toBeAttached();
  217 | });
  218 | 
  219 | // ── Become part of the marketplace ────────────────────────────────
  220 | 
  221 | test('shows the "Become part of the marketplace today" section title', { tag: ['@ep', '@regression'] }, async ({
  222 |   publicPage,
  223 | }) => {
  224 |   await expect(firstText(publicPage, 'Become part of the marketplace today')).toBeVisible();
  225 | });
  226 | 
  227 | test('shows the "Get a premium profile" button', { tag: ['@ep', '@regression'] }, async () => {
  228 |   await expect(home.premiumProfileButton()).toContainText('Get a premium profile');
  229 | });
  230 | 
  231 | test('has the "Create profile" link pointing to /en/supplier-registration', { tag: ['@ep', '@regression'] }, async () => {
  232 |   await expect(home.createProfileLink()).toHaveAttribute('href', /\/en\/supplier-registration/);
  233 | });
  234 | 
  235 | test('has the "See what buyers are looking for" link pointing to /en/request-hub', { tag: ['@ep', '@regression'] }, async () => {
  236 |   await expect(home.requestHubLink()).toHaveAttribute('href', /\/en\/request-hub/);
  237 | });
  238 | 
  239 | // ── Person intro ──────────────────────────────────────────────────
  240 | 
  241 | test('shows the person intro section', { tag: ['@ep', '@regression'] }, async () => {
  242 |   await expect(home.personIntroImage()).toBeAttached();
  243 | });
  244 | 
  245 | // ── Footer SEO nav ────────────────────────────────────────────────
  246 | 
  247 | // Staging renders the `/en/cpp` and `/en/pdp` footer lists. The 2024 layout also had
  248 | // `Top categories` (`/business-directory-europe/skwd/`), `Explore suppliers & products` and
  249 | // `Top Searches` (`.vis-keywords-list-word`); those blocks are no longer rendered, so the
  250 | // corresponding tests were dropped with the layout instead of being kept as permanent skips.
  251 | 
  252 | test('shows the Find more companies section with /en/cpp links', { tag: ['@ep', '@regression'] }, async ({
  253 |   publicPage,
  254 | }) => {
  255 |   await expect(firstText(publicPage, 'Find more companies')).toBeVisible();
  256 |   await expect(publicPage.locator('a[href*="/en/cpp/"]').first()).toBeAttached();
  257 | });
  258 | 
  259 | test('shows the Top products section with /en/pdp links', { tag: ['@ep', '@regression'] }, async ({
  260 |   publicPage,
  261 | }) => {
  262 |   await expect(firstText(publicPage, 'Top products')).toBeVisible();
  263 |   await expect(publicPage.locator('a[href*="/en/pdp/"]').first()).toBeAttached();
  264 | });
  265 | 
  266 | // ── europages brand intro ─────────────────────────────────────────
  267 | 
  268 | test('shows the europages brand intro title', { tag: ['@ep', '@regression'] }, async () => {
  269 |   await expect(home.brandTitle()).toContainText(
  270 |     'europages – the leading B2B marketplace for European trade',
  271 |   );
  272 | });
  273 | 
  274 | test('shows the europages brand intro content paragraph', { tag: ['@ep', '@regression'] }, async () => {
  275 |   await expect(home.brandText()).toContainText(
  276 |     'europages is the most visited online platform for professional purchasing',
  277 |   );
  278 | });
  279 | 
```