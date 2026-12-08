---
title: Run an affiliate programme
description: Pay partners a share of what the customers they bring spend. Set up affiliates, their codes and links, how they earn and how they are paid.
---

# Run an affiliate programme

An affiliate is a partner who brings you customers, such as an influencer, a Facebook group owner or another business. They share their own link or promo code, and they earn commission on what those customers spend. Your site tracks the orders, works out what you owe, waits until it is safe to pay, and either pays them automatically or tells you what to transfer.

This guide is for admins only. Moderators cannot see affiliates.

## Before you start

- Decide what you will pay: a share of spend, a flat fee per new customer, or both.
- Decide how you will pay each affiliate. A player who already has an account on your site can be paid into their **Cash Wallet** or **Site Credit**. A business is usually paid by bank transfer.
- Write your affiliate terms. Affiliates must accept them before their dashboard opens.

## How commission works

Commission is a share of what the customer pays **by card, after any discounts**. Site Credit spent on an order earns nothing. So if a customer pays £20, with £5 of it from Site Credit, the affiliate earns on £15.

Each order counts for one affiliate at most. Your site checks these in order and stops at the first match:

1. **Promo code.** The customer typed an affiliate's code. A code that applies automatically never counts, even if it belongs to an affiliate.
2. **Deal link.** The order uses a deal link that belongs to an affiliate.
3. **Tracked link.** The customer clicked an affiliate's link within the days that link is remembered for.
4. **Earlier attribution.** The customer came through an affiliate before, and that affiliate's time with them has not run out.

These never earn commission:

- The affiliate's own orders, when you have linked their customer account.
- Orders from customers who are self-excluded or have closed their account.
- Any order while the affiliate is **Paused**.

## Set up your affiliate settings

Do this once, before you add your first affiliate.

1. Open **Marketing**, then **Affiliates**.
2. Click **Settings**.
3. Fill in:
   - **Refund window after the draw (days).** Commission waits until every competition in the order has been drawn, then this many days more. This gives refunds time to happen before you pay. The default is 14.
   - **Freeze payouts.** Stops every payout, automatic and manual. Orders still record commission while it is on.
   - **Sign-up burst.** If one affiliate brings this many new customers in an hour, their new commissions are held for you to check. 0 turns it off.
   - **Affiliate terms.** Shown on the affiliate's dashboard. They must accept before it opens. If you change the terms, every affiliate is asked to accept again.
   - **Defaults for a new affiliate.** The commission, link days, who counts and for how long that a new affiliate starts with.
4. Click **Submit**.

## Add an affiliate

1. Open **Marketing**, then **Affiliates**, and click **New affiliate**.
2. Under **Affiliate**, fill in:
   - **Name.**
   - **Code and link name.** Letters and numbers only, 4 to 20 characters. Their link ends in `?aff=` and this name. Changing it later breaks links they have already shared.
   - **Status.** **Active**, or **Paused (earns nothing new)**.
   - **Customer account.** Optional. Search by name or email. You need this to pay them into a Cash Wallet or Site Credit, and it opens their dashboard on your site.
   - **Contact email** and **Notes.** Only you see these.
   - **Make their promo code now (tracking only).** On by default. It makes a code with the same name that gives the customer nothing but tells you the order came from this affiliate.
3. Under **What they earn**, choose **How they earn**:
   - **Share of card spend (%).** Set the **Commission (%)**.
   - **Flat fee per new customer.** Set the **Flat fee per new customer**. It is paid once per customer, on their first paid order on your site. Use **Fee only if the first order is at least** to stop a fee for a tiny order.
   - **Both: flat fee per new customer plus a share.** Fill in both.
4. Still under **What they earn**, set:
   - **Monthly volume tiers (optional).** A higher rate once their customers' card spend in a calendar month passes an amount. For example, above £10,000 earns 12%. Only the spend above each amount earns that rate.
   - **Link remembered for (days).** How long after a click their link still counts.
   - **Who counts.** **Anyone who uses their code or link**, or **New customers only (no paid order before)**.
   - **For how long.** **Lifetime: every order the customer makes**, **A number of days from the first time**, or **First order only**.
5. Under **How they are paid**, choose a **Payout method**:
   - **Off-site payment (bank transfer).** Add their **Bank details and reference notes**. These are stored encrypted and shown only on this form.
   - **Cash Wallet (can withdraw)** or **Site Credit.** Needs a linked customer account. Set a **Minimum payout**. They are paid automatically each morning once what you owe reaches it.
6. Click **Create**.

Open the affiliate again to see **Links and codes**: their link, a link for a channel, their promo codes, their deal links and their clicks over the last 30 days.

## Give an affiliate their links and codes

