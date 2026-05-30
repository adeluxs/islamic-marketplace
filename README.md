# WaslMart — Verified Halal Marketplace

Production-ready, compliance-first referral marketplace for prophetic medicine and halal wellness vendors.

## Legal Positioning

- Digital intermediary only (no cart, no checkout, no payment processing)
- No medical claims by platform
- Vendors must accept compliance declaration and seller terms
- Mandatory legal docs: Terms of Service, Seller Agreement, Privacy Policy, Medical Disclaimer, Compliance Disclosure
- Admin-editable legal and compliance content from dashboard

## Implemented Core Modules

- Role system: `admin`, `vendor`, `user`, `moderator`
- Vendor onboarding + moderation workflow
- Product listing submission with approval queue
- AI-style claim keyword detection and moderation flagging
- Multi-level verification badges
- Lead click tracking (WhatsApp, website, Instagram)
- Monthly invoice generation + CSV export
- Sponsorship content + click/impression metrics model
- Audit logs, listing reports, vendor strikes + auto-suspend after 3 strikes
- REST API under `/api/v1`
- PWA build support via `vite-plugin-pwa`

## Tech Stack

- Laravel 12
- Blade + Tailwind CSS
- Vite + PWA plugin
- SQLite/MySQL compatible schema

## Quick Start

1. Install dependencies
	- `composer install`
	- `npm install`
2. Configure environment
	- Copy `.env.example` to `.env` (already scaffolded by Laravel)
	- Set database credentials
3. Migrate and seed
	- `php artisan migrate:fresh --seed`
4. Build assets
	- `npm run build`
5. Run app
	- `php artisan serve`

## Default Seed Accounts

- Admin: `admin@propheticwellness.test` / `password`
- User: `test@example.com` / `password`

## Important Notes

- Product and certification files are stored on private storage.
- Certification file paths are stored encrypted.
- This architecture is prepared for future payment/escrow/shipping modules without changing core referral logic.

## Operations

- Queue worker deployment profile: [docs/queue-production.md](docs/queue-production.md)
