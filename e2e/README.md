# End-to-End Tests

This directory contains the standalone Playwright project for browser-based end-to-end tests across the Media Manager applications. Keeping it separate gives E2E tests their own NPM dependencies and scripts without requiring an NPM project at the repository root.

The E2E project requires Node.js 20 or newer.

The Playwright configuration defines Chromium, Firefox, and WebKit browser projects. From this directory, install the locked NPM dependencies and browser binaries with:

```powershell
npm ci
npm run install:browsers
```

Once test files exist, run them with `npm test` or open Playwright UI mode with `npm run test:ui`. Open the HTML report with `npm run show-report` after a test run.

Test files belong in `tests/`. No application workflows or server startup commands are configured yet; define those when the applications have runnable development commands and specific end-to-end workflows are selected.
