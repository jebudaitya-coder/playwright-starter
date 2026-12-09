# Playwright Starter

[![Playwright Tests](https://github.com/jebudaitya-coder/playwright-starter/actions/workflows/tests.yml/badge.svg)](https://github.com/jebudaitya-coder/playwright-starter/actions/workflows/tests.yml)
[![Playwright](https://img.shields.io/badge/Playwright-1.59.1-45ba4b)](https://playwright.dev/)

A TypeScript test automation starter containing **103 Playwright tests**: 88 UI tests and 15 API tests.

The UI suite exercises the Sauce Demo storefront in a real Chromium browser, covering login, inventory, sorting, product details, cart behavior, and checkout. The API suite uses a bundled zero-dependency Node.js mock server, so API tests can run deterministically without access to an external service.

## Why this project is useful

- Covers both browser and API testing in one Playwright workspace.
- Uses the Page Object Model for maintainable UI interactions.
- Includes reusable test data and a custom logged-in fixture.
- Starts the mock API automatically through Playwright's `webServer` configuration.
- Generates HTML reports, screenshots on failure, and traces on first retry.
- Runs in parallel and is configured for strict CI retries and `forbidOnly` protection.
- Includes a GitHub Actions workflow that installs dependencies and browsers, runs all tests, and uploads the HTML report.

## Requirements

- Node.js 20 or later
- npm
- Internet access for the initial dependency and browser installation
- Chrome support or Linux dependencies when running Chromium in a container or CI

UI tests require access to <https://www.saucedemo.com>. API tests run locally and do not require an external API.

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/jebudaitya-coder/playwright-starter.git
   cd playwright-starter
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Install the Playwright Chromium browser and system dependencies:

   ```bash
   npx playwright install --with-deps
   ```

4. Run the complete test suite:

   ```bash
   npm test
   ```

After the run, open the generated report:

```bash
npm run report
```

## Running tests

| Command | Purpose |
| --- | --- |
| `npm test` | Run all 103 UI and API tests |
| `npm run test:ui` | Run the UI project only |
| `npm run test:api` | Run the API project only |
| `npm run test:headed` | Run all tests with a visible browser, serially |
| `npm run test:debug` | Enable Playwright debug mode with one worker |
| `npm run mock-api` | Start the mock API manually |
| `npm run report` | Open the most recent HTML report |

Useful Playwright CLI examples:

```bash
npx playwright test tests/ui/login.spec.ts
npx playwright test --project=ui --grep "checkout"
npx playwright test --project=api --grep "POST /login"
```

For headed browser debugging on Windows, PowerShell, or Unix-like shells:

```bash
npm run test:headed -- --grep "standard_user"
```

## Mock API

The mock server is implemented in [`mock-api/server.mjs`](mock-api/server.mjs). Playwright starts it automatically before API tests and reuses an existing server locally.

- Default address: `http://localhost:3100`
- Health endpoint: `GET /health`
- Product endpoints: `/products`, `/products/categories`, `/products/:id`
- User endpoints: `/users`, `/users/:id`
- Authentication: `POST /login`
- Post endpoints: `/posts`, `/posts/:id`

To use another port, set `MOCK_API_PORT` before running tests:

```bash
# Windows PowerShell
$env:MOCK_API_PORT="3200"
npm run test:api
```

```bash
# macOS/Linux
MOCK_API_PORT=3200 npm run test:api
```

## Project structure

```text
.
├── data/                 # Shared typed product and user test data
├── fixtures/             # Custom Playwright fixtures
├── mock-api/             # Local Node.js REST mock server
├── page-objects/         # Page Object Model classes
├── tests/
│   ├── api/              # Mock REST API tests
│   └── ui/               # Login, product, cart, and checkout tests
├── playwright.config.ts  # Projects, reporter, browser, and webServer settings
├── package.json          # Scripts and dependencies
└── tsconfig.json         # Strict TypeScript configuration
```

## Configuration

The [`playwright.config.ts`](playwright.config.ts) file defines two projects:

- `ui`: Desktop Chrome with `https://www.saucedemo.com` as the base URL.
- `api`: API requests to the local mock server.

Shared Playwright behavior includes:

- Parallel test execution
- HTML reporting
- Screenshots only for failures
- Traces on first retry
- `data-test` as the test ID attribute
- One retry in CI
- `forbidOnly` enabled in CI

CI runs on Ubuntu with Node.js 24 through [`.github/workflows/tests.yml`](.github/workflows/tests.yml).

## Adding tests

Place UI specs in `tests/ui/` and API specs in `tests/api/`. Use the existing Page Object classes for UI flows and the custom `test` export from [`fixtures/test-fixtures.ts`](fixtures/test-fixtures.ts) when a test needs a logged-in inventory page.

Example:

```typescript
import { test, expect } from '../../fixtures/test-fixtures'

test('logged-in inventory page is loaded', async ({ loggedInPage }) => {
  await expect(loggedInPage.title).toBeVisible()
})
```

## Where to get help

- Search the [Playwright documentation](https://playwright.dev/docs/intro) for framework usage and API details.
- Review existing specs and Page Object classes for project-specific patterns.
- Open a [GitHub Issue](https://github.com/jebudaitya-coder/playwright-starter/issues) for bugs, missing coverage, or documentation problems.
- Check the latest Playwright HTML report or trace under `test-results/` after a local failure.

## Maintainers and contributing

This repository is maintained by [jebudaitya-coder](https://github.com/jebudaitya-coder).

Contributions are welcome:

1. Fork the repository and create a focused branch.
2. Keep test names descriptive and prefer Page Object methods over repeated UI selectors.
3. Reuse shared data and fixtures instead of duplicating setup.
4. Run `npm test` and inspect `npm run report` before opening a pull request.
5. Describe the behavior covered and include screenshots or a report for failures when relevant.

For the repository owner or maintainers, `npm test` should pass before merging changes. Failed UI runs may also depend on the availability of Sauce Demo, while the API suite is intended to remain fully offline through the bundled mock server.
