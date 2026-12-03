# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/user-account/my-account-settings.spec.ts >> My Account settings page >> displays page heading and user name
- Location: ui/tests/user-account/my-account-settings.spec.ts:21:7

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator: locator('h1')
Expected: "Mein Konto"
Error: strict mode violation: locator('h1') resolved to 2 elements:
    1) <h1 data-v-a05573aa="" data-testid="buyer-settings-mobile-title" class="buyer-settings-mobile-title font-display-500">Kontoeinstellungen</h1> aka locator('[data-testid="buyer-settings-mobile-title"]')
    2) <h1 data-v-a05573aa="" class="font-display-700">Einstellungen</h1> aka getByRole('heading', { name: 'Einstellungen', exact: true })

Call log:
  - Expect "toHaveText" locator('h1') with timeout 15000ms
  - waiting for locator('h1')
    - waiting for "https://www.wlw-staging.de/de/user-frontend/settings" navigation to finish...
    - navigated to "https://www.wlw-staging.de/de/user-frontend/settings"

```

# Page snapshot

```yaml
- generic [ref=f1e3]:
  - banner [ref=f1e4]:
    - generic [ref=f1e7]:
      - generic [ref=f1e8] [cursor=pointer]
      - button "Angebotsanfrage" [ref=f1e15] [cursor=pointer]
      - button "Anfragenportal" [ref=f1e26] [cursor=pointer]
      - button "Werden Sie Lieferant" [ref=f1e38] [cursor=pointer]
      - link "Nachrichten" [ref=f1e48] [cursor=pointer]:
        - /url: /de/conversations
      - button [ref=f1e59] [cursor=pointer]
      - button "PA" [ref=f1e67] [cursor=pointer]
      - button [ref=f1e72] [cursor=pointer]
  - generic [ref=f1e76]:
    - complementary [ref=f1e77]:
      - navigation "Buyer area navigation" [ref=f1e78]:
        - generic [ref=f1e79]:
          - generic [ref=f1e80]: PA
          - paragraph [ref=f1e82]: purchaser account
        - list [ref=f1e83]:
          - listitem [ref=f1e84]:
            - link "Profil" [ref=f1e85] [cursor=pointer]:
              - /url: /de/user-frontend/profile
          - listitem [ref=f1e90]:
            - paragraph [ref=f1e91]: Kommunikation
            - link "Nachrichten" [ref=f1e92] [cursor=pointer]:
              - /url: /de/conversations
          - listitem [ref=f1e98]:
            - paragraph [ref=f1e99]: Konto
            - link "cog Einstellungen" [ref=f1e100] [cursor=pointer]:
              - /url: /de/user-frontend/settings
              - img "cog" [ref=f1e101]
              - generic [ref=f1e103]: Einstellungen
    - generic [ref=f1e105]:
      - generic [ref=f1e106]:
        - generic [ref=f1e107]:
          - heading "Einstellungen" [level=1] [ref=f1e108]
          - paragraph [ref=f1e109]: Verwalten Sie Ihre Datenschutz- und Sicherheitseinstellungen für die Dienste von Visable.
        - link "Abmelden" [ref=f1e110] [cursor=pointer]:
          - /url: /de/logout
      - generic [ref=f1e111]:
        - generic [ref=f1e112]:
          - heading "Kontoeinstellungen" [level=2] [ref=f1e114]
          - generic [ref=f1e115]:
            - generic [ref=f1e116]:
              - generic [ref=f1e117]:
                - generic [ref=f1e118]: Vorname
                - textbox "Vorname" [ref=f1e121]:
                  - /placeholder: Geben Sie Ihren Vornamen ein
                  - text: purchaser
              - generic [ref=f1e122]:
                - generic [ref=f1e123]: Nachname
                - textbox "Nachname" [ref=f1e126]:
                  - /placeholder: Geben Sie Ihren Nachnamen ein
                  - text: account
              - button "Änderungen speichern" [ref=f1e127] [cursor=pointer]
            - generic [ref=f1e128]:
              - generic [ref=f1e129]: E-Mail-Adresse
              - textbox "E-Mail-Adresse" [disabled] [ref=f1e132]:
                - /placeholder: ""
                - text: test@account.com
          - paragraph [ref=f1e133]: Wenden Sie sich an den Support, um Ihre E-Mail-Adresse zu ändern.
        - generic [ref=f1e134]:
          - generic [ref=f1e136]:
            - heading "Sprache" [level=2] [ref=f1e137]
            - paragraph [ref=f1e138]: Sie erhalten Kommunikations- und Marketing-E-Mails in Ihrer bevorzugten Sprache.
          - button "Deutsch (German) arrow-down" [ref=f1e142]:
            - generic [ref=f1e143]: Deutsch (German)
            - img "arrow-down" [ref=f1e147]
        - generic [ref=f1e149]:
          - region [ref=f1e150]:
            - heading "E-Mail-Benachrichtigungen" [level=2] [ref=f1e151]
            - generic [ref=f1e153]:
              - generic [ref=f1e158]:
                - paragraph [ref=f1e159]: Produkt-Empfehlungen
                - paragraph [ref=f1e160]: Lassen Sie sich über Produkte und Lieferanten informieren, die Ihren Interessen entsprechen könnten.
              - generic [ref=f1e161] [cursor=pointer]:
                - generic [ref=f1e162]:
                  - checkbox "Produkt-Empfehlungen" [checked]
                - generic: Produkt-Empfehlungen
          - region [ref=f1e165]:
            - heading "Browserbenachrichtigungen" [level=2] [ref=f1e166]
            - generic [ref=f1e167]:
              - generic [ref=f1e168]:
                - generic [ref=f1e175]:
                  - paragraph [ref=f1e176]: Direktnachrichten
                  - paragraph [ref=f1e177]: Lassen Sie sich benachrichtigen, wenn Lieferanten Ihnen eine Nachricht senden.
                - generic [ref=f1e178] [cursor=pointer]:
                  - generic [ref=f1e179]:
                    - checkbox "Direktnachrichten"
                  - generic: Direktnachrichten
              - generic [ref=f1e182]:
                - generic [ref=f1e189]:
                  - paragraph [ref=f1e190]: Angebotsanfrage (RFQ)
                  - paragraph [ref=f1e191]: Lassen Sie sich benachrichtigen, wenn Lieferanten auf Ihre Anfragen antworten.
                - generic [ref=f1e192] [cursor=pointer]:
                  - generic [ref=f1e193]:
                    - checkbox "Angebotsanfrage (RFQ)"
                  - generic: Angebotsanfrage (RFQ)
        - generic [ref=f1e196]:
          - heading "Passwort & Sicherheit" [level=2] [ref=f1e197]
          - generic [ref=f1e198]:
            - paragraph [ref=f1e203]: Passwort
            - link "Passwort aktualisieren" [ref=f1e204] [cursor=pointer]:
              - /url: /de/user-frontend/password/edit?return_to=%2Fde%2Fuser-frontend%2Fsettings
        - generic [ref=f1e207]:
          - heading "Konto löschen" [level=2] [ref=f1e208]
          - generic [ref=f1e210]:
            - generic [ref=f1e211]:
              - paragraph [ref=f1e212]: Dieses Konto löschen
              - paragraph [ref=f1e213]: Ihr Konto und alle zugehörigen Daten werden endgültig gelöscht. Diese Aktion kann nicht rückgängig gemacht werden.
            - button "Konto löschen" [ref=f1e214] [cursor=pointer]
  - contentinfo [ref=f1e215]:
    - generic [ref=f1e216]:
      - generic [ref=f1e217]:
        - generic [ref=f1e218]:
          - generic [ref=f1e219]:
            - generic [ref=f1e220]:
              - generic [ref=f1e221]: Beginnen Sie mit
              - generic [ref=f1e227]: Heute.
            - generic [ref=f1e228]: Nutzen Sie das volle Potenzial des führenden B2B-Marktplatzes der DACH-Region. Starten Sie jetzt kostenlos.
          - generic [ref=f1e229]:
            - link "Mein Firmenprofil" [ref=f1e231] [cursor=pointer]:
              - /url: /de/my-account/company-selection
            - button "Schalten Sie unsere exklusiven Vorteile frei" [ref=f1e238] [cursor=pointer]
            - link "account Mein Konto" [ref=f1e243] [cursor=pointer]:
              - /url: /de/user-frontend/settings
              - img "account" [ref=f1e244]
              - generic [ref=f1e246]: Mein Konto
          - generic [ref=f1e247]:
            - generic [ref=f1e248]: "Laden Sie unsere App aus den App-Stores herunter:"
            - generic [ref=f1e249]:
              - link [ref=f1e250] [cursor=pointer]:
                - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fapps.apple.com%2Fde%2Fapp%2Fwer-liefert-was-wlw%2Fid1531873496%3Fl%3Dde
              - link [ref=f1e260] [cursor=pointer]:
                - /url: https://wlw.app.link/websiteFooter?$desktop_url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.visable.wlw%26hl%3Dde
        - generic [ref=f1e274]:
          - generic [ref=f1e276]:
            - generic [ref=f1e277]: Für Einkäufer
            - list [ref=f1e282]:
              - listitem [ref=f1e283]:
                - link "Angebotsanfrage" [ref=f1e284] [cursor=pointer]:
                  - /url: /de/rfq
              - listitem [ref=f1e285]:
                - link "Inside Business" [ref=f1e286] [cursor=pointer]:
                  - /url: https://www.wlw.de/de/inside-business/start
              - listitem [ref=f1e287]:
                - link "Hilfe-Center für Einkäufer" [ref=f1e288] [cursor=pointer]:
                  - /url: https://hilfe.wlw.de/einkaeufer
          - generic [ref=f1e290]:
            - generic [ref=f1e291]: Für Anbieter
            - list [ref=f1e296]:
              - listitem [ref=f1e297]:
                - link "Firma eintragen" [ref=f1e298] [cursor=pointer]:
                  - /url: /de/supplier-registration
              - listitem [ref=f1e299]:
                - link "Visable Online Marketing" [ref=f1e300] [cursor=pointer]:
                  - /url: https://www.visable.com/de_de/online-marketing
              - listitem [ref=f1e301]:
                - link "Hilfe-Center für Anbieter" [ref=f1e302] [cursor=pointer]:
                  - /url: https://hilfe.wlw.de/de/anbieter
              - listitem [ref=f1e303]:
                - link "Anbieter Erfolgsgeschichten" [ref=f1e304] [cursor=pointer]:
                  - /url: https://www.wlw.de/de/inside-business/fuer-lieferanten/erfolgsstorys
          - generic [ref=f1e306]:
            - generic [ref=f1e307]: Mehr über Visable
            - list [ref=f1e312]:
              - listitem [ref=f1e313]:
                - link "Presse" [ref=f1e314] [cursor=pointer]:
                  - /url: https://www.visable.com/de_de/ueber-uns/presse
              - listitem [ref=f1e315]:
                - link "Kontakt" [ref=f1e316] [cursor=pointer]:
                  - /url: https://www.visable.com/de_de/kontakt
              - listitem [ref=f1e317]:
                - link "Karriere" [ref=f1e318] [cursor=pointer]:
                  - /url: https://www.visable.com/de_de/karriere
              - listitem [ref=f1e319]:
                - link "Über uns" [ref=f1e320] [cursor=pointer]:
                  - /url: https://www.visable.com/de_de/ueber-uns
          - generic [ref=f1e322]:
            - generic [ref=f1e323]: Vertrauen und Partner
            - generic [ref=f1e328]:
              - link "BME Zertifiziert mit dem BME-Gütesiegel" [ref=f1e330] [cursor=pointer]:
                - /url: https://www.bme.de/services/siegel/Anbietersuche-wlw
                - img "BME" [ref=f1e331]
                - generic [ref=f1e332]: Zertifiziert mit dem BME-Gütesiegel
              - generic [ref=f1e333]: Diese Website ist durch reCAPTCHA geschützt
              - generic [ref=f1e337]: Partner des Marktplatzes
      - generic [ref=f1e342]:
        - generic [ref=f1e343]:
          - link "linkedin" [ref=f1e344] [cursor=pointer]:
            - /url: https://www.linkedin.com/company/wer-liefert-was-gmbh
            - img "linkedin" [ref=f1e345]
          - link [ref=f1e347] [cursor=pointer]:
            - /url: https://www.facebook.com/werliefertwas
          - link [ref=f1e350] [cursor=pointer]:
            - /url: https://www.youtube.com/user/werliefertwasde
          - link [ref=f1e353] [cursor=pointer]:
            - /url: https://x.com/wlw_vonvisable
        - list [ref=f1e356]:
          - listitem [ref=f1e357]:
            - link "Allgemeine Geschäftsbedingungen" [ref=f1e358] [cursor=pointer]:
              - /url: /de/unternehmen/rechtliche-hinweise/agb
          - listitem [ref=f1e359]:
            - link "Allgemeine Bedingungen für die Nutzung" [ref=f1e360] [cursor=pointer]:
              - /url: /de/unternehmen/rechtliche-hinweise/nutzungsbedingungen
          - listitem [ref=f1e361]:
            - link "Datenschutzbestimmungen" [ref=f1e362] [cursor=pointer]:
              - /url: /de/unternehmen/rechtliche-hinweise/datenschutz
          - listitem [ref=f1e363]:
            - link "Impressum" [ref=f1e364] [cursor=pointer]:
              - /url: /de/unternehmen/rechtliche-hinweise/impressum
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
> 59  |     await expect(this.page.locator('h1')).toHaveText(text);
      |                                           ^ Error: expect(locator).toHaveText(expected) failed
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
  85  |     await expect(this.notificationsSectionTitle()).toHaveText(title);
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
```