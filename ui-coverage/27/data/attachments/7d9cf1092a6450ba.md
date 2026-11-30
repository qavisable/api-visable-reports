# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/tests/user-account/my-account-settings.spec.ts >> My Account settings page >> opens notification settings and verifies toggles
- Location: ui/tests/user-account/my-account-settings.spec.ts:100:7

# Error details

```
TimeoutError: locator.click: Timeout 30000ms exceeded.
Call log:
  - waiting for locator('.flex.p-2 .btn')
    - waiting for "https://www.wlw-staging.de/de/user-frontend/settings" navigation to finish...
    - navigated to "https://www.wlw-staging.de/de/user-frontend/settings"

```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - generic [ref=f1e3]:
    - banner [ref=f1e4]:
      - generic [ref=f1e7]:
        - link "visable" [ref=f1e8] [cursor=pointer]:
          - /url: /de/user-frontend/settings
          - img "visable" [ref=f1e9]
        - button "PA" [ref=f1e15] [cursor=pointer]
        - button "DE" [ref=f1e20] [cursor=pointer]
    - generic [ref=f1e26]:
      - generic [ref=f1e27]:
        - generic [ref=f1e28]:
          - heading "Mein Konto" [level=1] [ref=f1e29]
          - paragraph [ref=f1e30]: Verwalten Sie Ihre Datenschutz- und Sicherheitseinstellungen für die Dienste von Visable.
        - generic [ref=f1e31]:
          - img "europages logo" [ref=f1e32]
          - img "werliefertwas logo" [ref=f1e33]
      - generic [ref=f1e34]:
        - generic [ref=f1e35]: pa
        - generic [ref=f1e39]:
          - textbox "Geben Sie Ihren Vornamen ein" [ref=f1e42]: purchaser
          - textbox "Geben Sie Ihren Nachnamen ein" [ref=f1e45]: account
      - generic [ref=f1e46]:
        - heading "Über mich" [level=2] [ref=f1e48]
        - paragraph [ref=f1e49]: Teilen Sie uns mehr über Ihre Rolle oder Ihren Jobtitel mit, damit wir die Marktplatzfunktion optimal auf Ihre Bedürfnisse anpassen können.
        - generic [ref=f1e51]:
          - generic [ref=f1e52]: Anrede
          - button "Anrede" [ref=f1e56]:
            - generic [ref=f1e57]: Herr
            - img "arrow-down" [ref=f1e59]
        - generic [ref=f1e61]:
          - generic [ref=f1e62]: Firmenname
          - textbox "Firmenname" [ref=f1e66]:
            - /placeholder: Geben Sie den Namen Ihres Unternehmens ein
            - text: Visable
        - generic [ref=f1e67]:
          - generic [ref=f1e68]: Rolle oder Jobtitel
          - textbox "Rolle oder Jobtitel" [ref=f1e72]:
            - /placeholder: Geben Sie Ihre Rolle oder Ihren Jobtitel ein
            - text: PO
        - generic [ref=f1e73]:
          - generic [ref=f1e74]: Abteilung
          - textbox "Abteilung" [ref=f1e78]:
            - /placeholder: Abteilung eingeben
            - text: Marketing
        - generic [ref=f1e79]:
          - button [disabled]
      - generic [ref=f1e80]:
        - heading "Meine Unternehmen" [level=2] [ref=f1e81]
        - generic [ref=f1e84]:
          - link "toolcraft AG toolcraft AG wlw ep arrow" [ref=f1e86] [cursor=pointer]:
            - /url: /de/member-management/00505682-f25b-1ee9-bd91-d2572480b7fb
            - generic [ref=f1e87]:
              - generic [ref=f1e88]:
                - img "toolcraft AG" [ref=f1e90]
                - generic [ref=f1e91]: toolcraft AG
              - generic [ref=f1e93]:
                - generic "wer liefert was (wlw)" [ref=f1e94]:
                  - img "wlw" [ref=f1e95]
                - generic "europages" [ref=f1e96]:
                  - img "ep" [ref=f1e97]
            - img "arrow" [ref=f1e98]
          - generic [ref=f1e99]: Es ist ein Fehler aufgetreten, wir können Ihre Unternehmen nicht laden.
        - generic [ref=f1e100]:
          - text: Um Mitglied eines Unternehmens zu werden, kontaktieren Sie bitte unseren Kundenservice unter
          - link "info@wlw.com" [ref=f1e101] [cursor=pointer]:
            - /url: mailto:info@wlw.com
          - text: .
        - generic [ref=f1e103]:
          - generic [ref=f1e104]:
            - text: Erstellen Sie Ihr Firmenprofil, um auf 'Wer liefert was (wlw)' gelistet zu werden.
            - generic [ref=f1e105]: Kostenlos
          - link "Firma eintragen" [ref=f1e106] [cursor=pointer]:
            - /url: /de/supplier-registration
      - generic [ref=f1e107]:
        - heading "Sprache" [level=2] [ref=f1e109]
        - generic [ref=f1e111]:
          - generic [ref=f1e112]: Meine bevorzugte Sprache
          - button "Deutsch (German) arrow-down" [ref=f1e116]:
            - generic [ref=f1e117]: Deutsch (German)
            - img "arrow-down" [ref=f1e120]
        - paragraph [ref=f1e122]: Sie erhalten Kommunikations- und Marketing-E-Mails in Ihrer bevorzugten Sprache.
      - generic [ref=f1e123]:
        - heading "Kontoinformationen" [level=2] [ref=f1e125]
        - paragraph [ref=f1e126]: Aus technischen Gründen ist eine Änderung der E-Mail-Adresse nicht möglich.
        - generic [ref=f1e128]:
          - generic [ref=f1e129]: E-Mail-Adresse
          - textbox "E-Mail-Adresse" [disabled] [ref=f1e133]:
            - /placeholder: name@firma.com
            - text: test@account.com
      - generic [ref=f1e134]:
        - heading "Sicherheit" [level=2] [ref=f1e135]
        - generic [ref=f1e137]:
          - generic [ref=f1e138]: Passworteinstellungen
          - link "Passwort zurücksetzen" [ref=f1e139] [cursor=pointer]:
            - /url: /de/user-frontend/password/edit?return_to=%2Fde%2Fuser-frontend%2Fsettings
        - generic [ref=f1e140]:
          - heading "Zugriffstoken" [level=3] [ref=f1e142]
          - paragraph [ref=f1e143]: Token ermöglichen externen Systemen den Zugriff auf Ihr Konto.
          - paragraph [ref=f1e144]: Sie haben keine externen Anwendungen autorisiert.
      - button "Dieses Konto löschen" [ref=f1e147] [cursor=pointer]
      - img "Visable logo" [ref=f1e150]
    - contentinfo [ref=f1e151]:
      - generic [ref=f1e161]:
        - link "Allgemeinen Geschäftsbedingungen" [ref=f1e162] [cursor=pointer]:
          - /url: /de/unternehmen/rechtliche-hinweise/agb
        - link "Allgemeine Bedingungen für die Nutzung" [ref=f1e163] [cursor=pointer]:
          - /url: /de/unternehmen/rechtliche-hinweise/nutzungsbedingungen
        - link "Datenschutzbestimmungen" [ref=f1e164] [cursor=pointer]:
          - /url: /de/unternehmen/rechtliche-hinweise/datenschutz
        - link "Impressum" [ref=f1e165] [cursor=pointer]:
          - /url: /de/unternehmen/rechtliche-hinweise/impressum
  - iframe [ref=f1e166]
```

# Test source

```ts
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
> 172 |     await this.notificationsChangeButton().click();
      |                                            ^ TimeoutError: locator.click: Timeout 30000ms exceeded.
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