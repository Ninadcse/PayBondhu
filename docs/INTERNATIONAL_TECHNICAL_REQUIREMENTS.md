# International Technical Requirements

## Core principle
One shared product codebase with country-specific configuration and strict isolation. Country configuration must never be used as a substitute for legal approval.

## Localization
- Initial languages: Bangla (bn) and English (en).
- All UI strings stored in translation resources; no hard-coded user-facing strings.
- Locale-aware date, time, number and currency formatting.
- Right-to-left support may be added if a target market requires it.
- Store canonical timestamps in UTC and render in the user's configured timezone.
- Support country-specific address and phone-number formats.
- Provide translated legal terms, privacy notices, fee disclosures and support content approved by local counsel.

## Country configuration
Each country configuration should include:
- ISO country code
- permitted languages and default locale
- supported currencies and minor-unit precision
- timezone
- enabled service types
- transaction limits and fee schedules
- KYC/KYB policy reference
- provider catalogue and integration status
- legal entity and licensed partner identifiers
- data retention and residency policy
- country service activation state

Never store sensitive credentials or confidential partner configuration in source control.

## Currency and money representation
- Never use floating-point arithmetic for money.
- Store monetary values as integer minor units with an explicit ISO currency code and currency precision.
- Do not assume all currencies have two decimal places.
- Store the quoted exchange rate, source, timestamp, spread/fee and quote expiry where FX is lawfully supported.
- Never silently convert between currencies.
- Clearly display source amount, destination amount, rate, fees and final amount before confirmation.

## Data separation and privacy
- Enforce tenant and country scope on the server for every read and write.
- Use database constraints and row-level security where appropriate.
- Keep country-specific data residency configurable.
- Minimize personal data; encrypt sensitive fields and tightly control staff access.
- Support country-specific retention, access, correction and deletion workflows subject to applicable financial recordkeeping duties.
- Do not move personal data across borders without the required legal basis and safeguards.

## Payment integration boundary
- Provider adapters are disabled by default.
- Every adapter is scoped to a country, legal entity, approved partner, service and environment.
- Use partner sandbox credentials only in test environments.
- Verify signed callbacks, use idempotency keys, replay protection, reconciliation and exception queues.
- Never collect provider PINs or OTPs.
- Only trusted partner evidence may transition a live transaction to success.
- A failed or timed-out transaction must be queried/reconciled; never blindly retry a money movement.

## Operations
- Separate country-level dashboards, limits, support queues and reconciliation.
- Record actor, role, country, entity, timestamp, request ID and before/after state in audit events.
- Add kill switches per country, provider and service type.
- Monitor fraud, sanctions alerts, failed transactions, unusual agent activity, liquidity and reconciliation breaks.

## Architecture recommendation
Keep a modular monolith initially rather than premature microservices:
- identity and access
- customer and business profiles
- country and provider configuration
- service catalogue and quote engine
- transaction orchestration
- ledger and reconciliation
- agent operations
- compliance cases
- support and notifications
- reporting and audit

Split services only when scale, resilience or regulatory isolation requires it.
