## 2. Playwright (проверка заголовка)

### Конфигурация `playwright.config.js`

```javascript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'Chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'Firefox',
      use: { ...devices['Desktop Firefox'] },
    },
  ],
});
```

### Тест `tests/title.spec.js`

```javascript
import { test, expect } from '@playwright/test';

test('Проверка заголовка страницы Playwright', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(
    'Fast and reliable end-to-end testing for modern web apps | Playwright'
  );
});
```

### Запуск
```bash
npx playwright test
```

Тест выполнится в **Chromium** и **Firefox**.  

---
