# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/homepage/homepage-smoke.spec.ts >> europages homepage smoke >> shows the product recommendation carousel with valid links
- Location: ui/tests/homepage/homepage-smoke.spec.ts:68:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText(/product recommendation/i).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText(/product recommendation/i).first() with timeout 15000ms
  - waiting for getByText(/product recommendation/i).first()

```

```yaml
- banner:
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
  - text: We prioritize suppliers and products that deliver to your country (
  - strong: Germany
  - text: ). To change this, please change your country.
  - button "Keep"
  - button "Change"
- img "market-place-home"
- heading "The leading B2B marketplace for European trade" [level=1]
- textbox "Search form":
  - /placeholder: ""
- text: wholesale bale clothing reinforcing steel disposable wooden cutlery wholesale bale clothing
- tab "Products" [selected]
- tab "Suppliers"
- button "Search"
- text: Post your request to verified suppliers.
- link "Get quotes":
  - /url: /en/rfq
- img "logo"
- text: Certificated with BME seal
- img "bme"
- text: A trusted partner of
- img "alibaba"
- img "B2B providers"
- text: 2.2 million B2B providers
- img "Industry sectors"
- text: 111 Industry sectors
- img "Produсts"
- text: 670.000 Produсts
- img "Pictures and videos"
- text: 1.3 million Pictures and videos
- img "Buyers per month"
- text: 1 million Buyers per month
- link "Get multiple quotes":
  - /url: /en/rfq
- text: Become part of the marketplace today Create a company profile and upload your product data to attract new buyers
- paragraph: Present yourself professionally as a supplier on Europe’s leading B2B platform.
- list:
  - listitem: 75,000 searches per day
  - listitem: Dedicated support
  - listitem: Being where the target group is looking for
- button "Get a premium profile"
- link "Create profile":
  - /url: /en/supplier-registration
- text: New for suppliers Request Hub Find new orders. Browse buyer requests in our new Request Hub
- paragraph: Don’t wait for buyers to reach out to you - access real-time buyer demand directly on our platform and respond to win new business
- list:
  - listitem: Access real-time buyer demand
  - listitem: Respond to win new business
  - listitem: Test it for free
- link "See what buyers are looking for":
  - /url: /en/request-hub
- heading "The europages app is here!" [level=2]
- text: Use our improved supplier search or create inquiries on the go with the new europages app.
- heading "Download in the App Store" [level=3]
- link "Apple Store":
  - /url: https://europages.test-app.link/websiteHomeBanner?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fus%2Fapp%2Feuropages-b2b-sourcing%2Fid6459474480%3Fl%3Den
  - img "App Store"
- link "Google Play Store":
  - /url: https://europages.test-app.link/websiteHomeBanner?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.ep%26hl%3Den
  - img "Google Play"
- paragraph: "What our customers are saying about us:"
- paragraph: europages was the perfect start for our online marketing activities. Thanks to this marketplace, we were able to successfully expand our international presence.
- text: Mariusz Witosławski, Managing Director of MEBEL Logistic
- img "Previous"
- paragraph: "What our customers are saying about us:"
- paragraph: Our profile on the B2B marketplace europages, has greatly contributed to receiving new orders, quotations and customer queries.
- text: Sandhya Singh, Sales & Marketing Development at URM - Universal Rubber Manufacturing.
- img "Previous"
- text: Find more companies
- link "A":
  - /url: /en/cpp/A
- link "B":
  - /url: /en/cpp/B
- link "C":
  - /url: /en/cpp/C
- link "D":
  - /url: /en/cpp/D
- link "E":
  - /url: /en/cpp/E
- link "F":
  - /url: /en/cpp/F
- link "G":
  - /url: /en/cpp/G
- link "H":
  - /url: /en/cpp/H
- link "I":
  - /url: /en/cpp/I
- link "J":
  - /url: /en/cpp/J
- link "K":
  - /url: /en/cpp/K
- link "L":
  - /url: /en/cpp/L
- link "M":
  - /url: /en/cpp/M
- link "N":
  - /url: /en/cpp/N
- link "O":
  - /url: /en/cpp/O
- link "P":
  - /url: /en/cpp/P
- link "Q":
  - /url: /en/cpp/Q
- link "R":
  - /url: /en/cpp/R
- link "S":
  - /url: /en/cpp/S
- link "T":
  - /url: /en/cpp/T
- link "U":
  - /url: /en/cpp/U
- link "V":
  - /url: /en/cpp/V
- link "W":
  - /url: /en/cpp/W
- link "X":
  - /url: /en/cpp/X
