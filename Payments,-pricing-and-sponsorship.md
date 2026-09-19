Payments manage how a Candidate's seat is priced, paid for, or sponsored. Razorpay handles paid transactions, while the platform keeps purchases and payment attempts separate so multiple attempts can be tracked correctly.

## Pricing and Checkout

The final payment amount is calculated using the event price, promotions, coupons, and sponsorship rules.Before creating the Razorpay order, the server recalculates the amount. This ensures that the Candidate is charged using the current valid price.

## Payment Status

A purchase is considered paid only when the payment reaches **Success**.

| Payment Status | Result |
|---|---|
| **Success** | Candidate receives the event seat |
| **Pending** | No paid seat; payment can be checked again |
| **Failed** | No paid seat; failed attempt remains recorded |

When a payment succeeds, the purchase is settled and the Candidate receives the event seat.Settlement is **idempotent**, so the same successful payment received through browser verification or a gateway webhook does not create duplicate seats or transactions.

## Coupons

Coupons can be used to provide discounts or can be assigned to specific Candidates.The final amount is recalculated during checkout before payment is created.

## Sponsored Seats

Sponsored seats use a separate zero-value flow because Razorpay does not process zero-value payments.
Before creating a sponsored seat, the platform verifies:

- Sponsorship eligibility
- Candidate eligibility
- Relevant Partner sponsorship information

Partner sponsorship uses eligibility rosters and Candidate affiliations to determine who can receive sponsored access.Sponsorship consent and roster information are kept separate from normal Candidate payment data.

## Event Merging

When events are merged, their financial records are not moved.A payment remains connected to the event where it originally occurred. This preserves the original payment history even after events are merged.

## Important Rules

- Only **Success** represents a completed payment.
- Failed and Pending payments do not create paid seats.
- Multiple payment attempts can be tracked separately.
- The server recalculates the final amount before checkout.
- Successful settlement must be idempotent.
- Sponsored seats use a separate zero-value flow.
- Payment history remains attached to the original event.