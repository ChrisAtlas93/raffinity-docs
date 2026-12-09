---
title: Create promo codes
description: Create promo codes for a percentage off, an amount off, free tickets or cashback, keep a discount to card payments, track an affiliate, apply an offer automatically, and see how a code is performing.
---

# Create promo codes

A promo code gives customers a reward. It can take a percentage off, take an amount off, give free tickets, or pay cashback as Site Credit. A code can also simply track who brought the customer, for an affiliate. You can make a code apply automatically so customers do not have to type anything. This guide covers creating a code and checking how it is doing.

## Before you start

- You need to be an admin. A moderator needs the switch for creating and editing promo codes, which is off by default.
- Decide what the code gives, who can use it and how often, and when it runs.

## See your codes

Open **Marketing**, then **Promo Codes**. At the top, four cards show how many codes are **Working now**, how many are **Expiring soon**, how many times codes were **Used this month**, and the **Discount given this month**. Use the tabs to filter: **All**, **Active**, **Scheduled**, **Expiring soon**, **Expired**, **Used up** and **Inactive**.

![The Promo Codes list](/screenshots/promo-codes-list.png)

## Create a code

1. Click **New promo code**.
2. Under **Code**:
   - **Code.** Four to twenty letters and numbers, shown in capitals. Click **Generate** for a random one. It cannot be changed once created.
   - **Active.** Off keeps a code ready without launching it.
   - **Description (only you see this)** and **Campaign**, an optional label to group codes such as "Black Friday".
   - **Affiliate.** Optional. Orders where the customer types this code count for that affiliate. See [Affiliates](/marketing-and-tracking/affiliates).
   - **Terms shown to the customer.** Shown when the code is applied, for example "One use per customer."