- link "Y":
  - /url: /en/cpp/Y
- link "Z":
  - /url: /en/cpp/Z
- text: Top products
- link "A":
  - /url: /en/pdp/A
- link "B":
  - /url: /en/pdp/B
- link "C":
  - /url: /en/pdp/C
- link "D":
  - /url: /en/pdp/D
- link "E":
  - /url: /en/pdp/E
- link "F":
  - /url: /en/pdp/F
- link "G":
  - /url: /en/pdp/G
- link "H":
  - /url: /en/pdp/H
- link "I":
  - /url: /en/pdp/I
- link "J":
  - /url: /en/pdp/J
- link "K":
  - /url: /en/pdp/K
- link "L":
  - /url: /en/pdp/L
- link "M":
  - /url: /en/pdp/M
- link "N":
  - /url: /en/pdp/N
- link "O":
  - /url: /en/pdp/O
- link "P":
  - /url: /en/pdp/P
- link "Q":
  - /url: /en/pdp/Q
- link "R":
  - /url: /en/pdp/R
- link "S":
  - /url: /en/pdp/S
- link "T":
  - /url: /en/pdp/T
- link "U":
  - /url: /en/pdp/U
- link "V":
  - /url: /en/pdp/V
- link "W":
  - /url: /en/pdp/W
- link "X":
  - /url: /en/pdp/X
- link "Y":
  - /url: /en/pdp/Y
- link "Z":
  - /url: /en/pdp/Z
- text: Showrooms
- link "1":
  - /url: /en/showroom/A
- link "2":
  - /url: /en/showroom/B
- link "3":
  - /url: /en/showroom/C
- link "4":
  - /url: /en/showroom/D
- link "5":
  - /url: /en/showroom/E
- link "6":
  - /url: /en/showroom/F
- link "7":
  - /url: /en/showroom/G
- link "8":
  - /url: /en/showroom/H
- link "9":
  - /url: /en/showroom/I
- link "10":
  - /url: /en/showroom/J
- link "11":
  - /url: /en/showroom/K
- link "12":
  - /url: /en/showroom/L
- link "13":
  - /url: /en/showroom/M
- link "14":
  - /url: /en/showroom/N
- link "15":
  - /url: /en/showroom/O
- link "16":
  - /url: /en/showroom/P
- link "17":
  - /url: /en/showroom/Q
- link "18":
  - /url: /en/showroom/R
- link "19":
  - /url: /en/showroom/S
- link "20":
  - /url: /en/showroom/T
- link "21":
  - /url: /en/showroom/U
- link "22":
  - /url: /en/showroom/V
- link "23":
  - /url: /en/showroom/W
- link "24":
  - /url: /en/showroom/X
- link "25":
  - /url: /en/showroom/Y
- link "26":
  - /url: /en/showroom/Z
