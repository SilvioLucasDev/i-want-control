# I Want Control

A comprehensive personal finance and freelance management application built with **Laravel 12**, **Vue 3**, **Inertia.js**, and **TypeScript**.

## Features

- **Income tracking** — record and categorize all revenue sources
- **Expense management** — track outgoings by category and payment method
- **Investment portfolio** — monitor and manage investment entries
- **Freelance hour control** — log project activities, track hours worked, and calculate receivables based on hourly rates
- **Financial dashboard** — consolidated overview with charts (ApexCharts) across all modules
- **Settings** — manage payment methods, investment types, and project configurations
- **Data export** — export financial data for reporting

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 12 (PHP 8.2+) |
| Frontend | Vue 3 + Inertia.js 2.0 + TypeScript 5.6 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 3.4 + Flowbite |
| Database | MySQL 8.0 |
| Authentication | Laravel Sanctum |
| Charts | ApexCharts |
| Dev environment | Laravel Sail (Docker) |

## Requirements

- Docker + Docker Compose (for Laravel Sail)
- PHP 8.2+ (if running outside Sail)
- Node.js 20+
- Composer 2

## Getting Started

### 1. Clone and install dependencies

```bash
git clone <repository-url>
cd i-want-control

composer install
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
php artisan key:generate
```

Edit `.env` and set your `APP_NAME`, `DB_*` credentials, and any other values.

### 3. Start Docker services (Laravel Sail)

```bash
./vendor/bin/sail up -d
```

This starts:
- **MySQL 8.0** on port `3306` (forwarded via `FORWARD_DB_PORT`)
- **Mailpit** on port `8025` (email testing UI) and `1025` (SMTP)
- **Laravel app** (PHP 8.5) on port `80`

### 4. Run migrations

```bash
php artisan migrate
```

### 5. Start the development server

```bash
composer dev
```

This runs concurrently:
- `php artisan queue:listen --tries=1`
- `php artisan pail --timeout=0` (log viewer)
- `npm run dev` (Vite HMR)

The app is available at `http://localhost`.

## Development Commands

### Testing

All features must be covered by tests. The project uses **Pest 4.0**.

```bash
php artisan test                                         # Run all tests
./vendor/bin/pest tests/Feature/SomeTest.php             # Single test file
./vendor/bin/pest --filter="test name"                   # Single test by name
./vendor/bin/pest tests/Unit                             # Unit suite only
./vendor/bin/pest tests/Feature                          # Feature suite only
```

Test environment uses SQLite in-memory, array cache, sync queue, and array sessions — no Docker needed for tests.

### Code Quality

```bash
php artisan pint                # Fix PHP code style (PSR-12 + project rules)
php artisan stan                # Static analysis — PHPStan level 6 via Larastan
php artisan rector-dry-run      # Preview automated refactoring suggestions
php artisan rector              # Apply Rector refactoring
npm run lint                    # ESLint auto-fix for resources/js/**
npm run format                  # Prettier format (JS, TS, Vue, CSS)
```

### Build

```bash
npm run build                   # TypeScript check + Vite production build
```

## Git Workflow

### Hooks

Git hooks live in `.githooks/` and are activated automatically on `composer install`:

**pre-push** — runs the full quality gate before any push:
1. PHPStan static analysis
2. Pint style check
3. Rector dry-run
4. Pest test suite

All steps must pass. A failing push means fixing the issue locally first.

**commit-msg** — enforces semantic commit messages. Every commit must start with one of:

```
feat:     New feature
fix:      Bug fix
refactor: Code restructuring without behavior change
test:     Adding or updating tests
chore:    Build process, dependencies, tooling
docs:     Documentation changes
style:    Formatting only
perf:     Performance improvement
ci:       CI/CD changes
build:    Build system changes
revert:   Revert a previous commit
```

## Architecture

The app follows **domain-driven design** — each feature lives in its own module under `app/{Domain}/`:

```
app/
├── Auth/
├── Common/         # Shared base classes, helpers, middleware
├── Dashboard/
├── Expense/        # Expenses, payment methods, categories
├── Project/        # Projects and activity postings (freelance)
└── User/
```

Each domain contains its own controllers, models, services, repositories, form requests, API resources, service provider, and route file. Routes are registered in `bootstrap/app.php` — there is no `routes/web.php`.

### Shared Helpers (globally available, no import needed)

| Helper | Location |
|--------|----------|
| `logged_in_user_id()` | `app/User/Helpers/LoggedInUserHelper.php` |
| `convert_to_cents()`, `convert_to_decimal()`, `calculate_total_receivable()` | `app/Common/Helpers/MonetaryHelper.php` |
| `calculate_duration()`, `add_up_times()`, `subtract_times()` | `app/Common/Helpers/DateTimeHelper.php` |

### Frontend

Inertia.js connects Laravel controllers directly to Vue page components. Each route renders a component from `resources/js/Pages/`. The default layout (`AuthenticatedLayout.vue`) wraps all authenticated pages with sidebar navigation, dark mode support, and toast notifications.

```
resources/js/
├── Pages/          # One component per route (mirrors backend routes)
├── Components/     # Shared UI components (tables, modals, inputs, badges)
├── Composables/    # Vue 3 state logic (useToast, useFetch, useFormFetch, etc.)
├── Layouts/        # Page wrappers
└── Types/          # TypeScript definitions
```

## Tooling Reference

| Tool | Config | Purpose |
|------|--------|---------|
| Pest | `tests/Pest.php` | PHP testing framework |
| PHPStan + Larastan | `phpstan.neon` | Static analysis (level 6) |
| Laravel Pint | `pint.json` | PHP code style (PSR-12 + strict types) |
| Rector | `rector.php` | Automated PHP refactoring |
| ESLint | `eslint.config.js` | Vue + TypeScript linting |
| Prettier | `.prettierrc` | Frontend code formatting |
| Laravel Sail | `docker-compose.yml` | Docker dev environment |
| Mailpit | via Sail | Email testing UI at `http://localhost:8025` |
| Log Viewer | via `opcodesio/log-viewer` | In-app log browser |
| LaraDumps | dev only | Debug dump viewer |
