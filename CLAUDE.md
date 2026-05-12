# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**I Want Control** is a comprehensive personal finance and freelance management application built with Laravel 12 (PHP 8.2+), Vue 3 + Inertia.js, and TypeScript. It covers income, expenses, investments, and freelance service hour tracking. The frontend uses Vite 6 for bundling and Tailwind CSS + Flowbite for styling.

## Development Commands

### Start Development Environment (Laravel Sail)

```bash
./vendor/bin/sail up -d        # Start Docker containers (MySQL 8.0 + Mailpit)
./vendor/bin/sail down         # Stop containers
```

After starting containers, run the app:

```bash
composer dev          # Runs queue:listen, pail (logs), and Vite concurrently
```

Or start services individually:

```bash
php artisan queue:listen --tries=1
php artisan pail
npm run dev
```

### Build

```bash
npm run build         # TypeScript compilation + Vite production build
```

### Testing

```bash
php artisan test                                         # Run all tests
./vendor/bin/pest tests/Feature/SomeTest.php             # Run single test file
./vendor/bin/pest --filter="test name"                   # Run single test by name
./vendor/bin/pest tests/Unit                             # Run only Unit suite
./vendor/bin/pest tests/Feature                          # Run only Feature suite
```

Test environment uses: SQLite (`DB_DATABASE=testing`), `CACHE_STORE=array`, `QUEUE_CONNECTION=sync`, `SESSION_DRIVER=array`.

All new features must have corresponding Pest tests.

### Code Quality

```bash
php artisan pint                # PHP code style fixer (PSR-12 + custom rules)
php artisan stan                # PHPStan static analysis (level 6, via Larastan)
php artisan rector-dry-run      # Preview Rector refactoring suggestions
php artisan rector              # Apply Rector refactoring
npm run lint                    # ESLint fix for resources/js/**
npm run format                  # Prettier format (JS, TS, Vue, CSS)
```

### Git Hooks

Git hooks are configured in `.githooks/` and activated via `git config core.hooksPath .githooks` (run automatically on `composer install`):

- **pre-push**: Runs PHPStan → Pint → Rector (dry-run) → Pest in sequence. All must pass before push.
- **commit-msg**: Enforces semantic commit messages. Allowed prefixes: `docs:` `feat:` `fix:` `perf:` `test:` `refactor:` `style:` `build:` `ci:` `chore:` `revert:` `Merge`

## Architecture

### Modular Domain Structure

The app uses domain-driven design — each feature domain lives under `app/{Domain}/` with its own controllers, models, services, repositories, routes file, middleware, and service provider. Routes are loaded directly in `bootstrap/app.php` (not via traditional `routes/web.php`). **New features must follow this same module structure.**

Current domains: **Auth**, **User**, **Dashboard**, **Project**, **Expense**, **Common**

```
app/{Domain}/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/       # Form Request validation
│   └── Resources/      # API Resources (JSON transformation)
├── Models/
├── Services/
│   ├── SomeService.php
│   └── Interfaces/SomeServiceInterface.php
├── Repositories/
│   ├── SomeRepository.php
│   └── Interfaces/SomeRepositoryInterface.php
├── Providers/{Domain}ServiceProvider.php
└── routes/{domain}-routes.php
```

Each domain's `ServiceProvider` is registered in `bootstrap/providers.php`. Route files are loaded in `bootstrap/app.php` using `withRouting()`.

### Common Module — Shared Base Classes

`app/Common/` provides the base infrastructure all domains extend:

- `Http/Controllers/Controller.php` — base controller
- `Http/Middleware/HandleInertiaRequests.php` — Inertia middleware (registered globally in `bootstrap/app.php`), shares `auth.user` with all pages
- `Repositories/BaseRepository.php` + `Interfaces/BaseRepositoryInterface.php` — generic `BaseRepository<T of Model>`
- `Services/BaseService.php` + `Interfaces/BaseServiceInterface.php` — generic `BaseService<T, R>`
- `Rules/` — custom validation rules (e.g., `EndTimeMustBeGreaterThanStartTime`)
- `Helpers/DateTimeHelper.php` — `calculate_duration()`, `add_up_times()`, `subtract_times()` — autoloaded globally
- `Helpers/MonetaryHelper.php` — `convert_to_cents()`, `convert_to_decimal()`, `calculate_total_receivable()` — autoloaded globally
- `Helpers/LoggedInUserHelper.php` (in `User` domain) — `logged_in_user_id()` — autoloaded globally

All helpers in `composer.json` autoload files section require no import — call them directly anywhere in PHP.

### Frontend (Inertia + Vue 3)

```
resources/js/
├── Pages/          # Inertia page components (one per route)
├── Components/     # Reusable Vue components
├── Composables/    # Vue 3 composables (useToast, useFetch, useFormFetch, useDarkMode, etc.)
├── Layouts/        # AuthenticatedLayout.vue (default layout), GuestLayout.vue
└── Types/          # TypeScript type definitions
```

`@/*` is aliased to `resources/js/*` in both `tsconfig.json` and `vite.config.js`.

`AuthenticatedLayout.vue` is the default layout — assigned automatically in `app.ts` unless a page overrides `layout`. It provides sidebar navigation, dark mode toggle, and toast notifications.

### Code Style Conventions (enforced by Pint)

- `declare_strict_types` required in all PHP files
- Short array syntax `[]` only
- Aligned `=` and `=>` operators in assignments
- Ordered imports; trailing commas in multiline; no unused imports
- `elseif` is disallowed — use `else if`

### Key Config Files

| File | Purpose |
|------|---------|
| `bootstrap/app.php` | Route + middleware registration (replaces traditional `routes/web.php`) |
| `bootstrap/providers.php` | Service provider registration |
| `phpstan.neon` | Larastan level 6, analyzes `app/` only |
| `rector.php` | Rector sets: deadCode, codeQuality, codingStyle, typeDeclarations, privatization, earlyReturn |
| `pint.json` | PSR-12 + strict types, aligned operators, ordered imports |
| `tsconfig.json` | TypeScript with `@/*` path alias |
| `docker-compose.yml` | MySQL 8.0 + Mailpit (via Laravel Sail) |
| `.githooks/pre-push` | Quality gate: PHPStan → Pint → Rector → Pest |
| `.githooks/commit-msg` | Semantic commit message enforcement |
