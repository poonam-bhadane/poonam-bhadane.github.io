---
title: "Four resellers, 24,000 fake accounts: building a small fraud check for first-order discounts"
description: "New-customer discounts attract people who open account after account to claim them again. I built a small prototype of the signup check that enterprise tools such as Ravelin offer, to understand how it works and where it stops."
pubDate: 2026-12-02
tags: ["Fraud detection", "Promo abuse", "AWS", "Ravelin", "Prototype"]
draft: false
---

Picture a Pet Food website. New customers get 10% off their first order. It's a sensible offer: it brings people in, and some of them stay.

Now picture one person who notices that the shop only checks whether an email address is already registered. They sign up as `poonam@gmail.com` and order. Then as `poonam+1@gmail.com`. Then `poonam2@gmail.com`, then `p.oonam3@gmail.com`. Gmail ignores the dots and everything after the plus sign, so all of these land in one inbox. To the shop, each one is a brand new customer who deserves a discount.

That is the problem I wanted to understand. I built a small prototype around it, with four made-up resellers who created 24,000 fake accounts between them.

## The problem is wider than one shop

The same pattern shows up wherever a company pays for new accounts. Online shops give a first-order discount. Ride-hailing apps give new riders a couple of free rides, and some people open several accounts to keep getting them. Each fake account costs a small amount. Thousands of them add up.

I don't have reliable numbers for how common this is, so I won't make any up. What I can point to is a [survey by Ravelin](https://www.ravelin.com/blog/promotion-abuse-ecommerce), a fraud prevention company: about half of the merchants they asked said promo abuse had increased over the past year. A vendor has an interest in saying this, so I read it as a hint and not as proof. It matches what I expected, though.

Companies that take this seriously buy a service for it. Ravelin is one such service. A shop sends it events such as registrations, vouchers, orders and refunds. Ravelin answers at each point with a recommendation to allow, review or block. It links accounts that share devices, emails and payment methods, and its rules can be tested before they go live. It's built for large merchants, and as far as I can tell its pricing is by quote.

## Why I built a small version

I wanted to understand the technique, not only read about it. I haven't used Ravelin, and I don't have a production fraud system I can show. So I built a small version of the same idea and made every decision myself.

Two things to say plainly. All the data is synthetic: I generated the customers, the emails, the devices and the addresses. And I wrote both the data generator and the scoring rules, so the results show that the method works, not how well it would do against real resellers.

## The four resellers

I made them different on purpose, because real ones are different too.

- **R1** adds `+1`, `+2`, `+3` to the same few addresses. Few devices, few IPs, a phone number reused. The lazy one.
- **R2** adds random digits to a name (`katzenfutter4821@`) and rotates about 40 devices.
- **R3** mixes Gmail dot tricks with digits and uses about 400 different IPs.
- **R4** is the hard one. Each account gets a different random name, there's roughly one device for every five accounts, and the IPs change constantly. Only five delivery addresses repeat.

Around them I put 50,000 genuine customers, with the awkward cases that real shops have: families who share a device and a home address, offices and universities where many people share one IP address, and people whose email ends in a birth year, like `anna1990`.

## How the check works

Three steps, and they run when someone clicks "Create account", before the account exists.

**1. Normalise.** Turn each email into a stable key. Lowercase it, remove dots for Gmail, drop anything after a plus sign, strip trailing digits. After that, `poonam+1@`, `poonam2@` and `p.oonam3@` are all the same key. I do the same for the delivery address (ignoring flat numbers) and the phone number.

**2. Link.** Count how many existing accounts share the email key, the device, the IP, the address and the phone number. One match tells you little. Several together tell you a lot.

**3. Score and decide.** Add up the evidence. A high score blocks the signup. A middling score creates the account but withholds the discount. A low score welcomes the customer as normal. Every decision comes with reasons in plain words, such as "email alias of 1,691 existing accounts" or "delivery address on 1,017 accounts".

The part I care about most is fairness. I didn't want a family of five to lose a discount because they live together. So the discount stays per account, but up to four accounts at one delivery address can each get it. A reseller reusing one address gets four discounts, not thousands.

## What went wrong first

My first run flagged 58% of the genuine customers. That's a terrible result, and it taught me more than the final numbers.

The cause was my own data. My made-up names and addresses came from small lists, so many "different" genuine customers accidentally shared an email key or an address. I fixed the generator so that genuine customers look genuinely different.

The second lesson came from the rules. Many real people are `anna12` or `anna34`. When I treated a shared email key as strong evidence, I punished all of them. So I made the email key a weak signal on its own. It only becomes strong when it's combined with a burst of signups, or with a shared device or address. The live demo has `anna12@gmail.com` as an example: it matches 33 existing accounts and is still allowed.

## What it showed

On 74,000 synthetic signups, replayed in time order:

- 99.8% of the 24,000 reseller accounts were blocked or lost the discount. 50 still got it.
- 12 of 50,000 genuine customers were blocked. About 1% (520) lost the discount, roughly two thirds of them because their household was already at the four-account cap.
- If every fake account placed one €30 order, the discount would cost about €72,000. That number rests on my own assumption, so I label it as one on the site.

The least comfortable number is that 1% of real customers lose the discount. In a real shop, that's where a person would look at the review queue and decide. I showed the queue on the dashboard for that reason.

## How it's built

The data generator, the rules and the replay are Python and use only the standard library. The live check is a small AWS setup: API Gateway, a Lambda function and a DynamoDB table holding a read-only snapshot. The website is static, on S3 and CloudFront. The same rules also exist in JavaScript, so the demo still works when the API is off. I compared the two versions on 10,000 cases and they agree.

Cost mattered to me. The API is throttled to two requests per second, a $5 monthly budget raises alerts, and an alert at 80% switches the API off by itself. I estimate the cost at a few dollars a month at most. The estimate comes from AWS list prices, and I'll check it against my bill.

## What it doesn't do

I'd rather list these than let a tidy dashboard suggest the work is finished.

- The first few accounts of each reseller get through. A pattern needs a few accounts before anyone can see it.
- A reseller who changes the email, device, IP, phone and address for every account would not be caught by these signals.
- A reseller who spreads accounts over many addresses gets four discounts per address. In a real system, I'd flag addresses that reach the cap quickly.
- There's no machine learning, because I have no real labelled outcomes to train on. There's also no payment signal. A card fingerprint at checkout would be the strongest extra link.
- It sees one shop. A service like Ravelin sees patterns across many merchants, which a single shop never could.

## Try it

[Open the live demo](https://d3lyod7bg3s7ww.cloudfront.net). On the Try it page, pick a scenario such as "Reseller: hidden behind a new name" and watch which signals give it away. On the dashboard, press Replay to watch the year of signups go through, and see the red line stay almost flat. The code is on [GitHub](https://github.com/poonam-bhadane/pawfectguard-fraud-detection).

If you've handled promo abuse in a real shop and think my rules miss something, I'd like to hear it. You can find me in the [contact section](/#contact) of the home page.
