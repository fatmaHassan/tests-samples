# Recipes App - Test Samples

This repository contains test samples from the Recipes Laravel application. These tests demonstrate API testing with PHPUnit, UI testing with Cypress, and E2E testing with Playwright.

## Structure

- `tests/` - PHPUnit and Playwright tests
  - `Feature/` - Feature tests including Auth, Ingredient, Recipe, and Profile tests
  - `Unit/` - Unit tests (including RecipeServiceTest)
  - `e2e/` - Playwright E2E tests (dashboard, home-guest, auth-helpers)
- `cypress/` - Cypress E2E tests
  - `e2e/` - Test specifications (authentication, favorites, recipe-search)
  - `support/` - Support files
- `phpunit.xml` - PHPUnit configuration
- `cypress.config.cjs` - Cypress configuration
- `playwright.config.js` - Playwright configuration

## PHPUnit Tests (API Testing)

### Feature Tests
- **Auth Tests**: User registration, email verification, password reset/update
- **IngredientApiTest.php**: Tests for ingredient CRUD operations
- **RecipeApiTest.php**: Tests for recipe search and management
- **ProfileTest.php**: Tests for user profile management

### Unit Tests
- **RecipeServiceTest.php**: Tests for recipe service functionality (ingredient search)

### Running PHPUnit Tests
```bash
php artisan test
php artisan test tests/Feature/IngredientApiTest.php
```

## Cypress Tests (UI Testing)

### E2E Tests
- **authentication.cy.js**: User login and registration flows
- **favorites.cy.js**: Adding/removing recipes from favorites
- **recipe-search.cy.js**: Recipe search functionality

### Running Cypress Tests
```bash
npm run cypress:open
npm run cypress:run
```

## Playwright Tests (E2E Testing)

### E2E Tests
- **dashboard.spec.js**: Dashboard tests (requires authentication)
- **home-guest.spec.js**: Home page tests for guest users
- **auth-helpers.js**: Authentication helper functions and fixtures

### Running Playwright Tests
```bash
# Run all tests
npm run test:e2e

# Run tests in UI mode (interactive)
npm run test:e2e:ui

# Run tests in headed mode (see browser)
npm run test:e2e:headed

# Run tests in debug mode
npm run test:e2e:debug

# Run specific test file
npx playwright test tests/e2e/dashboard.spec.js

# Run tests in specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

For more Playwright testing options, see [tests/e2e/README.md](tests/e2e/README.md).

## Requirements
- PHP 8.1+, Laravel 11+, PHPUnit 10+ (for PHPUnit tests)
- Node.js 14+, Cypress 13+ (for Cypress tests)
- Node.js 14+, Playwright (for Playwright tests)

## Notes
These are sample tests that can be extended for your own projects.
