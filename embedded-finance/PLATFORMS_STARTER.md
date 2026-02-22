# Stripe Issuing + Financial Accounts for platforms starter guide

This guide explains how to use the `embedded-finance` sample as the starting point for your own Stripe platform integration.

Use this guide alongside [`README.md`](./README.md) for local setup.

## 1) What this sample already gives you

The app already models a platform architecture:

- Creates connected accounts for users (`src/pages/api/register.ts`)
- Requests capabilities for Issuing + Financial Accounts (`src/pages/api/register.ts`)
- Creates a Financial Account for each connected account (`src/pages/api/register.ts`)
- Starts Connect onboarding (`src/pages/api/onboard.ts`)
- Creates Connect embedded components sessions (`src/pages/api/create_account_session.ts`)
- Uses `stripeAccount` request scoping across Issuing and Financial Accounts APIs

## 2) Initial setup for your own platform

1. Copy environment variables:

   ```bash
   cp .env.example .env
   ```

2. Set these required values in `.env`:
   - `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
   - `STRIPE_SECRET_KEY`
   - `NEXTAUTH_SECRET`
   - `NEXTAUTH_URL`
   - `CONNECT_ONBOARDING_REDIRECT_URL`

3. Keep `NEXT_PUBLIC_DEMO_MODE="false"` so onboarding and KYC behave like a real integration.

4. Run migrations and start the app:

   ```bash
   npx prisma migrate dev
   npm run dev
   ```

## 3) Integration map: where to customize first

### Account lifecycle

- **Create connected account:** `src/pages/api/register.ts`
  - Update account creation fields to match your product and legal flow.
  - Keep Issuing and Financial Accounts capabilities aligned with your product scope.
- **Onboarding and KYC:** `src/pages/api/onboard.ts`
  - Replace demo shortcuts with real user-provided business and representative data.
- **Onboarding links:** `src/utils/onboarding-helpers.ts`
  - Ensure return/refresh URLs match your frontend routes.

### Financial account flows

- **Inbound test credits:** `src/pages/api/create_receivedcredit.ts`
- **Outbound payments/transfers:** `src/pages/api/send_money.ts`
- **Financial account read models:** `src/utils/stripe-helpers.ts`

### Issuing flows

- **Cardholders and cards APIs:** `src/pages/api/cardholders.ts`, `src/pages/api/cards/index.ts`
- **Card controls:** `src/pages/api/cards/[cardId]/switch-card-status.ts`
- **Card detail reveal session:** `src/pages/api/cards/[cardId]/card-keys.ts`

### Connect embedded components

- **Account session creation:** `src/pages/api/create_account_session.ts`
  - Enable only the components/features you want surfaced in your UI.

## 4) Production hardening checklist

Before production, add these items:

1. **Webhook-driven state management**
   - Persist account requirement/capability updates from Stripe webhooks instead of polling-only logic.
2. **Idempotency + retries**
   - Use idempotency keys for account/card/funding creation endpoints.
3. **Authorization model**
   - Enforce tenant scoping for every API route using your own org/user model.
4. **Observability**
   - Add structured logs and request tracing around Stripe API calls.
5. **Data governance**
   - Audit what PII is stored, encrypted, and retained.
6. **Environment separation**
   - Separate test/live keys and databases, and validate env config at boot.

## 5) Common first changes teams make

- Replace sample auth and user model with your existing auth provider.
- Remove demo/test-data UI and APIs not needed for your MVP.
- Restrict enabled countries/currencies to your launch market.
- Add internal admin tooling for support operations (re-onboarding, card freeze, funding flow review).

---

Treat this sample as a reference architecture for Stripe API sequencing, then swap in your product-specific onboarding, permissions, and operational controls.
