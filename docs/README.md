This folder describes how the connector works: its modules (this file), the architecture of the Composable Commerce
mode ([Architecture.pdf](Architecture.pdf)), how Payment Intents map to Braintree ([Intents.md](Intents.md)) and a
[Postman collection](Braintree.postman_collection.json) with its documentation ([Braintree.md](Braintree.md)).
Installation and configuration: [README](../README.md). The configuration values of each module are declared in
[connect.yaml](../connect.yaml).

The connector consists of 5 main modules. `common-connect` is not a directly installable module, it contains the code
used by other modules.

# Composable Commerce mode

This mode uses the following three modules. [Architecture.pdf](Architecture.pdf) shows its architecture.

## braintree-extension

**Triggered by:** a commercetools [API Extension](https://docs.commercetools.com/api/projects/api-extensions) on every
update of a payment of the type `braintree-payment-type` or a customer of the type `braintree-customer-type`.

**What it does:**

- reads which `{operation}Request` custom field is set (e.g. `getClientTokenRequest`, `transactionSaleRequest`)
- calls the corresponding Braintree operation
- returns the update actions that store Braintree's answer in the `{operation}Response` field, clear the request
  field, record request and response as interface interactions and add or change the payment's transaction
- request examples: [Postman collection](Braintree.postman_collection.json), documented in [Braintree.md](Braintree.md)

## braintree-notifications

**Triggered by:** Braintree [webhooks](https://developer.paypal.com/braintree/docs/guides/webhooks/overview); the URL
is registered as described in [Braintree webhooks](../README.md#braintree-webhooks).

**What it does:**

- verifies and parses each webhook with the Braintree SDK
- `local_payment_completed`: completes the matching commercetools payment
- `transaction_settled`, `transaction_settlement_declined`, `transaction_disbursed`: moves the matching payment
  transaction to Success or Failure, needed since payment methods like ACH settle asynchronously; on the first
  successful charge the order is completed as for `local_payment_completed`
- `check` and every other kind: answers with status 200 without any further action

## braintree-commercetools-events

**Triggered by:** the commercetools [messages](https://docs.commercetools.com/api/projects/messages)
`PaymentInteractionAdded` and `ParcelAddedToDelivery`.

**What it does:**

- `PaymentInteractionAdded` for a `transactionSaleResponse`: stores the Braintree customer id on the commercetools
  customer if it isn't set yet
- `ParcelAddedToDelivery`, when `BRAINTREE_SEND_TRACKING` is `true`: sends the parcel's tracking data to Braintree for
  the order's charged payment

# Checkout mode

This mode uses all five modules: the three above and the following two.

- **Performance Optimized** (processor): whenever possible, the processor uses the commercetools Checkout API for faster
  cart and payment API interactions.
- **Fine-grained control** (extension): the API control and customization of every Braintree call is still available
  through the extension in the Composable Commerce mode.

## processor

**Triggered by:** the enabler from the buyer's browser, and the
[Payment Intents API](https://docs.commercetools.com/checkout/payment-intents-api) through the commercetools Checkout
host. Nothing else is meant to call it.

**What it does:**

- creates the commercetools payment and calls Braintree (client token, transaction sale, ACH vaulting)
- records every Braintree call and its result on the commercetools payment
- carries out capture, refund, cancel and reverse requested through the Payment Intents API, see [Intents.md](Intents.md)
- lists and deletes stored credit cards when `STORED_PAYMENT_METHODS_ENABLED` is `true`
- serves the button styles and per-method settings to the enabler
- details: [processor/README.md](../processor/README.md)

## enabler

**Triggered by:** commercetools Checkout, which loads it in the buyer's browser. The enabler as a whole
(`BraintreePaymentEnabler`) must be used as a part of commercetools Checkout. To host the payment components yourself,
e.g. when switching from the discontinued [Braintree npm client](https://www.npmjs.com/package/braintree-commercetools-client),
use the components from [enabler/src/components](../enabler/src/components), not the whole enabler. Using the components
this way has limited support — please open an issue if you are interested in extending it.

**What it does:**

- renders the payment components with the Braintree browser SDK, which also loads PayPal's SDK for the PayPal buttons
- provides builders for standard payment methods, stored credit cards and PayPal Express
- lets commercetools Checkout mount, validate and submit each component
- sends each component's result to the processor
- details: [enabler/README.md](../enabler/README.md)
