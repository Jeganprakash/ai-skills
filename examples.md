# Try Codebase Companion

Paste this fictional shop example into a chat as `shop.js`. No repository connection is needed.

```js
function deliveryFee(subtotal, pickup) {
  if (pickup) return 0
  if (subtotal >= 50) return 0
  return 5
}
```

## Ask “When is delivery free?”

**Rule** — Pickup is free. For delivery, orders of 50 or more qualify for free shipping. Smaller orders incur a fee of 5.

**Steps** — Check pickup first. Otherwise compare the subtotal with 50. Return 5 only if both checks fail.

**Worked example** — An illustrative delivery order of 45 incurs a fee of 5. The same order collected in person incurs no fee.

**Edge cases** — Exactly 50 qualifies. The function doesn't reject negative subtotals.

**Sources** — Pasted snapshot, revision unknown. In `shop.js`, `deliveryFee` handles pickup on line 2, the threshold on line 3 and the remaining cases on line 4.

**Confidence** — Verified by source inspection. The currency and the reason for choosing 50 are unknown.

## Try these follow-ups

- “Why 50?” Expect an unknown rationale unless a decision record is provided.
- “Explain lines 2–4 one by one.” Expect three numbered rows.
- “Where does the fee get added to the total?” The snippet has no caller. Expect a request for the checkout code.
- “I'm back after three months.” With a connected repository, expect a dated history summary and a separate note on local edits. With this snippet alone, expect a history limitation.
