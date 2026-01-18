# Recipes App - Test Samples

This repository contains test samples from the Recipes Laravel application. These tests demonstrate both API testing with PHPUnit and UI testing with Cypress.

## Structure

- `tests/` - PHPUnit tests (Laravel)
  - `Feature/` - Feature tests including Auth, Ingredient, Recipe, and Profile tests
  - `Unit/` - Unit tests
- `cypress/` - Cypress E2E tests
  - `e2e/` - Test specifications (authentication, favorites, recipe-search)
  - `support/` - Support files
- `phpunit.xml` - PHPUnit configuration
- `cypress.config.cjs` - Cypress configuration

## PHPUnit Tests (API Testing)

### Feature Tests
- **Auth Tests**: User registration, email verification, password reset/update
- **IngredientApiTest.php**: Tests for ingredient CRUD operations
- **RecipeApiTest.php**: Tests for recipe search and management
- **ProfileTest.php**: Tests for user profile management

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

## Requirements
- PHP 8.1+, Laravel 11+, PHPUnit 10+ (for PHPUnit tests)
- Node.js 14+, Cypress 13+ (for Cypress tests)

## Notes
These are sample tests that can be extended for your own projects.