- **Their link.** Copy it from **Links and codes**. It works on any page of your site, so they can link straight to a competition by adding `?aff=` and their name to that page's address.
- **A link for each channel.** Add `&s=` and a word, for example `&s=tiktok`. Their dashboard and your reports then show which channel brings sales.
- **A promo code with a reward.** Open **Marketing**, then **Promo Codes**, and edit their code, or make a new one. Pick them under **Affiliate**. The code can give any reward a normal promo code can. Do not set an affiliate's code to apply automatically: automatic codes never earn commission.
- **A deal link.** Open **Marketing**, then **Deal Links**, and pick them under **Affiliate**.

## Set a different rate for one competition

On a competition's edit page, find **Affiliate commission** and fill in **Commission on this competition (%)**.

- Leave it empty to use each affiliate's own rate.
- Enter **0** to pay no commission on this competition.
- Any other number replaces every affiliate's rate on this competition.

## Follow an affiliate's commission

Open an affiliate and go to the **Commissions** tab. Each order shows the **Customer**, how it was tracked, the **Card spend**, the rate, the **Commission**, anything **Reversed**, and its status:

- **Pending.** Waiting for the draw and the refund window.
- **Payable.** Ready to pay. It counts towards what you owe now.
- **Paid.**
- **Held.** Waiting for you to check it. See [Check held commission](#check-held-commission).
- **Reversed.** Taken back after a refund, a chargeback or by you.

Your site checks every hour for commission that has become payable.

If you refund or cancel an order, its commission is taken back, in part for a part refund. If commission was already paid, the amount comes off what you owe them next, and their balance can go below zero until new commission covers it. A chargeback takes back all of that order's commission, even if it was paid, and holds that customer's other unpaid commission for this affiliate until you check it.

The **History** tab records every change to the affiliate and who made it.

## Check held commission

A commission is held, and not paid, when:

- the customer shares the affiliate's address or other household details
- the customer's account is flagged
- the affiliate brought more new customers in an hour than your sign-up burst limit
- almost every click on their link in the last 30 days turned into an order, which real traffic does not do
- the same customer charged back another order
- you held it yourself with **Hold**

Use the **Fraud check fired** filter on the **Commissions** tab to find them. Then for each one, either:

- **Release** it. It goes back to pending and becomes payable when its date has passed.
- **Reverse** it. It will never be paid.

## Pay your affiliates

Open **Marketing**, then **Affiliates**. The **What we owe** tab shows every affiliate with commission ready to pay. In the list, **Owed now** is what you owe today, **Pending** is still waiting, and **Held** needs checking.

**Bank transfer affiliates**

1. Click **Statement** for the month to download a **PDF** or **CSV (spreadsheet)** to send them.
2. Make the bank transfer from your bank.
3. Click **Record payment**. Enter the **Transfer date** and the **Bank reference**, and click **Submit**.

The payable commissions are marked paid, and the payment shows on their **Payouts** tab.

**Cash Wallet and Site Credit affiliates**

They are paid automatically each morning once what you owe reaches their minimum payout. To pay them straight away, click **Pay now**.

## What your affiliates will see

When you link a customer account, the affiliate sees an **Affiliate** page in their account on your site. It opens once they accept your terms. It shows:

- their link and code, with a tip to use a channel word per platform
- how they earn, who counts, for how long, and when commission becomes payable
- what is owed to them, pending, under review and paid to date
- their results by month, by channel, and by competition
- their recent orders, with no customer names
- their payouts, and statements to download as PDF or CSV

An affiliate with no customer account sees none of this. Send them their statement each month instead.

## Tips

- Start every affiliate on tracking only. Add a discount to their code later if you want to.
- Give affiliates a channel word for each platform. It soon shows which one sells.
- Keep the refund window at least as long as your refund policy.
- Check the **Affiliates** section of your marketing report to compare affiliates side by side.

## Common questions

**A customer used two affiliates' links. Who gets the order?**
Only one affiliate is paid per order. A typed code wins, then a deal link, then the most recent tracked link, then the affiliate who brought the customer before.

**Why is commission still pending after the competition was drawn?**
It waits for the refund window after the last competition in the order is drawn. An order with tickets in a competition that has not been drawn yet stays pending.

**Why does an affiliate owe us money?**
An order was refunded or charged back after you paid its commission. The amount comes off what you owe them next.

**Does Site Credit earn commission?**
No. Only what the customer pays by card, after discounts, earns.

## Related guides

- [Create promo codes](/offers-and-promotions/promo-codes)
- [Build tracked links and record ad spend](/marketing-and-tracking/tracked-links-and-ad-spend)
- [Cancel and refund an order](/orders-and-refunds/cancel-and-refund)
- [Deal with a chargeback or held credit](/payments/chargebacks-and-held-credit)
