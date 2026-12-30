# RavDesk

**From a WhatsApp conversation to a confirmed order**

RavDesk is a CRM for international sales teams. A salesperson can discuss a product on WhatsApp, send a quote and follow a buyer’s payment from the same conversation.

## Keeping quotes and payments in sync

A buyer might pay for a sample before placing a deposit. Those are two separate decisions, even when they belong to the same quote.

I worked on the checks that match a payment link to the buyer’s selection, amount and currency. When the buyer returns from checkout, the page waits for confirmation of the right payment before it shows success.

## Four currencies, one subscription

I also worked on RavDesk’s own subscription billing in CNY, USD, EUR and HKD. Checkout checks the price the team saw against the current price for its plan and billing cycle. Billing emails and PDF receipts carry the currency through to the final record.

[← Ezra Tam](https://github.com/tamseno)
