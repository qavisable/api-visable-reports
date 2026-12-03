# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/user-account/my-account-settings.spec.ts >> My Account settings page >> displays Notifications section
- Location: ui/tests/user-account/my-account-settings.spec.ts:45:7

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator: locator('.flex.p-2 .font-display-500')
Expected: "Notifications"
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toHaveText" locator('.flex.p-2 .font-display-500') with timeout 15000ms
  - waiting for locator('.flex.p-2 .font-display-500')
    - waiting for navigation to finish...
    - navigated to "https://www.europages-staging.de/en/user-frontend/settings"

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
  - link "Messages":
    - /url: /en/conversations
    - img
    - text: Messages
  - button:
    - img
  - link "PA":
    - /url: /en/user-frontend/profile
  - button "DE"
- complementary:
  - navigation "Buyer area navigation":
    - text: PA
    - paragraph: purchaser account
    - list:
      - listitem:
        - link "Profile":
          - /url: /en/user-frontend/profile
          - img
          - text: Profile
      - listitem:
        - paragraph: Communication
        - link "Messages":
          - /url: /en/conversations
          - img
          - text: Messages
      - listitem:
        - paragraph: Account
        - link "cog Settings":
          - /url: /en/user-frontend/settings
          - img "cog"
          - text: Settings
- heading "Settings" [level=1]
- paragraph: Manage your privacy and security settings on Visable’s services.
- link "Log out":
  - /url: /en/logout
- heading "Account Settings" [level=2]
- text: First name
- textbox "First name":
  - /placeholder: Type your first name
  - text: purchaser
- text: Last name
- textbox "Last name":
  - /placeholder: Type your last name
  - text: account
- button "Save changes"
- text: Email address
- textbox "Email address" [disabled]:
  - /placeholder: ""
  - text: test@account.com
- paragraph: Contact support to change your email address
- heading "Language" [level=2]
- paragraph: You will receive communication and marketing emails in your preferred language.
- button "Deutsch (German) arrow-down":
  - text: Deutsch (German)
  - img "arrow-down"
- region "Email Notifications":
  - heading "Email Notifications" [level=2]
  - paragraph: Product Recommendations
  - paragraph: Get notified about products and suppliers that may match your interests.
  - checkbox "Product Recommendations" [checked]
  - text: Product Recommendations
- region "Browser Notifications":
  - heading "Browser Notifications" [level=2]
  - paragraph: Direct Messages
  - paragraph: Get notified when suppliers send you a message.
  - checkbox "Direct Messages"
  - text: Direct Messages
  - paragraph: Request for Quotes (RFQ)
  - paragraph: Get notified when suppliers respond to your requests.
  - checkbox "Request for Quotes (RFQ)"
  - text: Request for Quotes (RFQ)
- heading "Password & Security" [level=2]
- paragraph: Password
- link "Update password":
  - /url: /en/user-frontend/password/edit?return_to=%2Fen%2Fuser-frontend%2Fsettings
