# NyumbaPro — Property Management System

NyumbaPro is a cloud-based Property Management System (PMS) built with **Laravel** and **PostgreSQL**. It helps landlords, property managers, real estate developers, SACCOs, and housing cooperatives digitize rent collection, tenant management, billing, maintenance, and financial reporting from a single platform.

> Full requirements are documented in [`docs/NyumbaPro_PRD.docx`](docs/NyumbaPro_PRD.docx).

## Features

- **Property & Unit Management** — residential, commercial, mixed-use, hostels, and more
- **Tenant Management** — profiles, lease agreements, deposits, balances, communication history
- **Automated Rent Collection** — M-Pesa STK Push, M-Pesa Paybill, bank transfer, and cash, with auto-generated receipts
- **Billing & Invoicing** — automated rent, utility, and service invoices
- **Utility Management** — meter readings and consumption-based billing
- **Maintenance Management** — request tracking, technician assignment, status updates
- **Financial Reporting** — rent collection, cash flow, income/expense, vacancy, and profitability reports
- **Role-Based Portals** — Landlord/Admin, Property Manager, Caretaker, and Tenant self-service

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 11 (PHP 8.3) |
| Database | PostgreSQL 16 |
| Cache / Queue | Redis |
| Frontend | Blade + Livewire / Vue 3 (Inertia.js) |
| Auth | Laravel Sanctum |
| Payments | M-Pesa Daraja API (STK Push, C2B Paybill) |
| Notifications | SMS (Africa's Talking) & Email (SMTP) |
| Storage | S3-compatible object storage |
| Testing | PHPUnit / Pest |
| CI/CD | GitHub Actions |

## Architecture

```
Clients (Web Dashboard / Tenant Portal / Caretaker Portal)
        │
   Nginx (HTTPS / Load Balancer)
        │
Laravel Application Server
 ├─ REST API Layer (Controllers + Form Requests)
 ├─ Auth & RBAC (Sanctum / Policies)
 ├─ Domain Services (Billing, Leases, Maintenance, Utilities)
 └─ Queue Workers (Invoices, Reminders, Notifications)
        │
 ┌──────┴───────┬────────────────┐
 PostgreSQL      Redis        File Storage
 (primary DB)   (cache/queue)  (receipts, docs)
        │
External Integrations: M-Pesa · SMS/Email Gateway
```

A detailed system architecture diagram and entity-relationship diagram are included in the [PRD](docs/NyumbaPro_PRD.docx).

## Getting Started

### Prerequisites

- PHP >= 8.3
- Composer
- PostgreSQL >= 16
- Redis
- Node.js >= 18 & npm

### Installation

```bash
# Clone the repository
git clone https://github.com/bkoimett/nyumbapro.git
cd nyumbapro

# Install PHP dependencies
composer install

# Install frontend dependencies
npm install

# Copy environment file and configure
cp .env.example .env
php artisan key:generate
```

Update `.env` with your PostgreSQL and M-Pesa Daraja credentials:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=nyumbapro
DB_USERNAME=postgres
DB_PASSWORD=

MPESA_CONSUMER_KEY=
MPESA_CONSUMER_SECRET=
MPESA_SHORTCODE=
MPESA_PASSKEY=
MPESA_ENV=sandbox
```

```bash
# Run migrations and seed sample data
php artisan migrate --seed

# Start the queue worker (separate terminal)
php artisan queue:work

# Start the development server
php artisan serve
npm run dev
```

Visit `http://localhost:8000`.

### Running Tests

```bash
php artisan test
```

## Project Structure

```
app/
 ├─ Http/Controllers/Api/   # REST API controllers
 ├─ Http/Requests/          # Form request validation
 ├─ Models/                 # Eloquent models
 ├─ Policies/               # RBAC authorization policies
 ├─ Services/               # Domain services (Billing, Leases, Maintenance...)
 └─ Jobs/                   # Queued jobs (invoicing, M-Pesa, notifications)
database/
 ├─ migrations/
 └─ seeders/
docs/
 └─ NyumbaPro_PRD.docx      # Full project requirements document
```

## Roadmap

- [ ] Phase 1 — Foundation (auth, RBAC, schema, CI)
- [ ] Phase 2 — Core Domain (properties, units, tenants, leases)
- [ ] Phase 3 — Billing & Payments (invoicing, M-Pesa)
- [ ] Phase 4 — Operations (utilities, maintenance, notifications)
- [ ] Phase 5 — Reporting & Portals (dashboards, tenant/caretaker portals)
- [ ] Phase 6 — Hardening & Launch (security review, UAT, deployment)

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss any significant change.

## License

This project is proprietary and developed for Boot Bug International. All rights reserved unless otherwise licensed.

## Author

**Benjamin Kiprotich Koimett**
GitHub: [@bkoimett](https://github.com/bkoimett)