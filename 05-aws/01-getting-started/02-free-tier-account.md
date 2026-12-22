# Setting up a Free Tier account

> Part of **Getting started with AWS** (GeeksforGeeks AWS tutorial, section 1). Notes are in my own words.

> **Older tutorials are out of date here.** They describe "12 months free" with 750 hours of `t2.micro`. New customers now get **credits** and choose a **Free plan** or a **Paid plan**. In October 2026 AWS also added a new, simpler sign-up. Checked on the AWS pages in December 2026; read [aws.amazon.com/free](https://aws.amazon.com/free/) before you sign up, because this changes.

## What you get now

| | **Free plan** | **Paid plan** |
|---|---|---|
| Sign-up credit | 100 USD | 100 USD |
| Extra credit for activities | Up to 100 USD | Up to 100 USD |
| Can you be charged? | No, unless you upgrade | Yes, for use beyond the credits |
| Services | A selected list | All |
| **Always free** monthly allowances | Yes | Yes |
| Short-term trials | No | Yes |
| Ends | After **6 months** or when the credits are used, whichever is first | Does not end |

Rules worth knowing:

- Only for people **new to AWS**. If you have or had an account, you don't qualify.
- Each activity gives 20 USD, for example launching and terminating an EC2 instance. Find them in the **Explore AWS** widget on the console home page.
- You can go from Free to Paid at any time, but **never back**.
- You can't extend the Free plan.
- Joining an **AWS Organization** or setting up Control Tower turns a Free plan into a Paid one, and stops you earning more credits.
- AWS's own pages give both 6 and 12 months for how long credits live, depending on the case. Trust the date on **your** Credits page.

**When the Free plan ends**, the account closes and you lose access. AWS keeps the content for **90 days**. Upgrade within that time to get it back; after that it is deleted.

## The three kinds of "free"

| Kind | Example of how it behaves |
|---|---|
| **Credits** | Money that pays for any eligible service until it runs out |
| **Always free** | A monthly allowance for more than 30 services, such as some Lambda requests or DynamoDB storage. Use above it takes credits, then money on the Paid plan |
| **Trials** | Free for a set time after you first use one service (Paid plan only) |

So "EC2 is in the Free Tier" now means "your credits can pay for it", not "it costs nothing".

## Two ways to sign up

| | **Sign up for AWS (new)** | **Sign up for AWS (advanced)** |
|---|---|---|
| Sign in with | Email, Google, GitHub, Apple or Amazon (an **AWS Builder ID**) | A **root user** email and password |
| Unit of work | A **project**, which holds an AWS account | An AWS account |
| Region | **One, chosen for you** from your country (Mumbai is one of the seven used) | Any |
| Permissions | You and your team are administrators; IAM users can't use the console | Full control of IAM |
| Spend limit that pauses the project | Yes, on the Paid plan (from 20 USD) | No; use [AWS Budgets](../11-billing/README.md) |
| Best for | A quick personal project | Learning AWS properly, companies, regulated work |

You can move from new to advanced later with **Activate advanced features** (upgrade to Paid first). It can't be undone.

**For these notes choose advanced.** The examples use several AWS features that the new experience hides: Region choice, your own IAM set-up, Organizations.

## Before you start

- An email address you will keep. For a team, a shared mailbox.
- A phone that can receive an SMS or a call.
- A payment card. The advanced sign-up always asks for one. The new sign-up says most people don't need one, but it may ask and hold about 1 USD for a few days.
- **In India**: your contract is with AWS India, the bill is in INR, and you must verify your identity with a document. The name must match the document exactly. AWS India takes 2 INR from the card as a check and gives it back.

## Steps (advanced sign-up)

1. Open the AWS sign-up page from [aws.amazon.com](https://aws.amazon.com/) and choose the advanced option.
2. Enter the root email and an account name such as `yourname-learning-dev`. Verify the email with the code.
3. Set a long, unique password from your password manager.
4. Choose the **Free plan**.
5. Enter your contact details and accept the agreement.
6. Add the payment method.
7. Confirm your phone number.
8. Choose **Basic support**. It is included and is enough for learning.
9. Wait for the activation email. It takes minutes, sometimes up to 24 hours.

## The first 15 minutes after that

Do this before you create any resource.

1. **MFA on the root user**, with a passkey. AWS requires MFA for every root user. Register a second device too, so a lost phone does not lock you out. See [IAM: MFA](../02-iam/README.md).
2. **No access keys for root.** Never create them.
3. **Make a daily user** in IAM Identity Center and stop using root. Steps are in [the business account topic](03-business-account.md).
4. **Create a zero-spend budget** so that the first cent sends an email.
5. **Check the alert email**: *Billing → Billing preferences → Alert preferences*. AWS mails you at 85% of an always-free limit.
6. **Pick one Region**, such as `ap-south-1`, and stay in it.

Check your plan and credits from the CLI:

```bash
aws freetier get-account-plan-state --region us-east-1
aws freetier get-free-tier-usage --region us-east-1 \
  --query 'freeTierUsages[].{service:service,type:usageType,used:actualUsageAmount,limit:limit,unit:unit}' \
  --output table
```

`get-account-plan-state` returns the plan type, its status, the credits left and the end date.

## What eats credits quickly

These run all day, used or not:

- NAT gateway
- Load balancer
- RDS or Aurora instance, OpenSearch, Redshift
- EKS cluster (the control plane has an hourly fee)
- **Public IPv4 addresses**, also the one on a running instance
- EBS volumes of a **stopped** instance, and forgotten snapshots

Habit: **delete at the end of every lab.** Every lab in these notes ends with a "Clean up" block.

## Closing the account

*Account → Close account*, as root for a standalone account. You can reopen it for **90 days**. Delete the resources first, because the last bill still comes for what was used.

## Common mistakes

- **Expecting 12 months of free EC2.** That offer is not for new accounts.
- **Opening a second account for more credits.** Not eligible.
- **Joining the company organization with a Free plan account.** It becomes Paid at once.
- **Keeping your only copy of something** in a Free plan account. It closes by itself.
- **Using root every day.**

---

← [Cloud and AWS basics](01-cloud-and-aws-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Business account](03-business-account.md) →
