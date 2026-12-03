# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/user-account/my-account-settings.spec.ts >> My Account settings page >> displays Security section
- Location: ui/tests/user-account/my-account-settings.spec.ts:84:7

# Error details

```
Error: expect(locator).toHaveText(expected) failed

Locator: locator(':nth-child(8) > .font-display-500')
Expected: "Sicherheit"
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toHaveText" locator(':nth-child(8) > .font-display-500') with timeout 15000ms
  - waiting for locator(':nth-child(8) > .font-display-500')
    - waiting for navigation to finish...
    - navigated to "https://www.wlw-staging.de/de/user-frontend/settings"

```

```yaml
- banner:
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
  - link "Nachrichten":
    - /url: /de/conversations
    - img
    - text: Nachrichten
  - button:
    - img
  - link "PA":
    - /url: /de/user-frontend/profile
  - button "DE"
- complementary:
  - navigation "Buyer area navigation":
    - text: PA
    - paragraph: purchaser account
    - list:
      - listitem:
        - link "Profil":
          - /url: /de/user-frontend/profile
          - img
          - text: Profil
      - listitem:
        - paragraph: Kommunikation
        - link "Nachrichten":
          - /url: /de/conversations
          - img
          - text: Nachrichten
      - listitem:
        - paragraph: Konto
        - link "cog Einstellungen":
          - /url: /de/user-frontend/settings
          - img "cog"
          - text: Einstellungen
- heading "Einstellungen" [level=1]
- paragraph: Verwalten Sie Ihre Datenschutz- und Sicherheitseinstellungen für die Dienste von Visable.
- link "Abmelden":
  - /url: /de/logout
- heading "Kontoeinstellungen" [level=2]
- text: Vorname
- textbox "Vorname":
  - /placeholder: Geben Sie Ihren Vornamen ein
  - text: purchaser
- text: Nachname
- textbox "Nachname":
  - /placeholder: Geben Sie Ihren Nachnamen ein
  - text: account
- button "Änderungen speichern"
- text: E-Mail-Adresse
- textbox "E-Mail-Adresse" [disabled]:
  - /placeholder: ""
  - text: test@account.com
- paragraph: Wenden Sie sich an den Support, um Ihre E-Mail-Adresse zu ändern.
- heading "Sprache" [level=2]
- paragraph: Sie erhalten Kommunikations- und Marketing-E-Mails in Ihrer bevorzugten Sprache.
- button "Deutsch (German) arrow-down":
  - text: Deutsch (German)
  - img "arrow-down"
- region "E-Mail-Benachrichtigungen":
  - heading "E-Mail-Benachrichtigungen" [level=2]
  - paragraph: Produkt-Empfehlungen
  - paragraph: Lassen Sie sich über Produkte und Lieferanten informieren, die Ihren Interessen entsprechen könnten.
  - checkbox "Produkt-Empfehlungen" [checked]
  - text: Produkt-Empfehlungen
- region "Browserbenachrichtigungen":
  - heading "Browserbenachrichtigungen" [level=2]
  - paragraph: Direktnachrichten
  - paragraph: Lassen Sie sich benachrichtigen, wenn Lieferanten Ihnen eine Nachricht senden.
  - checkbox "Direktnachrichten"
  - text: Direktnachrichten
  - paragraph: Angebotsanfrage (RFQ)
  - paragraph: Lassen Sie sich benachrichtigen, wenn Lieferanten auf Ihre Anfragen antworten.
  - checkbox "Angebotsanfrage (RFQ)"
  - text: Angebotsanfrage (RFQ)
- heading "Passwort & Sicherheit" [level=2]
- paragraph: Passwort
- link "Passwort aktualisieren":
  - /url: /de/user-frontend/password/edit?return_to=%2Fde%2Fuser-frontend%2Fsettings
- heading "Konto löschen" [level=2]
- paragraph: Dieses Konto löschen
- paragraph: Ihr Konto und alle zugehörigen Daten werden endgültig gelöscht. Diese Aktion kann nicht rückgängig gemacht werden.
- button "Konto löschen"
- contentinfo:
  - text: Beginnen Sie mit
  - img
  - text: Heute. Nutzen Sie das volle Potenzial des führenden B2B-Marktplatzes der DACH-Region. Starten Sie jetzt kostenlos.
  - link "Mein Firmenprofil":
    - /url: /de/my-account/company-selection
    - img
    - text: Mein Firmenprofil
  - button "Schalten Sie unsere exklusiven Vorteile frei":
    - img
    - text: Schalten Sie unsere exklusiven Vorteile frei
  - link "account Mein Konto":
    - /url: /de/user-frontend/settings
    - img "account"
    - text: Mein Konto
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
- iframe
```

# Test source

```ts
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
> 160 |     await expect(this.securitySectionTitle()).toHaveText(title);
      |                                               ^ Error: expect(locator).toHaveText(expected) failed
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
  186 |     await expect(this.page.locator('#request-for-quotes-enabled')).toBeChecked();
  187 |     await expect(this.page.locator('#request-for-quotes-email-enabled')).toBeChecked();
  188 |     await expect(this.page.locator('#request-for-quotes-email-enabled')).toBeDisabled();
  189 |   }
  190 | 
  191 |   async expectSupplierProductNotificationsOn(): Promise<void> {
  192 |     await expect(this.page.locator('#suppliers-enabled')).toBeChecked();
  193 |   }
  194 | 
  195 |   /** Open step only — closed steps stay in DOM without `[open]` (Cypress `dialog.vis-modal:visible`). */
  196 |   private visibleDeleteModal(): Locator {
  197 |     return this.page.locator('dialog.vis-modal').filter({ visible: true }).first();
  198 |   }
  199 | 
  200 |   /** Open delete-account survey (Cypress `clickDeleteAccount`). */
  201 |   async clickDeleteAccount(): Promise<void> {
  202 |     await expect(this.page).toHaveURL(/user-frontend\/settings/);
  203 |     const deleteBtn = this.page.locator('[data-testid="buyer-delete-desktop-action"]');
  204 |     await deleteBtn.scrollIntoViewIfNeeded();
  205 |     await expect(deleteBtn).toBeVisible({ timeout: 30_000 });
  206 |     await expect(deleteBtn).toBeEnabled();
  207 | 
  208 |     const modal = this.visibleDeleteModal();
  209 |     for (let attempt = 0; attempt < 2; attempt++) {
  210 |       await deleteBtn.click();
  211 |       try {
  212 |         await expect(modal).toBeVisible({ timeout: 15_000 });
  213 |         break;
  214 |       } catch (error) {
  215 |         if (attempt === 1) throw error;
  216 |       }
  217 |     }
  218 |     await expect(modal.locator('label:has(input[type="checkbox"])')).not.toHaveCount(0);
  219 |   }
  220 | 
  221 |   /** Survey + confirmation steps inside the visible delete dialog. */
  222 |   async confirmDeleteAccount(): Promise<void> {
  223 |     const modal = this.visibleDeleteModal();
  224 |     await modal.locator('label:has(input[type="checkbox"])').first().click();
  225 |     await modal.locator('button.btn--subtle:not(:disabled)').last().click();
  226 | 
  227 |     const confirmModal = this.visibleDeleteModal();
  228 |     await confirmModal.locator('label').filter({ hasText: /yes|löschen|delete|confirm/i }).click();
  229 |     await confirmModal.locator('button.btn--negative').click();
  230 |   }
  231 | }
  232 | 
```