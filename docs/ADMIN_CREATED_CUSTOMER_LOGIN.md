# Allowing Admin-Created Customers to Sign In

This guide describes how to let a customer account created by an administrator during order entry sign in without first completing the customer self-registration email-verification flow.

## Desired behavior

- **Self-registration:** Keep the existing email/OTP verification requirement.
- **Admin creates a new customer while placing an order:** Make the account eligible to start the normal sign-in flow immediately.
- **Sign-in:** Keep the normal authentication challenge (for example, the email OTP used at every sign-in). This change skips only the separate pre-sign-in verification step.
- **Existing customer selected for an order:** Do not change that customer's verification or activation state.
- **Existing pending accounts:** Keep their established verification flow; do not make a global exception in the login handler.

## Implementation approach

### 1. Find the account-creation branch

Locate the admin order handler and identify the branch that creates a new customer. Keep it separate from the branch that looks up a customer by ID. Apply the change only after validating the submitted identity fields and confirming there is no conflicting account.

### 2. Initialize the new account as eligible to sign in

If the login guard requires both a verification timestamp and no pending activation, initialize both values in the admin-created customer record:

```ts
await User.create({
  // validated and normalized identity fields
  role: "CUSTOMER",
  isActive: true,
  emailVerifiedAt: new Date(),
  posActivationRequired: false,
});
```

Use the equivalent fields and values for the target application's model. If the application has no verification timestamp or activation flag, identify the exact state checked by its sign-in request endpoint and initialize the account consistently with that check.

If setting `emailVerifiedAt` would incorrectly claim the email address was actually verified in the target application, prefer an explicit, narrowly scoped provisioning exemption (for example, `adminProvisioned: true`) and account for it in the sign-in eligibility rule. Do not weaken the verification guard for every customer.

### 3. Preserve self-registration and existing-account behavior

- Do not change the self-registration handler's verification initialization.
- Do not change the login guard into an unconditional bypass.
- Do not update existing customers just because an admin places an order for them.
- Keep account-active checks, role checks, rate limits, OTP challenge binding, and other sign-in safeguards intact.
- Keep any legacy verification endpoint if it is still needed for accounts created before this change.

The change belongs at account provisioning, not in a general-purpose login route. This ensures only accounts created through the approved admin flow receive the exemption.

### 4. Keep returned account state consistent

If the admin order response includes customer verification or activation fields, return the persisted values. The UI should not be told that activation is pending when the new account is already eligible to sign in.

## Regression tests

Add or update focused tests to cover these cases:

1. Admin places an order with a new customer; the order succeeds and the created customer has the expected sign-in-eligible state.
2. The new customer's normal sign-in challenge can be requested without first completing a separate email-verification challenge.
3. Completing the normal sign-in challenge still authenticates the correct customer.
4. Self-registration still follows the original verification flow.
5. Placing an order for an existing customer does not change that customer's verification state.
6. Existing pending accounts still follow the established verification process.
7. Admin/staff authorization and duplicate identity checks remain unchanged.

Use valid identity fixtures for the target application's validation rules; otherwise a request may fail before reaching the behavior under test.

## Security and policy note

Marking an email as verified is a trust decision: an administrator entering an email address does not itself prove that the customer controls that mailbox. Apply this behavior only if the business policy treats the admin-created account as trusted for email-based sign-in. If the email must be proven, use an explicit exemption with an appropriate first-login or account-claim process instead of recording a false verification event.

## This repository's implementation

In this backend, the admin-order creation branch sets `emailVerifiedAt` and clears `posActivationRequired`; the customer login request still issues the normal `customer_login` OTP. Self-registration and the legacy POS verification endpoints remain separate.

- [Admin order customer creation](../src/controllers/order.controller.ts)
- [Customer email login verification guard](../src/controllers/auth.controller.ts)
- [Admin-created customer login regression test](../tests/profileAndPosVerification.test.ts)
- [POS customer identity regression test](../tests/mandatoryCustomerIdentity.test.ts)
