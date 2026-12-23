# Courier notes and order updates

What the courier receives from an order, and how to tell customers when its status changes.

## What each courier receives

The store books the courier from the Blanxer dashboard, and Blanxer fills in the parcel from the order. The checkout's two free-text fields, `customer_address_landmark` and `order_note` (320 characters each), don't go to every courier:

| Courier | Landmark | Order note |
|---|---|---|
| Pathao | Yes, at the end of the address (220 characters in total) | Yes, after the order number (250 in total) |
| Upaya | Yes, in its landmark field | **No** |
| Nepal Can Move | Yes, at the end of the address | Yes, up to 200 characters. Staff can type another note when booking |
| Pick & Drop | Yes | Yes |
| Dash | Yes, but only letters, numbers, spaces and `-` `_` `@` | **No** |
| Hello Service | Yes, up to 191 characters | **No**. Staff can type a note when booking |
| Expo Express, Aramex, Shipday | Yes | **No** |
| Fabbud | **No**. Staff pick the address when booking | **No** |

The order note is always visible to the store in the dashboard.

### A Google Maps link

Orders have no map location field. To send a link, put it in **landmark**, after the words:

```
Near the boat station https://maps.app.goo.gl/xxxxxxxx
```

- Landmark reaches both Pathao and Upaya. The order note reaches Pathao only.
- Use the short link from the Maps app. With Pathao, a long address can push the end of the link past the limit.
- **Dash breaks links**, because it removes `:` `/` and `.`.
- How the link looks in the rider's app, and whether it can be tapped, is up to the courier. Send one test parcel first, and always write the address in words too.

## Messages Blanxer already sends

Before you build anything, check whether these are enough:

- **Tracking page:** `/track/<order_id>` on your site always shows the current status.
- **Email:** a confirmation when the order is placed (an online order: once paid), and a delivered email if the store turns it on. Both need the customer's email.
- **SMS:** order received, processing, dispatched, out for delivery today, delivered and cancelled. The store picks which ones and buys SMS credit. Nepali numbers only.

## Follow an order from your server

Blanxer doesn't send webhooks for orders today. To message customers yourself, for example on Instagram, read each open order every few minutes.

**1. Save the order id.** `placeOrder` returns `_id`. The package's `Checkout` gives it to you in `onOrderPlaced`:

```tsx
<Checkout
  delivery={delivery}
  onOrderPlaced={(order) => navigator.sendBeacon('/api/my-orders', JSON.stringify({ order_id: order._id, chat: chatId }))}
/>
```

Anyone can call your `/api/my-orders`, so make `chat` a random code you gave this customer, not their Instagram id, and read the order from Blanxer before you trust it.

**2. Read the open orders.**

```ts
const DONE = ['Delivered', 'Cancelled', 'Returned'];

for (const saved of await openOrders()) {
  const res = await fetch(`https://api.blanxer.com/order/public/${STORE_ID}/id/${saved.order_id}`);
  if (res.ok) {
    const order = await res.json();
    if (order.status !== saved.status) {
      await messageCustomer(saved.chat, order); // your own code
      await save(saved.order_id, { status: order.status, done: DONE.includes(order.status) });
    }
  }
  await new Promise((r) => setTimeout(r, 500)); // one at a time
}
```

- **Every 5 minutes is enough**, one order at a time, and only orders that aren't finished. If you get HTTP 429, wait and slow down.
- **No key is needed.** Don't use the store's API key for this: it can do everything the owner can.
- **Keep the order id private.** This answer includes the customer's name, email and address. Send only what the message needs.
- **HTTP 403 `error code: 1010`** means the request was blocked before it reached Blanxer. Python's `urllib` is blocked by default; set a normal `User-Agent`. Node's `fetch` works as it is.
- **Instagram limits when a business may write first**, usually to 24 hours after the customer's last message. Check Meta's current rules, and keep SMS for later updates.

### Order status

| `status` | Meaning |
|---|---|
| `Inactive` | Waiting for an online payment. Not a confirmed order yet |
| `Draft` | Entered by staff, not confirmed |
| `Pending` | Placed. Online orders: paid |
| `Processing` | The store is preparing it |
| `Waiting Pickup` | Booked with the courier |
| `Dispatched` | Picked up by the courier |
| `Delivery_Warehouse`, `Delivery_Transit`, `Delivery_Sorting` | On the way |
| `Delivery_Today` | Out for delivery |
| `Delivery_Hold`, `Delivery_Reschuduled` (spelled this way), `Delivery_Failed` | Delayed, or an attempt failed |
| `Delivery_Return_Initiate` | Coming back to the store |
| `Delivery_Cancelled`, `Delivery_Lost_Damaged`, `Delivery_Disposed` | The courier stopped the delivery. The store decides what happens next |
| `Delivered`, `Cancelled`, `Returned` | Finished |

Couriers report different steps, and new ones can appear. Treat a status you don't know as "on the way". A delivered order can still become `Returned`.

`payment_status` is `Unpaid`, `Processing`, `Partial` (the advance is paid, the rest is due on delivery), `Paid`, `Failed` or `Refunded`.

`courier` has the courier's `name`, `tracking_id`, `tracking_url` (often `null`) and `steps`: `{ status, label, at }`, newest first. The labels are ready to show to customers. `delivery` says when it should arrive. Every field: [Checkout → the tracking page](https://developers.blanxer.com/api-docs/checkout.md#trackid).
