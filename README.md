# Playwright E2E Test Automation Framework

A comprehensive end-to-end testing framework built with [Playwright](https://playwright.dev) and TypeScript for cross-browser test automation.

## 🎯 Overview

This project provides a scalable, maintainable Playwright testing framework with:
- **Multi-browser support**: Chromium, Firefox, WebKit
- **TypeScript**: Full type safety and IDE support
- **Modular structure**: Page Objects, Helpers, and test organization
- **CI/CD ready**: GitHub Actions workflow included
- **Test reporting**: HTML reports and debugging tools

## 📋 Prerequisites

- **Node.js**: v18 or higher
- **npm**: v7 or higher
- **Git**: For version control

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/nagakchalavadi-droid/playwright-e2e-tests.git
cd playwright-e2e-tests
```

### 2. Install dependencies
```bash
npm install
```

### 3. Install Playwright browsers
```bash
npx playwright install
```

### 4. Run tests
```bash
npm test
```

## 📂 Project Structure

```
playwright-e2e-r-n/
├── .github/
│   └── workflows/           # GitHub Actions CI/CD
├── tests/
│   ├── api/                 # API testing specs
│   ├── e2e/                 # End-to-end test specs
│   ├── functional/          # Functional test specs
│   ├── demo/                # Demo/sample tests
│   ├── devices/             # Device-specific tests
│   ├── page-objects/        # Page Object Models
│   ├── helpers/             # Test utilities & helpers
│   └── example.spec.ts      # Example test file
├── tests-examples/          # Additional example tests
├── vscode/
│   └── data/                # Debug & report outputs
├── resources/               # Test resources & fixtures
├── playwright.config.ts     # Playwright configuration
├── package.json             # Project dependencies
└── README.md                # This file
```

## 🧪 Available Scripts

| Script | Description |
|--------|-------------|
| `npm test` | Run all tests |
| `npm run test:ui` | Run tests in UI mode (interactive) |
| `npm run test:headed` | Run tests with browser visible |
| `npm run test:debug` | Run tests in debug mode |
| `npm run test:chromium` | Run tests on Chromium only |
| `npm run test:firefox` | Run tests on Firefox only |
| `npm run test:webkit` | Run tests on WebKit only |
| `npm run test:api` | Run API tests only |
| `npm run test:e2e` | Run E2E tests only |
| `npm run codegen` | Launch Playwright Codegen |
| `npm run report` | Open test report |
| `npm run lint` | Run ESLint on TypeScript files |

## 🔧 Configuration

### Playwright Config
Edit `playwright.config.ts` to customize:
- Base URL for your application
- Timeout settings
- Browser configurations
- Test reporting options
- Parallel execution settings

Example:
```typescript
export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
});
```

## 📝 Writing Tests

### Basic Test Example
```typescript
import { test, expect } from '@playwright/test';

test('example test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});
```

### Using Page Objects
```typescript
import { LoginPage } from './page-objects/LoginPage';

test('login with valid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.navigateTo();
  await loginPage.login('user@example.com', 'password');
  await expect(loginPage.successMessage).toBeVisible();
});
```

## 🐛 Debugging

### UI Mode (Recommended)
```bash
npm run test:ui
```
Interactive test debugging with step-by-step execution.

### Debug Mode
```bash
npm run test:debug
```
Opens Playwright Inspector for granular control.

### Trace Viewer
```bash
npx playwright show-trace <trace-file>
```

## 📊 Test Reports

After test execution, view the HTML report:
```bash
npm run report
```

## 🔄 CI/CD Integration

GitHub Actions workflow is pre-configured in `.github/workflows/playwright.yml`. Tests run automatically on:
- Push to main/dev branches
- Pull requests

## 🤝 Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit changes: `git commit -m 'Add feature'`
3. Push branch: `git push origin feature/your-feature`
4. Open a Pull Request

## 📚 Resources

- [Playwright Documentation](https://playwright.dev)
- [Playwright API Reference](https://playwright.dev/docs/api/class-playwright)
- [Best Practices Guide](https://playwright.dev/docs/best-practices)
- [Debugging Guide](https://playwright.dev/docs/debug)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Nagak Chalavadi**
- GitHub: [@nagakchalavadi-droid](https://github.com/nagakchalavadi-droid)

## 📞 Support

For issues, questions, or contributions, please open an [issue](https://github.com/nagakchalavadi-droid/playwright-e2e-tests/issues) on GitHub.

---

**Happy Testing! 🎭**