- text: europages – the leading B2B marketplace for European trade
- paragraph: europages is the most visited online platform for professional purchasing in Europe. Every month, 1 million buyers use our database of over 2.2 million suppliers, manufacturers, and wholesalers. Buyers benefit from our precise and easy search as well as Request for Quotes, where we find the right suppliers to meet their requirements.
- iframe
```

# Test source

```ts
  1   | /**
  2   |  * `expect` whose every matcher call becomes an Allure step carrying its expected
  3   |  * value, so the report lists assertions instead of bare `Expect "toBe"` lines.
  4   |  * API assertions are synchronous; web-first assertions (`expect(locator)`,
  5   |  * `expect(page)`, `expect(response).toBeOK()`) return promises and need the
  6   |  * async step API. `expect.poll` stays untouched for the same reason.
  7   |  * Matcher options render as readable pairs (`timeout: 90s`) instead of raw JSON.
  8   |  */
  9   | import { expect as baseExpect } from '@playwright/test';
  10  | import { step as asyncStep } from 'allure-js-commons';
  11  | import { step } from 'allure-js-commons/sync';
  12  | 
  13  | const MAX_PREVIEW = 80;
  14  | 
  15  | function preview(value: unknown): string {
  16  |   if (typeof value === 'string') {
  17  |     const text = value.length > MAX_PREVIEW ? `${value.slice(0, MAX_PREVIEW)}…` : value;
  18  |     return JSON.stringify(text);
  19  |   }
  20  |   if (
  21  |     value === null ||
  22  |     typeof value === 'number' ||
  23  |     typeof value === 'boolean' ||
  24  |     typeof value === 'undefined'
  25  |   ) {
  26  |     return String(value);
  27  |   }
  28  |   if (value instanceof RegExp) return String(value);
  29  |   try {
  30  |     const json = JSON.stringify(value);
  31  |     if (json !== undefined) return json.length > MAX_PREVIEW ? `${json.slice(0, MAX_PREVIEW)}…` : json;
  32  |   } catch {
  33  |     // circular structures fall through to the type preview
  34  |   }
  35  |   if (Array.isArray(value)) return `Array(${value.length})`;
  36  |   if (value instanceof Map) return `Map(${value.size})`;
  37  |   if (value instanceof Set) return `Set(${value.size})`;
  38  |   if (typeof value === 'object') {
  39  |     return (value as object).constructor?.name ?? 'object';
  40  |   }
  41  |   return String(value);
  42  | }
  43  | 
  44  | type MatcherFunction = (...args: unknown[]) => unknown;
  45  | type Matchers = Record<PropertyKey, unknown>;
  46  | 
  47  | /** Long millisecond waits read better as seconds in the report. */
  48  | function previewOption(key: string, value: unknown): string {
  49  |   if (typeof value === 'number' && value >= 1000 && /timeout|interval/i.test(key)) {
  50  |     return `${key}: ${value / 1000}s`;
  51  |   }
  52  |   return `${key}: ${preview(value)}`;
  53  | }
  54  | 
  55  | /** Options objects render as `timeout: 90s, foo: "bar"` instead of `{"timeout":90000}`. */
  56  | function previewArg(value: unknown): string {
  57  |   if (
  58  |     value !== null &&
  59  |     typeof value === 'object' &&
  60  |     !Array.isArray(value) &&
  61  |     !(value instanceof RegExp) &&
  62  |     !(value instanceof Map) &&
  63  |     !(value instanceof Set)
  64  |   ) {
  65  |     const pairs = Object.entries(value as Record<string, unknown>).map(([key, entry]) =>
  66  |       previewOption(key, entry),
  67  |     );
  68  |     const joined = pairs.join(', ');
  69  |     if (pairs.length && joined.length <= 120) return joined;
  70  |   }
  71  |   return preview(value);
  72  | }
  73  | 
  74  | /** Web-first assertions poll and return a promise; locators, pages and API responses use them. */
  75  | function isAsyncTarget(actual: unknown): boolean {
  76  |   if (!actual || typeof actual !== 'object') return false;
  77  |   const target = actual as Record<string, unknown>;
  78  |   if (typeof target._frame === 'object' && target._frame !== null) return true;
  79  |   if (typeof target.goto === 'function' && typeof target.context === 'function') return true;
  80  |   return typeof target.status === 'function' && typeof target.headersArray === 'function';
  81  | }
  82  | 
  83  | function withSteps(matchers: Matchers, negated: boolean, actual: unknown): Matchers {
  84  |   return new Proxy(matchers, {
  85  |     get(target, prop, receiver) {
  86  |       const value = Reflect.get(target, prop, receiver);
  87  |       if (typeof prop !== 'string') return value;
  88  |       if (prop === 'not') return withSteps(value as Matchers, !negated, actual);
  89  |       if (typeof value !== 'function') return value;
  90  |       return (...args: unknown[]) => {
  91  |         const title = `assert ${negated ? 'not ' : ''}${prop}(${args.map(previewArg).join(', ')})`;
> 92  |         const matcher = () => (value as MatcherFunction).apply(target, args);
      |                                                          ^ Error: expect(locator).toBeVisible() failed
  93  |         if (isAsyncTarget(actual)) return asyncStep(title, matcher);
  94  |         return step(title, matcher);
  95  |       };
  96  |     },
  97  |   });
  98  | }
  99  | 
  100 | export const expect = new Proxy(baseExpect, {
  101 |   apply(target, _thisArg, args: [unknown, ...unknown[]]) {
  102 |     return withSteps(
  103 |       (target as unknown as (...a: unknown[]) => Matchers)(...args),
  104 |       false,
  105 |       args[0],
  106 |     );
  107 |   },
  108 |   get(target, prop, receiver) {
  109 |     const value = Reflect.get(target, prop, receiver);
  110 |     if (prop === 'soft') {
  111 |       return (actual: unknown, message?: string) =>
  112 |         withSteps(
  113 |           (value as (a: unknown, m?: string) => Matchers)(actual, message),
  114 |           false,
  115 |           actual,
  116 |         );
  117 |     }
  118 |     if (prop === 'poll') {
  119 |       return (...args: unknown[]) => (value as (...a: unknown[]) => unknown)(...args);
  120 |     }
  121 |     return typeof value === 'function' ? value.bind(target) : value;
  122 |   },
  123 | }) as unknown as typeof baseExpect;
  124 | 
```