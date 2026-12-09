# PayBondhu Technical MVP Plan

## Product surfaces
- Customer web app and Android app
- Agent web/mobile workspace
- Operations and compliance console

## MVP: demo-only scope
1. Phone/email sign-up and demo authentication.
2. Customer profile and language preference (Bangla/English).
3. Service catalogue with demo provider labels.
4. Transfer request form with sender/receiver provider, amount and masked demo account reference.
5. Fee preview and confirmation.
6. Simulated transaction state timeline and demo receipt.
7. Agent request queue and manual demo status handling.
8. Demo cash/float records, explicitly not redeemable.
9. Admin review, support ticket and audit log.
10. Basic daily activity and reconciliation report using synthetic records.

## Excluded from MVP
- Real payment initiation or settlement
- Customer wallet or stored value
- Real cash-in/cash-out or cash delivery
- Collection or storage of provider PINs, OTPs or credentials
- Unapproved provider API access or use of provider logos
- Credit, lending, investment or remittance features

## Proposed stack (validate against current repository before changing)
- Web: Next.js + TypeScript
- Android: Expo / React Native + TypeScript
- Backend: Supabase/PostgreSQL or a TypeScript API
- Authentication: managed auth with MFA for privileged roles
- Tests: unit, integration, end-to-end and accessibility
- CI: GitHub Actions

## Security architecture
- Server-side authorization for every sensitive action.
- Role-based access control: customer, agent, support, compliance, finance, admin.
- Synthetic data in development and preview.
- Secrets stored only in managed secret storage; never commit credentials.
- Idempotency, rate limits, audit events and secure session handling.
- No client-side success status for transactions.
- Future provider adapters disabled by default; require partner authorization, sandbox certification and compliance sign-off.
- Append-only journal and independent reconciliation for any future authorized money movement.

## Acceptance criteria
- User can complete a full simulated transfer request on mobile and desktop.
- Fees and demo-only status are clear before confirmation.
- Transaction states are server controlled and auditable.
- Unauthorized roles cannot access agent/admin functions.
- No real provider credentials or customer financial data are present.
- Automated checks pass before merging.