- heading "Delete Account" [level=2]
- paragraph: Delete this account
- paragraph: Permanently delete your account and all associated data. This action cannot be undone.
- button "Delete account"
- contentinfo:
  - text: Start with
  - img
  - text: today. Use the full potential of Europe's leading B2B marketplace. Start now for free.
  - link "My company overview":
    - /url: /en/my-account/company-selection
    - img
    - text: My company overview
  - button "Unlock our exclusive benefits":
    - img
    - text: Unlock our exclusive benefits
  - link "account My account":
    - /url: /en/user-frontend/settings
    - img "account"
    - text: My account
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
- iframe
```

# Test source

```ts
  1   | import { expect, type Locator, type Page } from '@playwright/test';
  2   | 
  3   | /** `/user-frontend/settings` and notification settings (buyer account). */
  4   | export class MyAccountPage {
  5   |   constructor(private readonly page: Page) {}
  6   | 
  7   |   private notificationsSectionTitle(): Locator {
  8   |     return this.page.locator('.flex.p-2 .font-display-500');
  9   |   }
  10  | 
  11  |   private notificationsChangeButton(): Locator {
  12  |     return this.page.locator('.flex.p-2 .btn');
  13  |   }
  14  | 
  15  |   private myCompaniesSectionTitle(): Locator {
  16  |     return this.page.locator(':nth-child(5) > .font-display-500');
  17  |   }
  18  | 
  19  |   private languageSectionTitle(): Locator {
  20  |     return this.page.locator('.font-display-500.mb-1');
  21  |   }
  22  | 
  23  |   private languageSectionCard(): Locator {
  24  |     return this.page
  25  |       .locator('h2')
  26  |       .filter({ hasText: /Language|Sprache/ })
  27  |       .locator('xpath=ancestor::div[contains(@class,"bg-white")][1]');
  28  |   }
  29  | 
  30  |   private languageSelectRoot(): Locator {
  31  |     return this.page.locator('.vis-select').filter({ has: this.page.locator('button#language') });
  32  |   }
  33  | 
  34  |   private languageDropdownButton(): Locator {
  35  |     return this.languageSelectRoot().locator('button#language');
  36  |   }
  37  | 
  38  |   private languageSaveButton(): Locator {
  39  |     return this.languageSectionCard().locator('button.btn');
  40  |   }
  41  | 
  42  |   private accountInfoSectionTitle(): Locator {
  43  |     return this.page.locator('.mt-3.mt-2 > .flex-wrap > .font-display-500');
  44  |   }
  45  | 
  46  |   private securitySectionTitle(): Locator {
  47  |     return this.page.locator(':nth-child(8) > .font-display-500');
  48  |   }
  49  | 
  50  |   async openSettings(
  51  |     lang: 'de' | 'en',
  52  |     waitUntil: 'domcontentloaded' | 'load' | 'networkidle' = 'domcontentloaded',
  53  |   ): Promise<void> {
  54  |     await this.page.goto(`/${lang}/user-frontend/settings`, { waitUntil });
  55  |     await expect(this.page).toHaveURL(/user-frontend\/settings/, { timeout: 15_000 });
  56  |   }
  57  | 
  58  |   async expectPageHeading(text: string): Promise<void> {
  59  |     await expect(this.page.locator('h1')).toHaveText(text);
  60  |   }
  61  | 
  62  |   async expectGivenName(value: string): Promise<void> {
  63  |     await expect(this.page.locator("#givenName[type='text']")).toHaveValue(value);
  64  |   }
  65  | 
  66  |   async expectSurname(value: string): Promise<void> {
  67  |     await expect(this.page.locator("#surname[type='text']")).toHaveValue(value);
  68  |   }
  69  | 
  70  |   async expectPersonalNameFieldsPopulated(): Promise<void> {
  71  |     const givenName = this.page.locator("#givenName[type='text']");
  72  |     const surname = this.page.locator("#surname[type='text']");
  73  |     await expect(givenName).not.toHaveValue('');
  74  |     await expect(surname).not.toHaveValue('');
  75  |   }
  76  | 
  77  |   async expectAboutMeFieldsEnabled(): Promise<void> {
  78  |     await expect(this.page.locator('#salutation')).toBeEnabled();
  79  |     await expect(this.page.locator('#companyName')).toBeEnabled();
  80  |     await expect(this.page.locator('#jobTitle')).toBeEnabled();
  81  |     await expect(this.page.locator('#department')).toBeEnabled();
  82  |   }
  83  | 
  84  |   async expectNotificationsSection(title: string): Promise<void> {
> 85  |     await expect(this.notificationsSectionTitle()).toHaveText(title);
      |                                                    ^ Error: expect(locator).toHaveText(expected) failed
  86  |   }
  87  | 
  88  |   async expectMyCompaniesSection(title: string): Promise<void> {
  89  |     await expect(this.myCompaniesSectionTitle()).toHaveText(title);
  90  |     await expect(this.page.locator('a.create-company')).toBeEnabled();
  91  |   }
  92  | 
  93  |   async expectLanguageSection(title: string): Promise<void> {
  94  |     await expect(this.languageSectionTitle()).toHaveText(title);
  95  |     await expect(this.page.locator('button#language')).toBeEnabled();
  96  |   }
  97  | 
  98  |   async expectLanguageSelected(label: string): Promise<void> {
  99  |     await expect(this.page.locator('#language .option')).toHaveText(label);
  100 |   }
  101 | 
  102 |   async scrollToLanguageSection(): Promise<void> {
  103 |     await this.languageDropdownButton().scrollIntoViewIfNeeded();
  104 |     await expect(this.languageDropdownButton()).toBeVisible();
  105 |   }
  106 | 
  107 |   async preferredLanguageLabel(): Promise<string> {
  108 |     const label = await this.languageDropdownButton().locator('.option span').textContent();
  109 |     return (label ?? '').trim();
  110 |   }
  111 | 
  112 |   /** Vis-select dropdown is flaky to open; nudge salutation + retry (Pegasus REG-MA-02). */
  113 |   private async openLanguageDropdown(): Promise<void> {
  114 |     const select = this.languageSelectRoot();
  115 |     const button = this.languageDropdownButton();
  116 |     for (let attempt = 0; attempt < 5; attempt++) {
  117 |       await this.page.locator('button#salutation').click().catch(() => undefined);
  118 |       await this.page.keyboard.press('Escape');
  119 |       await button.scrollIntoViewIfNeeded();
  120 |       await button.click();
  121 |       const opened = await select.evaluate((root) => {
  122 |         const menu = root.querySelector('.dropdown') as HTMLElement | null;
  123 |         return Boolean(menu && getComputedStyle(menu).display === 'flex');
  124 |       });
  125 |       if (opened) return;
  126 |     }
  127 |     throw new Error('Language dropdown did not open after retries');
  128 |   }
  129 | 
  130 |   async selectPreferredLanguage(optionLabel: string): Promise<void> {
  131 |     await this.openLanguageDropdown();
  132 |     await this.languageSelectRoot()
  133 |       .locator('[role="menuitem"]')
  134 |       .filter({ hasText: optionLabel })
  135 |       .click();
  136 |     await expect(this.languageDropdownButton().locator('.option span')).toContainText(
  137 |       optionLabel.startsWith('Deutsch') ? 'Deutsch' : 'English',
  138 |     );
  139 |   }
  140 | 
  141 |   async clickLanguageSave(): Promise<void> {
  142 |     const save = this.languageSaveButton();
  143 |     await expect(save).toBeEnabled({ timeout: 30_000 });
  144 |     await save.click();
  145 |     await expect(save).toBeDisabled({ timeout: 60_000 });
  146 |   }
  147 | 
  148 |   async expectPreferredLanguage(optionLabel: string): Promise<void> {
  149 |     await expect(this.languageDropdownButton().locator('.option span')).toContainText(
  150 |       optionLabel.startsWith('Deutsch') ? 'Deutsch' : 'English',
  151 |     );
  152 |   }
  153 | 
  154 |   async expectAccountInfoSection(title: string): Promise<void> {
  155 |     await expect(this.accountInfoSectionTitle()).toHaveText(title);
  156 |     await expect(this.page.locator('#email')).toBeDisabled();
  157 |   }
  158 | 
  159 |   async expectSecuritySection(title: string): Promise<void> {
  160 |     await expect(this.securitySectionTitle()).toHaveText(title);
  161 |     await expect(this.page.locator('[class*="delete-button"]')).toBeEnabled();
  162 |   }
  163 | 
  164 |   async expectFooterLinks(expected: readonly string[]): Promise<void> {
  165 |     const links = this.page.locator('.content a.link');
  166 |     await expect(links).toHaveCount(expected.length);
  167 |     const texts = await links.allTextContents();
  168 |     expect(texts.map((t) => t.trim())).toEqual([...expected]);
  169 |   }
  170 | 
  171 |   async openNotificationSettings(): Promise<void> {
  172 |     await this.notificationsChangeButton().click();
  173 |   }
  174 | 
  175 |   async expectNotificationSettingsHeading(text: string): Promise<void> {
  176 |     await expect(this.page.locator('h1')).toHaveText(text);
  177 |   }
  178 | 
  179 |   async expectDirectMessageNotificationsOn(): Promise<void> {
  180 |     await expect(this.page.locator('#direct-message-enabled')).toBeChecked();
  181 |     await expect(this.page.locator('#direct-message-email-enabled')).toBeChecked();
  182 |     await expect(this.page.locator('#direct-message-email-enabled')).toBeDisabled();
  183 |   }
  184 | 
  185 |   async expectRfqNotificationsOn(): Promise<void> {
```