# RavPay

**Three ways to check out. One payment record.**

I worked on a shared payment service that handles collection, reconciliation and refunds. A product can send buyers to a hosted page, embed checkout in the product, or build its own interface using the API.

## One set of payment rules

I brought all three checkout modes onto the same pricing and payment logic. A buyer can preview the available options without creating a payment attempt. When the buyer pays, the service verifies the payment before recording success.

## When a notification gets lost

RavPay saves the successful payment and the notification it needs to send in one transaction. If delivery fails, the notification can be sent again. The receiving application checks the amount and currency and credits the order only once.

## When two refunds arrive together

I added regression tests for two cases. Concurrent retries of the same refund must reserve the money only once. Rounding a partial refund must preserve the remaining balance.

[← Ezra Tam](https://github.com/tamseno)
