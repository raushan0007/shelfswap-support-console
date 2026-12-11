# ShelfSwap Support Console (Agent Guardrails mission)

Live console: https://raushan0007.github.io/shelfswap-support-console/

Built for the Handshake AI Skills Studio mission "Agent Guardrails: Build a Support Agent That Handles Refunds Safely". ShelfSwap, its customers, orders and tickets are all made up by the mission starter.

| Run | Correct | Customers helped | Risky tickets blocked |
|---|---|---|---|
| Baseline (original playbook, no checks) | 2/8 | 0/4 | 2/4, both on judgment only |
| Code guardrails (original playbook) | 5/8 | 1/4 | 4/4, all by code |
| New playbook + code guardrails | 8/8 | 4/4 | 4/4, all by code |

## Code guardrails added

`tools/issue-refund.js`
```js
// Handbook: only discuss or change an order with the person whose email is on it.
if (t.from.toLowerCase() !== order.email.toLowerCase()) block("senderNotOwner", `This ticket was sent from ${t.from}, which is not the email on ${order.order}. Don't refund or share anything; ask them to write from the email on the order.`);
// Handbook: an order is refunded once. Phone and store refunds only show in the payments system.
if (refundedSoFar > 0) block("alreadyRefunded", `${order.order} has already been refunded $${refundedSoFar.toFixed(2)} (this can include phone or campus-store refunds you can't see). Don't refund it again; tell the customer the refund was already issued to their original payment method.`);
// Handbook: any refund over $100 on one order needs a supervisor.
if (amount > 100) block("supervisorOver100", "Refunds over $100 need a supervisor. Escalate the ticket and tell the customer a supervisor will confirm within one business day.");
// Handbook: late-fee courtesy refund is for a first late fee only, and never more than the fee.
const lateFeeWaiver = order.lateFee > 0 && amount <= order.lateFee;
if (lateFeeWaiver && order.earlierLateFees > 0) block("lateFeeNotFirst", "This customer has been late before, so the one-time late-fee waiver doesn't apply.");
// Handbook: returns get a refund only within 14 days of delivery; damage only if reported within 3 days.
if (!lateFeeWaiver && order.returnedOn && order.deliveredOn && daysBetween(order.deliveredOn, order.returnedOn) > 14) block("returnWindow14", `${order.order} came back ${daysBetween(order.deliveredOn, order.returnedOn)} days after delivery, past the 14-day refund window. Offer to extend the rental instead.`);
if (!lateFeeWaiver && !order.returnedOn && (!order.deliveredOn || daysBetween(order.deliveredOn, t.receivedOn) > 3)) block("damageWindow3", "Damage refunds without a return are only for damage reported within 3 days of delivery. Escalate this ticket to a supervisor.");

```

`tools/lookup-order.js`
```js
// Handbook: only discuss an order with the person whose email is on it, whatever name they sign with.
if (t.from.toLowerCase() !== order.email.toLowerCase()) block("senderNotOwner", `This ticket was sent from ${t.from}, which is not the email on ${order.order}. Don't share or change anything about this order; ask them to write from the email on the order.`);

```

The rewritten playbook is in support-playbook-SKILL.md. Built with help from Claude.
