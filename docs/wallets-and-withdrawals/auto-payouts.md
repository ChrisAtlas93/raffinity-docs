---
title: Send withdrawals automatically with Auto Payouts
description: Connect Fumopay so approved withdrawals are paid straight to the customer's bank, test it safely, choose your rules and go live.
---

# Send withdrawals automatically with Auto Payouts

Auto Payouts pays withdrawals straight into the customer's bank through Fumopay, so you no longer make each transfer by hand. It is off until you set it up, and you can go back to paying by hand at any time.

## Choose how withdrawals are sent

Open **Settings**, then **Auto Payouts**. Under **How withdrawals are sent**, pick one:

- **You send them yourself.** Customers type their bank details. You make each transfer, then mark it paid. This is how it works today.
- **You approve, we send.** Customers connect their bank. You approve each withdrawal and it is sent for you, usually within minutes.
- **Automatic within your rules.** Withdrawals inside your rules are sent with nobody looking. Anything outside them waits for you.

Whichever you choose, a customer's ID is always checked by you before anything is sent. Changing this only affects new withdrawals. Ones already asked for carry on the way they started.

## Connect to Fumopay

You need a Fumopay account first. The keys are in the Fumopay portal, and the sandbox has its own portal and its own keys.

1. Under **Connection to Fumopay**, enter a **Contact email**. Fumopay sends one-time codes here, so use one your staff can open.
2. Enter the **Sandbox keys** and **Live keys**: the **Profile key** and **Secret** for each.
3. **Account ID (optional)** is only used to read your payout account balance. Ask Fumopay for the "disbursement account ID". It is not your account number or sort code. Leave it empty if you do not have it.
4. Copy the webhook address shown under **Paste into Fumopay as the webhook address** into Fumopay, and add your website address in Fumopay under **Account**, **Domains**.
5. Click **Test connection**.

Saving any change asks for your password, and shows you a list of what changed first.

## Test before real customers use it

**Sandbox or live** has three stages:

- **Sandbox, no real money.** A sandbox payout marks a withdrawal paid with no money sent.
- **Live test, up to £5 to test customers.** Real money, £1 to £5 at a time, only to your test customers and only when you approve it.
- **Live, real money.** For every customer.

Choose up to 20 **Test customers**. Use your own accounts. Only these customers see the new way to withdraw while you test. Everybody else carries on withdrawing the way they do now.

To test, choose **You approve, we send**, sign in to your site as a test customer, connect a bank and ask for a withdrawal. Then approve it in **Payments**, **Withdrawals**. If the sandbox cannot pay, use **Live test** instead. A paid live test proves payouts work just as well as a sandbox payout.

## Before you go live

The **Before you go live** list shows what is done. Only working live keys are required. The rest is worth doing:

- A test payout was paid.
- The live keys work. They are checked when you save, or press **Try live keys**.
- Money in the live payout account. Send some from your bank to the account details in the Fumopay portal.
- Low balance warning set.
- Somebody gets the problem emails.
- Customers can send their ID.
- Fumopay's messages arrive (the webhook). Payouts still work without it, a little slower.

When you are ready, choose **Live, real money** and save.

## Set your rules for automatic payouts

These only show with **Automatic within your rules**. Every rule has to pass. If one does not, the withdrawal waits for you to approve. It is never refused, and it does not go by itself later.

- **Send automatically up to**, for one withdrawal.
- **Daily limit for each customer** and **Weekly limit for each customer** (optional).
- **Hold each customer's first withdrawal for approval.**
- **Hold withdrawals for approval after staff add cash to a wallet.** If staff added cash in the last 24 hours, the withdrawal waits. This catches mistakes like £500 typed for £50.

These are always checked and cannot be switched off: ID verified, bank proved by the customer with their own name on it, bank not changed recently and not used by another customer, and account not banned, frozen or flagged.

Click **Try these on the last 30 days** to see how many of your recent withdrawals would have gone by themselves. It needs at least 10 withdrawals to tell you anything useful.

## The name on the bank account

When a customer connects their bank, their bank tells us the name on the account. Before a payout is sent, the name is checked against the customer's first and last name.

- A name that matches lets the payout go.
- A name that is close (for example CARTER SJ for Sarah Jane Carter) is never sent automatically. It waits for you, with the bank's answer shown.
- If the bank says the name does not match, the payout stops before any money is sent, and you see what the bank said.

This is why customers are asked for their full first and last name when they set up their account and before they connect a bank.

## When a payout needs you

Payouts that need a person show on the withdrawals list, and the people under **Alerts**, **Who gets the problem emails** are emailed. Leave it empty to use your usual admin addresses. Open the withdrawal to see what happened and what you can do:

- **Check now** asks Fumopay for the latest.
- **Enter code** when Fumopay sends a one-time code to your contact email, or **Ask for a new code**.
- **Send it anyway** or **Send again** after you have looked into it.
- **Switch to a bank transfer by hand** to pay it yourself instead.
- **Return the money** puts it back in the customer's Cash Wallet.

**Pause payouts** at the top of the withdrawals list stops every payout from starting until you press **Resume payouts**.

An approved payout is always started, and started again if the first try fails. When a withdrawal shows **On its way**, the money really has set off.

## Low balance

Set **Warn me when the payout account drops below** to be emailed before your payout account runs out. If it does run out, payouts wait and send by themselves once you top up. The warning needs the Account ID. Without it, a payout that is short stops and waits for you, so switch on the low balance alert in the Fumopay portal as well.

## Related guides

- [Approve and pay withdrawals](/wallets-and-withdrawals/withdrawals)
- [Understand the wallet and set your wallet rules](/wallets-and-withdrawals/wallet-rules)