3. Under **What it gives**, choose the **Discount type**:
   - **Percentage off.** Set **Percentage off (%)** and an optional **Maximum discount (£)** per order.
   - **Fixed amount off (£).** Set **Amount off (£)**.
   - **Free tickets.** Set **For every ... tickets bought** and **... get this many free**, the **Most free tickets on one order**, **How often**, and optionally where the **Free tickets go into**. See [Free tickets](#free-tickets).
   - **Cashback (paid as Site Credit).** Set **Cashback (%)** and an optional **Max cashback per order (£)**. See [Cashback codes](#cashback-codes). Only offered while Site Credit is switched on.
   - **Tracking only (no reward).** Gives nothing. Use it to see who brought a customer, for example an affiliate. See [Tracking-only codes](#tracking-only-codes).

   For **Percentage off** and **Fixed amount off (£)** you can also switch on **Card payments only (not on Site Credit spent)**. See [Card payments only](#card-payments-only).
4. Under **Who can use it, and how often**:
   - **Uses per customer.** Blank for no limit. 1 means once per customer.
   - **Total uses.** Blank for no limit. Orders waiting to be paid hold a use for a while.
   - **Minimum spend (£)** and **Minimum tickets**. Minimum spend counts only the competitions the code applies to.
   - **Maximum spend it applies to (£).** Optional. A money-off or cashback code only works on the first this-much of eligible spend in an order, and anything above is full price. This stops a big code being used to buy up a competition.
   - **New customers only.** Only customers who have never paid for an order.
   - **Allow on competitions already on sale.** Off means the code does not apply to a competition that is already on a sale price.
   - **Apply automatically.** See [Apply an offer automatically](#apply-an-offer-automatically).
5. Under **Schedule**, set **Valid from** and **Valid until**. Leave a date blank for "straight away" or "never expires".
6. Under **Where it works**, choose the **Scope**: **All competitions (optionally leaving some out)** or **Specific competitions only**, then pick the competitions.
7. Click **Create**.

![The Create Promo Code form](/screenshots/promo-code-create.png)

## Apply an offer automatically

Switch on **Apply automatically** and the code applies to any qualifying basket with no code to type. The customer must be signed in. If they also type a code, the bigger saving wins, never both. Use it for offers such as "10% off your first order", together with **New customers only**. A tracking-only code is never applied automatically.

## Free tickets

A free tickets code gives extra tickets when a customer buys a set number. "2" with "1 free" means buy 2, get 1 free.

- **How often.** **Every time** gives free tickets for each set bought, so a buy 2 get 1 code gives 2 free on 4 tickets. **Once per order** gives one set of free tickets at most, however many are bought.
- **Most free tickets on one order.** Optional. A cap on free tickets per order.
- **Free tickets go into.** Leave it as the same competition the tickets were bought in, or choose another competition to give the free tickets there instead. For example, buy in the iPhone and get free tickets in the Audi TT.

When the free tickets go into the same competition, each competition is counted on its own. When they go into another competition, paid tickets add up across every competition the code works on. If the code works on the iPhone and the PS5, 1 iPhone ticket and 2 PS5 tickets count as 3.

Free tickets are real tickets. They count towards the customer's ticket limits and the tickets left. When they go into another competition, that competition appears in the basket with its free tickets, and the customer answers its entry question there. If that competition closes or has no room, the code stops working with a clear message.

Free tickets show as their own FREE line in the basket, at checkout and on the order confirmation.

## Cashback codes

A cashback code takes nothing off the price. Instead the customer gets a percentage back as Site Credit as soon as the order is paid, for example 50 for 50% back. **Max cashback per order (£)** caps it.

**Not on Site Credit spent** is on by default: cashback is earned only on the part of the order paid by card. Switch it off and Site Credit spent earns cashback too, which means credit can be recycled into more credit.

The customer sees the cashback the code will pay in the basket and at checkout. If the order is refunded, the cashback is taken back in proportion to the refund. A cashback code works on top of any site-wide cashback set in your Business Rules.

## Card payments only

Switch on **Card payments only (not on Site Credit spent)** on a percentage or fixed amount code to keep the discount to money paid by card. Site Credit pays its share at full price first, and the code then takes money off only what is left for the card:

- Paid all by card: the code works as normal.
- Paid partly with Site Credit: the discount is worked out on the card part only. For example, on a £10 basket with a 50% code and £4 of Site Credit, credit pays £4, 50% comes off the £6 left, and the card pays £3.
- Paid entirely with Site Credit: no discount.

Checkout shows the smaller saving as soon as the customer chooses to use Site Credit, and the code explains the rule when it is applied.

## Tracking-only codes

A tracking-only code gives the customer nothing. It only records who brought them, so an affiliate can be credited for orders where their code is typed. It is never applied automatically. See [Affiliates](/marketing-and-tracking/affiliates).

## Check how a code is doing

Click a code, then **View**. The page shows:

- **Usage** cards: total uses, card money spent after the discount, Site Credit used, discount given and free tickets awarded. Switch between **All time**, **Last 7 days**, **Last 30 days** and a custom range.
- **Details**: the code, status, what it gives, limits, scope and terms.
- **Usage history**: who used it, on which order and competition, the discount, free tickets and date. **Export CSV** downloads it.

At the top you can **Edit**, **Deactivate** (or **Activate**) and **Test on a basket**, which lets you try the code on a basket.

![A promo code's usage page](/screenshots/promo-code-view.png)

In the list, each code has a menu with actions such as deactivating it or duplicating it with a new code. A code that has never been used can be deleted.

## How codes combine with other offers

- A promo code cannot be used on tickets at an Early Bird price.
- It cannot be combined with a Multibuy price unless **Allow promo codes on top** is on for that competition.
- On a competition with a sale price, it only works if **Allow on competitions already on sale** is on for the code.
- A promo code cannot be used in the same order as a deal link. See [Create deal links](/offers-and-promotions/deal-links).
- If a customer types a code and an automatic code also qualifies, the bigger saving wins, never both.

See [Set up sale, Early Bird and Multibuy prices](/offers-and-promotions/sale-early-bird-multibuy).

## What your customers will see

They type the code at the basket or checkout, see the terms and the saving, and pay less. A link that ends with `?promo=YOURCODE` remembers the code and applies it for them. You can add a promo code to a tracked link. See [Marketing and tracking](/marketing-and-tracking/).

If a code cannot be used, they see a plain message. For example, that it cannot be used at the Early Bird price.

## Tips

- Give each campaign its own code so you can see what worked.
- Use **Uses per customer** to stop one person using a code again and again.
- Check the discount given on the list's cards each month.

## Common questions

**Can I change a code's name?**
No. The code cannot be changed once created. Make a new one.

**Why does my code say it is not valid?**
Check its dates, whether it is **Active**, its scope, and any minimum spend or ticket count.

**Does a code apply to Site Credit?**
Yes, unless you switch on **Card payments only (not on Site Credit spent)** for a money-off code, or leave **Not on Site Credit spent** on for a cashback code. Then only the part paid by card counts.

**Does a refund give the code back?**
Cancelling and refunding an order gives the promo use back. Refunding an order but keeping its entries does not. See [Orders and refunds](/orders-and-refunds/).

## Related guides

- [Set up sale, Early Bird and Multibuy prices](/offers-and-promotions/sale-early-bird-multibuy)
- [Create deal links](/offers-and-promotions/deal-links)
- [Show a popup](/offers-and-promotions/popups)
- [Affiliates](/marketing-and-tracking/affiliates)
- [Orders and refunds](/orders-and-refunds/)
- [Marketing and tracking](/marketing-and-tracking/)
