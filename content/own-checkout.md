# Your own checkout screen

> **Default: use the package's `Checkout` and restyle it.** Agents: build your own screen only when the merchant asks for a flow that `Checkout` can't do, such as one-tap confirm for returning customers. Tell them first that they will maintain it.

You may replace the **screen**. You may not replace what is **behind** it: prices, delivery charges, offers, payments and stock come from Blanxer, through `@blanxer-dev/storefront`.

## Which one to pick

| | Package `Checkout` | Your own screen |
|---|---|---|
| Colours, fonts, labels, content above and below | Yes | Yes |
| Different steps or layout, one-tap confirm | No | Yes |
| Filled-in details for returning customers | Not in 0.4.0 | Yes |
| New payment methods and checkout settings | Arrive with a package update | You add them |
| `blanxer-storefront check` | Passes | Fails one line: "Checkout from the package". That one is expected |

## What it must keep

1. **Send orders and payments through the package.** `placeOrder`, `buildOrderPayload` and `usePayOrder`, in the browser. Don't call the payment addresses yourself.
2. **Show Blanxer's numbers.** The total comes from the cart quote (`useCartQuote`). Never work out a discount or delivery charge.
3. **Take payment methods from the store.** Use the list `quoteCheckout` returns; it follows the store's settings and the chosen city.
4. **Send the exact city name** from the delivery table. Any other text is refused.
5. **Keep the routes** `/payment/success`, `/payment/failed` and `/track/[id]`. Payment companies return customers there.
6. **Pay the same order again** when a payment doesn't finish. Never place a second one.
7. **Show Blanxer's error text.** It says what is wrong: out of stock, wrong phone number, code used up.
8. **Keep the "Checkout Powered by Blanxer" line** under the place-order button.

Also check which options the store has on, and add them if so. The example below leaves these out:

- store pickup (`PickupChoice`);
- sender details, PAN, company name, delivery date and required email (`store.checkout`);
- a field for discount codes (`OfferCodeField`) and gift choices (`OfferGiftPicker`);
- an optional advance. The example handles a **required** one.

## A working example

Tested with `@blanxer-dev/storefront` 0.4.0 on the starter: cash on delivery, QR payment, an unfinished payment paid again, a returning customer and a refused order. It has no styling, so you can add your own.

