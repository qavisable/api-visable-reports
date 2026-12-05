# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: api/services/traffic-mesh-backend/SeoRankingPageController/get.spec.ts >> ARISE1595-REG-09 — comparison structure is dynamic (identical values allowed)
- Location: api/services/traffic-mesh-backend/SeoRankingPageController/get.spec.ts:312:5

# Error details

```
Error: expect(received).toBe(expected) // Object.is equality

Expected: 200
Received: 500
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
      |                                                          ^ Error: expect(received).toBe(expected) // Object.is equality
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