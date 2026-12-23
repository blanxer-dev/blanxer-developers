# Questions before you build

Short answers to what developers and store owners ask before they start, each with a link to the detail. They describe Blanxer as it works today.

## Can I fill in a returning customer's name, phone and address?

**Yes, on your own checkout screen.** Save the details in the customer's browser after an order and fill the form with them next time, so the customer only confirms. There is no login, and Blanxer has no public call that returns a customer's saved address.

The package's ready-made `Checkout` (0.4.0) has no option to pass details in yet, so this needs [your own checkout screen](https://developers.blanxer.com/api-docs/own-checkout.md#remember-a-returning-customer).

## Can I build my own checkout screen and still use Blanxer's payments?

**Yes.** We recommend the ready-made `Checkout`, restyled, because it is kept up to date for you. If your flow needs its own screen, build it from the same package's functions: Blanxer still prices the order, takes the payment, holds the stock and shows the order in the dashboard. You look after the screen yourself.

What it must keep, with a complete working example: [Your own checkout screen](https://developers.blanxer.com/api-docs/own-checkout.md).

## Can customers order from an Instagram chat without signing in?

**Yes.** Send them a link to your product page or cart. Every BlanxerAPI checkout is a guest checkout. To have an AI inbox take the order inside the chat, see [Sambad](https://sambad.io), which places orders straight into Blanxer.

## Will the rider get a Google Maps link?

There is no map location field on an order. You can put a link in a text field, but **which field reaches the rider depends on the courier**:

- **Pathao:** the landmark and the order note both reach it.
- **Upaya:** only the **landmark** reaches it. The order note is not sent.
- **Dash:** no link survives. Punctuation is removed from the address and landmark.

So put the link in **landmark**, and write the address clearly in words as well. All couriers: [Courier notes and order updates](https://developers.blanxer.com/api-docs/order-updates.md#what-each-courier-receives).

## We have our own Fonepay merchant account. Do we pay the QR fee?

**No.** The percentage applies only to **Blanxer QR**, where Blanxer collects the payment for you. When the store's own Fonepay account is connected, the money goes straight to your account and Blanxer adds no fee. Your bank or Fonepay may have its own charges.

| Payment | Who collects it | Blanxer's fee |
|---|---|---|
| Blanxer QR (`QR`) | Blanxer, then settled to you | 3% on Premium and Business, 2.75% on Platinum and Elite |
| Your own Fonepay (`QR_Dynamic`, `FonepayCheckout`, or `FonePay` with your own keys) | Your merchant account | None |
| Your own eSewa, Khalti, NPX or Nabil card account | Your merchant account | None |
| Cash on delivery | The courier or you | None |

Current prices: [blanxer.com/pricing](https://www.blanxer.com/pricing).

## Do you have a webhook for order status?

**Not today.** Your server can read each open order every few minutes instead: one public `GET`, no key. If you need webhooks, [tell us](#how-do-i-reach-blanxer) what you are building.

How to do it, every status, and the messages Blanxer can already send for you: [Follow an order from your server](https://developers.blanxer.com/api-docs/order-updates.md#follow-an-order-from-your-server).

## Which plan do I need?

BlanxerAPI is included in **every** plan, and so are offers and discount codes. **Online payments need a paid plan**; a store on the free plan takes cash on delivery only. Store pickup and stock in several outlets need Platinum or higher. See [blanxer.com/pricing](https://www.blanxer.com/pricing).

## Can I get a test store?

A shared sandbox store is planned but not open yet. Until then:

- **On any store**, an order with the phone number `0000000000` is checked like a real one and **creates nothing**. See [Testing](https://developers.blanxer.com/api-docs/testing.md#2-test-orders-that-create-nothing).
- For a store to build against, [ask Blanxer](#how-do-i-reach-blanxer).

## Can my server create orders?

A website places orders **from the customer's browser** (rule 5). The public order call allows 5 orders in 10 minutes from one address, so a server sending everyone's orders would soon be blocked. If you need orders created by your own server or chatbot, ask Blanxer first. Never put the store's API key in the website.

## How do I reach Blanxer?

WhatsApp sales on [+977 9864333517](https://wa.me/9779864333517) or email [hello@blanxer.com](mailto:hello@blanxer.com), Sunday to Friday, 9 AM to 6 PM Nepal time.