```tsx
// src/components/own-checkout.tsx
'use client';
import { useEffect, useMemo, useRef, useState, type FormEvent } from 'react';
import { useRouter } from 'next/navigation';
import { useBlanxer, useCart, useCartQuote, useMoney, useOffers, usePayOrder } from '@blanxer-dev/storefront/react';
import {
  buildOrderMeta, clearPendingOrder, errorMessage, firePurchase, loadPendingOrder, placeOrder,
  savePendingOrder, savePendingPurchase, takePendingPurchase,
} from '@blanxer-dev/storefront/client';
import {
  STORAGE_KEYS, buildOrderPayload, cartSignature, codOffer, deliveryPlaces, initialCheckoutValues,
  pendingFor, placedAmount, quoteCheckout, quotePayable, toAdvance,
  type CheckoutFormValues, type DeliveryTable, type PendingOrder,
} from '@blanxer-dev/storefront/core';

const SAVED = 'my_checkout_details';
const REMEMBER = [
  'customer_full_name', 'customer_phone_number', 'customer_email',
  'customer_address_city', 'customer_address', 'customer_address_landmark',
] as const;

export function OwnCheckout({ delivery }: { delivery: DeliveryTable }) {
  const { store, storeId } = useBlanxer();
  const cart = useCart();
  const offers = useOffers();
  const money = useMoney();
  const router = useRouter();
  const lines = cart.selectedItems;
  const places = useMemo(() => deliveryPlaces(delivery), [delivery]);

  const [values, setValues] = useState<CheckoutFormValues>(() => initialCheckoutValues(store));
  const [method, setMethod] = useState('');
  const [error, setError] = useState('');
  const [busy, setBusy] = useState(false);
  const [pending, setPending] = useState<PendingOrder | null>(null);
  const placing = useRef(false);
  const set = (key: keyof CheckoutFormValues, value: string) => setValues((v) => ({ ...v, [key]: value }));

  // The checkout orders the selected cart lines. Nothing selected = everything.
  useEffect(() => {
    if (cart.items.length && !cart.selectedIds.size) cart.selectAll();
  }, [cart.items.length, cart.selectedIds.size]);

  // 1. Returning customer: fill in what this browser saved last time.
  useEffect(() => {
    try {
      const saved = JSON.parse(localStorage.getItem(SAVED) || '{}');
      setValues((v) => {
        const next = { ...v };
        for (const k of REMEMBER) if (typeof saved[k] === 'string') next[k] = saved[k];
        // the store may have changed its delivery places since
        if (!places.some((p) => p.value === next.customer_address_city)) next.customer_address_city = '';
        return next;
      });
    } catch {
      /* storage blocked: an empty form */
    }
    // an order from this tab whose payment didn't finish is paid again, never placed twice
    loadPendingOrder(storeId).then((r) => setPending(r.pending));
  }, [places, storeId]);

  // 2. Prices and payment methods come from Blanxer.
  const base = quoteCheckout({ store, lines, delivery, place: values.customer_address_city, paymentMethod: method });
  const { quote } = useCartQuote({
    lines, place: values.customer_address_city, paymentMethod: method, phone: values.customer_phone_number,
  });
  const total = quote ? (quotePayable(quote) ?? quote.totals.total + base.customization) : base.payable;
  const cod = codOffer(toAdvance(quote?.advance));
  const methods = base.paymentMethods.filter((m) => m.name !== 'COD' || cod.mode !== 'hidden');
  const online = methods.filter((m) => m.name !== 'COD');
  const advance = method === 'COD' && cod.mode === 'advance' && cod.advance.required ? cod.advance : null;

  // 3. Payments: the package opens the QR screen or leaves for the gateway.
  const pay = usePayOrder({
    onStarted: (m, orderId, start) => {
      const p = pendingFor(pendingRef.current, cartSignature(lines));
      if (!p || p.order_id !== orderId) return;
      const transaction = 'transaction' in start ? String(start.transaction) : p.transaction;
      remember({ ...p, method: m, ...(transaction ? { transaction } : {}) });
    },
    onRefused: () => { clearPendingOrder(); setPending(null); setBusy(false); },
    onUnpaid: () => setBusy(false),
    onError: () => setBusy(false),
    onStockRefused: () => { loadPendingOrder(storeId).then((r) => setPending(r.pending)); setBusy(false); },
  });
  const pendingRef = useRef<PendingOrder | null>(null);
  const remember = (p: PendingOrder) => { pendingRef.current = p; savePendingOrder(p); setPending(p); };
  const waiting = cart.hydrated ? pendingFor(pending, cartSignature(lines)) : null;

  const submit = async (e: FormEvent) => {
    e.preventDefault();
    if (placing.current || waiting || !lines.length || !method) return;
    placing.current = true;
    setBusy(true);
    setError('');
    try {
      const via = advance ? online[0]!.name : '';
      const order = await placeOrder(storeId, buildOrderPayload({
        store, lines, values, paymentMethod: method, url: window.location.origin, meta: buildOrderMeta(),
        offers: offers.enabled ? { code: offers.code, removedOffers: offers.removedOffers, giftChoices: offers.giftChoices } : undefined,
        advance, advanceVia: via,
      }));
      if (!order._id) { // the 0000000000 test phone: nothing was created
        setError('Test order accepted. No order was created.');
        setBusy(false);
        return;
      }
      localStorage.setItem(SAVED, JSON.stringify(Object.fromEntries(REMEMBER.map((k) => [k, values[k]]))));
      sessionStorage.setItem(STORAGE_KEYS.checkoutOrderId, order._id);
      if (order.meta) savePendingPurchase(order.meta);

      const payWith = method === 'COD' ? (order.advance ? via : '') : method;
      if (!payWith) { // cash on delivery: done
        const purchase = takePendingPurchase();
        if (purchase) firePurchase(purchase);
        sessionStorage.removeItem(STORAGE_KEYS.checkoutOrderId);
        offers.clearChoices();
        cart.removeSelectedFromCart();
        router.replace(`/track/${order._id}?from=checkout`);
        return;
      }
      // online: the cart stays until /payment/success, so an unfinished payment can be tried again
      remember({
        order_id: order._id, order_number: String(order.order_number ?? ''), lines: lines.map((l) => l.id),
        signature: cartSignature(lines), method: payWith, amount: placedAmount(order), advance: null,
      });
      await pay.start(payWith, order._id, order.hold_seconds);
    } catch (err) {
      setError(errorMessage(err)); // Blanxer's own words: out of stock, wrong phone, code used up ...
      setBusy(false);
    } finally {
      placing.current = false;
    }
  };

  if (cart.hydrated && !cart.items.length) return <p>Your cart is empty.</p>;
  return (
    <form onSubmit={submit}>
      <input aria-label="Full name" required minLength={2} value={values.customer_full_name} onChange={(e) => set('customer_full_name', e.target.value)} />
      <input aria-label="Phone" required inputMode="numeric" pattern="[0-9]{10}" value={values.customer_phone_number} onChange={(e) => set('customer_phone_number', e.target.value)} />
      <select aria-label="City" required value={values.customer_address_city} onChange={(e) => set('customer_address_city', e.target.value)}>
        <option value="">Choose your city</option>
        {places.map((p) => <option key={p.value} value={p.value}>{p.label}</option>)}
      </select>
      <input aria-label="Address" required minLength={2} value={values.customer_address} onChange={(e) => set('customer_address', e.target.value)} />
      <input aria-label="Landmark" maxLength={320} value={values.customer_address_landmark} onChange={(e) => set('customer_address_landmark', e.target.value)} />
      <textarea aria-label="Note for the rider" maxLength={320} value={values.order_note} onChange={(e) => set('order_note', e.target.value)} />

      {methods.map((m) => (
        <label key={m.name}>
          <input type="radio" name="method" required checked={method === m.name} onChange={() => setMethod(m.name)} /> {m.display_name}
        </label>
      ))}

      <p>Total {money(total)}{advance ? ` · pay ${money(advance.amount)} now` : ''}</p>
      {error ? <p role="alert">{error}</p> : null}
      {waiting
        ? <button type="button" disabled={busy} onClick={() => pay.start(waiting.method, waiting.order_id)}>Pay {money(waiting.amount)}</button>
        : <button type="submit" disabled={busy}>Place order</button>}
      <p className="bx-powered-by">Checkout Powered by <a href="https://blanxer.com" target="_blank" rel="noopener noreferrer">Blanxer</a></p>
      {pay.modals}
    </form>
  );
}
```

