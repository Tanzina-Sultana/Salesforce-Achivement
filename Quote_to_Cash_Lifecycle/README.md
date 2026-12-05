# Quote-to-Cash Lifecycle: Salesforce to Stripe Payments

[![Validate](https://github.com/Tanzina-Sultana/quote-to-cash-lifecycle/actions/workflows/validate.yml/badge.svg)](https://github.com/Tanzina-Sultana/quote-to-cash-lifecycle/actions/workflows/validate.yml)

This is a complete quote-to-cash build on Salesforce. It covers configuring and pricing a subscription deal, routing discounts for approval, turning the accepted quote into an order and a contract, and invoicing the order in **Stripe**. Payment status flows back into Salesforce through a signed webhook. Renewals and mid-term amendments are included, with proration and co-termination.

It runs in a **free Salesforce Developer org** and a **Stripe test-mode account**, with no paid licenses.

```mermaid
flowchart LR
    A[Product catalog<br/>bundles + tiers] --> B[Quote<br/>volume pricing]
    B --> C{Discount<br/>> 10%?}
    C -- yes --> D[Approval<br/>manager / Finance]
    C -- no --> E[Accepted]
    D --> E
    E -->|Flow| F[Contract + Order]
    F -->|Activate| G[Stripe invoice]
    G -->|Webhook| H[Paid / Failed<br/>on the Order]
    F --> I[Amendment<br/>prorated, co-termed]
    F --> J[Renewal<br/>90 days out, +uplift]
    I --> F
    J --> B
```

## What it does

| Lifecycle stage | How it works | Built with |
|---|---|---|
| **Product & price configuration** | Subscription, bundle, add-on and one-time products. Each product has a billing type and a term length. Bundles add their required components at $0. | `Product2` fields, `Product_Option__c`, `PricingService` |
| **Pricing & discounting** | Volume tiers by product family (100+ 5%, 500+ 10%, 2000+ 15%). The tiers are stored as custom metadata, so Ops can change pricing without a deploy. Reps can override with a manual discount. No line can go above 40%. | `Volume_Discount_Tier__mdt`, Apex trigger, validation rule |
| **Quotes & approvals** | The highest line discount is rolled up to the quote. Above 10% the quote goes to the submitter's manager, and above 25% Finance must approve too. A discounted quote can't be accepted until it's approved. If the discount goes up after approval, the quote must be approved again. | Approval process, field updates, `Accept_Requires_Approval` rule |
| **Contracts & orders** | Accepting a quote fires a record-triggered Flow. The Flow creates an activated contract, a draft order and the order products. Subscription lines run to the contract end date. The opportunity is closed as won. | `Quote_Accepted_Create_Order` Flow, `QuoteToOrderService` |
| **Billing & payments** | Activating an order fires a Flow on its async path. The Flow finds or creates the Stripe customer, builds and finalizes the invoice, and saves the hosted payment link on the order. | `Order_Activated_Send_Stripe_Invoice` Flow, Named Credential, `StripeInvoicingService` |
| **Payment status** | A Stripe webhook updates the order to Paid, Payment Failed or Voided. Every event is checked against Stripe's signature, logged once and stored as a reconciliation record. | Apex REST + Site, `StripeSignature`, `Payment_Event__c` |
| **Amendments** | An amendment quote prices only the change, prorated by day to the contract end date. The resulting order stays on the same contract (co-termination). | `AmendmentService`, `ProrationCalculator` |
| **Renewals** | A nightly job creates a renewal opportunity and quote 90 days before the contract ends. It includes any seats added by amendments and applies a configurable price uplift. | `RenewalBatch` (Schedulable), `RenewalService` |
| **Release & quality** | 23 Apex test methods run against a mock Stripe API. A CI pipeline checks syntax and XML on every push, and runs a check-only deploy plus tests when an org is connected. | GitHub Actions, `StripeHttpMock` |

## Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Rep as Sales rep
    participant Q as Quote + lines
    participant F1 as Flow: Quote Accepted
    participant O as Order / Contract
    participant F2 as Flow: Order Activated (async)
    participant S as Stripe API
    participant W as Webhook (Apex REST)

    Rep->>Q: Add lines (tier discount, bundle components)
    Q-->>Rep: Max discount > 10% → submit for approval
    Rep->>Q: Status = Accepted
    Q->>F1: record-triggered, after save
    F1->>O: create Contract (activated), Order + Order Products
    Rep->>O: Activate order
    O->>F2: AsyncAfterCommit path
    F2->>S: customer → invoice → invoice items → finalize<br/>(Idempotency-Key on every call)
    S-->>O: invoice id + hosted payment link
    S->>W: invoice.paid / invoice.payment_failed (signed)
    W->>W: verify HMAC-SHA256 signature, de-duplicate event id
    W->>O: Payment Status = Paid, Paid Date
```

More detail: [docs/architecture.md](docs/architecture.md).

### Data model additions

| Object | Fields added |
|---|---|
| Account | `Stripe_Customer_Id__c` |
| Product2 | `Billing_Type__c` (Recurring / One-Time), `Subscription_Term_Months__c` |
| Quote | `Quote_Type__c` (New / Amendment / Renewal), `Source_Contract__c`, `Amendment_Effective_Date__c`, `Max_Line_Discount__c`, `Approval_Status__c`, `Approval_Required__c` (formula) |
| QuoteLineItem | `Tier_Discount_Percent__c`, `Manual_Discount__c`, `Is_Bundle_Component__c`, `Bundle_Product__c`, `Proration_Multiplier__c` |
| Order | `Payment_Status__c`, `Stripe_Invoice_Id__c`, `Stripe_Hosted_Invoice_URL__c`, `Paid_Date__c`, `Stripe_Sync_Error__c` |
| Contract | `Renewal_Opportunity__c` |
| **Product_Option__c** (new) | Bundle → component product, quantity per bundle, required |
| **Payment_Event__c** (new) | Stripe event id (unique), type, invoice id, amount, payload, processing result |
| **Volume_Discount_Tier__mdt** | Product family, lower/upper bound, discount % |
| **QTC_Setting__mdt** | Currency, invoice terms, renewal lead days, renewal uplift, webhook secret and tolerance |

## Repository layout

```
force-app/main/default/
├── approvalProcesses/   Quote discount approval (2 tiers)
├── classes/             Apex services, Flow actions, webhook, tests
├── customMetadata/      Volume discount tiers + default settings
├── externalCredentials/ Stripe API key holder (key is never in source)
├── flows/               Quote Accepted → Order; Order Activated → Stripe
├── namedCredentials/    callout:Stripe
├── objects/             Custom fields, objects and validation rules
├── permissionsets/      QTC_Admin, QTC_Stripe_Webhook_Guest
├── tabs/                Payment Events, Product Options
├── triggers/            QuoteLineItemTrigger
└── workflows/           Field updates used by the approval process
scripts/apex/            Seed catalog, run the demo, schedule renewals
docs/                    Architecture, Stripe setup, test scenarios, Nue mapping
.github/workflows/       CI: syntax + XML checks, check-only deploy with tests
```

## Setup

**You need:** the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli), a free [Developer Edition org](https://developer.salesforce.com/signup) (or a Dev Hub for scratch orgs), and a free [Stripe account](https://dashboard.stripe.com/register) in test mode.

1. **Turn on Quotes** in your org: Setup → Quotes Settings → Enable. Orders and Contracts are on by default. (A scratch org created from `config/project-scratch-def.json` already has both.)
2. **Deploy:**
   ```bash
   sf org login web --alias qtc
   sf project deploy start --source-dir force-app --target-org qtc
   sf org assign permset --name QTC_Admin --target-org qtc
   ```
3. **Add your Stripe test key:** Setup → Named Credentials → External Credentials → *Stripe API* → Principals → *StripePrincipal* → add an authentication parameter named `SecretKey` with your `sk_test_...` key.
4. **Set a manager on your user** (Setup → Users → Manager), so discount approvals have someone to route to. A Developer org includes a second user license for this.
5. **Seed demo data and run the lifecycle:**
   ```bash
   sf apex run --file scripts/apex/seed-catalog.apex --target-org qtc
   sf apex run --file scripts/apex/run-demo-lifecycle.apex --target-org qtc
   ```
   Open the new order. Within a few seconds it shows **Payment Status = Invoiced** and a **Stripe Invoice Link**. Pay the invoice with Stripe's test card `4242 4242 4242 4242`.
6. **Connect the webhook** so payments flow back: see [docs/stripe-setup.md](docs/stripe-setup.md) for the Salesforce Site, guest permission set and Stripe endpoint.
7. **Schedule renewals:** `sf apex run --file scripts/apex/schedule-renewals.apex --target-org qtc`
8. **Add the new fields to your page layouts** (Quote, Quote Line, Order, Contract) so reps can see them.

## Testing

```bash
sf apex run test --target-org qtc --test-level RunLocalTests --code-coverage --result-format human --wait 20
```

The test classes cover pricing tiers, bundles, approval gating, quote-to-order conversion through the real Flow, Stripe invoicing (success, existing customer, API errors, idempotency), webhook signatures (valid, stale, wrong secret, duplicates), proration, amendments, renewals and the nightly batch. Stripe is never called during tests; `StripeHttpMock` stands in for it.

The business test plan, organized by scenario with expected results, is in [docs/test-scenarios.md](docs/test-scenarios.md).

## Design decisions

- **Standard Quotes and Orders, CPQ concepts.** The build uses standard objects, so it deploys to any org with no managed package. Each piece maps to its Salesforce CPQ equivalent (table below), so the design carries over to CPQ, Revenue Cloud or Nue.
- **Configuration first, code where it earns it.** Tiers and settings live in custom metadata. Approvals, validation rules and orchestration are declarative Flows and processes. Apex handles only what config can't do cleanly: bundle explosion, proration math, HTTP callouts and signature checks.
- **Callouts run after commit.** The Stripe Flow uses an asynchronous path, so activating an order never waits on Stripe or fails because of it. Errors land on the order as `Sync Error` with Stripe's message, ready for triage.
- **Safe to retry.** Every Stripe request carries an idempotency key derived from the Salesforce record id. Webhook events are de-duplicated by Stripe event id, because Stripe delivers some events more than once.
- **No secrets in source control.** The API key lives in an External Credential principal. The webhook signing secret is entered in the org, never committed.

## Mapping to Salesforce CPQ

| This build | Salesforce CPQ equivalent |
|---|---|
| `Volume_Discount_Tier__mdt` | Discount Schedule + Discount Tiers |
| `Product_Option__c` + bundle explosion | Product Bundle, Product Option (SBQQ__ProductOption__c) |
| `Max_Line_Discount__c` + approval process | Advanced Approvals rules / approval chains |
| `Quote_Type__c` = Amendment, `ProrationCalculator` | Amend Contract, Proration Day of Month / Prorate Multiplier |
| `RenewalService`, renewal uplift | Renewal Forecast / Renewal Quoted, Renewal Uplift Rate |
| `QuoteToOrderService` | Ordered checkbox → Order + Contracted → Contract |

For a concept-level mapping to Nue.io, see [docs/nue-mapping.md](docs/nue-mapping.md).

## Known limitations and next steps

- Single currency (set in `QTC_Setting__mdt`); no tax calculation.
- Invoices are one-off Stripe invoices per order. A next step is Stripe Billing subscriptions for automatic renewal charging.
- Amendments add quantity. Reductions and cancellations would need credit notes in Stripe.
- No customer self-service checkout yet (Experience Cloud or Stripe Checkout).

## Author

**Tanzina Sultana**, Salesforce Certified Administrator. [LinkedIn](https://linkedin.com/in/tanzinaesu)

Licensed under the [MIT License](LICENSE).
