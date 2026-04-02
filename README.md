# Playwright E2E Test Automation Framework

A comprehensive end-to-end testing framework built with Playwright and TypeScript for cross-browser test automation.

## Overview

This project provides a scalable, maintainable Playwright testing framework with:
- Multi-browser support: Chromium, Firefox, WebKit
- TypeScript support for strong typing and editor assistance
- Organized test structure for API, E2E, functional, and device scenarios
- GitHub Actions support for CI execution
- HTML reporting and debug tooling

## Prerequisites

- Node.js 18 or higher
- npm 7 or higher
- Git

## Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/nagakchalavadi-droid/playwright-e2e-r-n.git
cd playwright-e2e-r-n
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

## Project Structure

```text
playwright-e2e-r-n/
├── .github/
│   └── workflows/           # GitHub Actions workflow
├── resources/               # Test resources and fixtures
├── tests/
│   ├── api/                 # API tests
│   ├── demo/                # Demo tests
│   ├── devices/             # Device-specific tests
│   ├── e2e/                 # End-to-end tests
│   ├── functional/          # Functional tests
│   ├── helpers/             # Utilities and helpers
│   ├── page-objects/        # Page Object Models
│   └── example.spec.ts      # Starter example
├── tests-examples/          # Optional sample tests
├── vscode/
│   └── data/                # Debug and report outputs
├── package.json             # npm metadata and scripts
├── playwright.config.ts     # Playwright configuration
└── README.md                # Project guide
```

## Available Scripts

| Script | Description |
|---|---|
| `npm test` | Run all tests |
| `npm run test:ui` | Run tests in UI mode |
| `npm run test:headed` | Run tests in headed mode |
| `npm run test:debug` | Run tests in debug mode |
| `npm run test:chromium` | Run Chromium only |
| `npm run test:firefox` | Run Firefox only |
| `npm run test:webkit` | Run WebKit only |
| `npm run test:api` | Run API tests only |
| `npm run test:e2e` | Run E2E tests only |
| `npm run codegen` | Start Playwright code generator |
| `npm run report` | Open the HTML report |

## Configuration

Main configuration lives in `playwright.config.ts`.

You can customize:
- `testDir`
- retries and workers
- reporter settings
- `use.baseURL`
- browser projects

## Example Test

```typescript
import { test, expect } from '@playwright/test';

test('homepage has title', async ({ page }) => {
	await page.goto('https://example.com');
	await expect(page).toHaveTitle(/Example/);
});
```

## Reporting

After running tests, open the report with:

```bash
npm run report
```

## CI

GitHub Actions workflow is available in `.github/workflows/playwright.yml`.

## Author

Nagak Chalavadi  
GitHub: https://github.com/nagakchalavadi-droid

