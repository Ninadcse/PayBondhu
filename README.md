# PayBondhu

**Business Transfer Management Platform — Web + Android**

PayBondhu is being developed as a business-focused platform to help organisations record, review, approve and reconcile payment-related activities.

> **Current release status:** Demo / mock mode only. The links and capabilities below are planning information, not proof that every feature is implemented or tested. PayBondhu must not be used to receive, hold, transmit or settle real customer funds unless the relevant activities have been legally assessed and all required authorisations and partner approvals are in place.

## Product direction

The initial product direction is a B2B SaaS tool for businesses that need better visibility and control over payment workflows.

Planned capabilities (confirm against the actual code before representing as available):
- Money-in and money-out records
- Payment request and approval workflows
- Transaction status tracking
- Reconciliation and exception reporting
- User roles and activity history
- Business dashboards and exports
- Responsive web experience and Android app

## Demo links

- Website: https://paybondhu.vercel.app
- Transfers demo: https://paybondhu.vercel.app/app/transfers
- Status page: https://paybondhu.vercel.app/status

These links were supplied during project planning. Verify availability and behaviour before sharing with customers.

## Repository layout

The intended monorepo structure is:

```text
paybondhu/
├── apps/
│   ├── web/       # Web application (actual folder may differ)
│   └── mobile/    # Expo / React Native app (if present)
├── docs/
├── .github/
├── .gitignore
├── .env.example
└── README.md
```

Do not create empty app folders just to match this diagram. Update this section to reflect the actual repository.

## Getting started

1. Install the Node.js version required by the project.
2. Install dependencies using the package manager and lockfile already present in the repository.
3. Copy `.env.example` to the environment file required by the app (for example `.env.local`).
4. Fill in values using development-only credentials. Never commit real secrets.
5. Run the exact scripts defined in the relevant `package.json`.

The exact install, development, test and build commands must be confirmed from the project's package files before use.

## Deployment

See [Deployment Guide](docs/DEPLOYMENT.md). Do not deploy until the production build, environment variables, database, authentication, backups and security controls have been checked.

## Security

See [Security Policy](SECURITY.md). Keep the repository private while it contains proprietary code. Enable secret scanning and dependency alerts where available. Never commit `.env` files, private keys, access tokens, customer data or production database dumps.

## Regulatory boundary

PayBondhu's initial SaaS concept is limited to workflow management and recordkeeping. Actual payment execution, custody, remittance, wallet, settlement or payment aggregation may be regulated. Obtain Bangladesh-specific legal advice and confirm the required Bangladesh Bank approvals and partner arrangements before enabling any real-money functionality. International launch requires a separate legal review for each country.

## Documentation

- [Product overview](docs/PRODUCT_OVERVIEW.md)
- [Architecture (proposed)](docs/ARCHITECTURE.md)
- [Deployment guide](docs/DEPLOYMENT.md)
- [Security checklist](docs/SECURITY_CHECKLIST.md)
- [Compliance considerations](docs/COMPLIANCE.md)
- [Pilot and launch plan](docs/GO_TO_MARKET.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)

## Licence

No open-source licence is included. Unless the owner adds a licence, do not assume others have permission to reuse, modify or redistribute this code.