```tsx
// src/app/checkout/page.tsx
import { getDeliveryCharges } from '@blanxer-dev/storefront/server';
import { noIndexMetadata } from '@blanxer-dev/storefront/seo';
import { OwnCheckout } from '@/components/own-checkout';

export const metadata = noIndexMetadata('Checkout');

export default async function CheckoutPage() {
  return <OwnCheckout delivery={await getDeliveryCharges()} />;
}
```

## Remember a returning customer

The example saves the details in `localStorage` after an order and fills them in on the next visit. To make it one tap, show the saved name and address with **Confirm** and **Change** instead of the empty form.

- **Say so, and let them clear it.** Phones are shared. Add "Not you?" that removes the saved details.
- **It stays in that browser.** Instagram and Facebook open links in their own browser, which doesn't share storage with Chrome or Safari. A customer who switches sees an empty form.
- **Check the city again.** The store can change its delivery places; the example clears a city that is gone.
- **Never show an address because someone typed a phone number.** Anyone could look up where a customer lives.

To remember customers across devices, keep the details on **your own server**, tied to the chat you already have with them. Send a private link with a long random code that expires soon. Don't put the name, phone or address in the link.

## Test it

1. Order with the phone number `0000000000`: the form is checked and nothing is created.
2. Try a city with cash on delivery and one without. The payment methods must change.
3. Add a discount code and compare the total with `/cart`.
4. Do [the live check](https://developers.blanxer.com/api-docs/testing.md#4-the-live-check) once for each payment method. On your own screen, also close a QR without paying and pay the same order again.
