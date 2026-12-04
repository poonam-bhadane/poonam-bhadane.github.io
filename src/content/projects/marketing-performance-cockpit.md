---
title: "Marketing Performance Cockpit: from \"revenue moved\" to \"here is why and what to do\""
summary: "An interactive performance view across 5 markets and 7 channels. It compares results with plan, separates marketing execution from promotions, market conditions and tracking errors, and turns the diagnosis into a weekly narrative with owners and follow-ups."
status: prototype
order: 0.5
tags: ["Marketing analytics", "Performance diagnosis", "Variance analysis", "Python", "Stakeholder reporting"]
live: "/demos/marketing-performance-cockpit/cockpit.html"
liveLabel: "Open the cockpit"
---
## The problem
Every week a country team reports a number that moved. The useful question is not what the number is. It is whether the change is real, what caused it, and what to do about it. A revenue drop can come from a broken tag, a promotion that pulled demand forward, a competitor discount, a budget cut, poor traffic, a stock-out or the weather. Each needs a different response, and acting on the wrong one wastes budget.

This project is a working model of how I would own that view. It uses a fictional online retailer, Lumora Home, with 5 markets, 7 channels and 104 weeks of synthetic data. No real company or customer data is involved.

## What you can do in the demo
- Pick a case, such as France on 7 April, and see the status, the key numbers and the diagnosis.
- Switch between a **Leadership** view (three lines and the decision needed), a **Country team** view (the full detail) and a **Channel owner** view.
- Read the waterfall from plan to actual revenue, split into traffic, conversion and order value.
- Add recommended actions to an action log with an owner and a status.
- Switch on **Reveal answer key** to compare the cockpit's reasoning with the events I planted in the data.

[Project page with the full explanation](/demos/marketing-performance-cockpit/index.html)

## An example
In France in early April, analytics shows orders falling sharply. The cockpit shows that backend revenue is only 1.2% below plan, and that analytics captures 56% of orders instead of the usual 90%, right after a checkout release. The finding is a tracking problem, not a demand problem. The recommendation is to fix the tag and change no budget.

## How it works
1. **Synthetic data.** Revenue is generated from a known model (sessions, conversion rate, order value, seasonality, promotions). Nine realistic events are planted in 2025.
2. **Backend is the truth.** Channel numbers from analytics are rescaled to backend orders, so tracking errors cannot distort the commercial view.
3. **Variance decomposition.** The gap to plan is split per channel into a traffic, a conversion and an order-value effect. The three add up exactly to actual minus plan.
4. **Driver detectors.** Eight rules look for tracking gaps, low-quality traffic, budget changes, competitor pressure, post-promo dips, organic or external demand and unexplained conversion drops. Each finding carries evidence, a confidence level, an owner, follow-up questions and a suggested test.
5. **Narrative and actions.** Each market-week gets a review narrative written in the order a meeting follows: what changed, why, the commercial implication and the actions.

## Does it work?
The answer key was kept out of the analysis and used only for scoring.

| Check | Result |
|---|---|
| Planted events found and classified correctly | 9 of 9 |
| Normal market-weeks wrongly flagged | 5 of 487 (1.0%) |
| Logged events with no real effect correctly ignored | 31 market-weeks |
| Stock-out in Spain | Reported as an unexplained conversion drop with low confidence, because nothing in the data says "stock" |

The thresholds are set from business reasoning, such as a 20% budget change being material, and were not tuned to the answer key.

## What it demonstrates
| Skill | Where you see it |
|---|---|
| Integrated performance view | Revenue, spend, margin and customer metrics across markets and channels |
| Diagnosis | Separating execution, promotion, market, organic demand and data issues |
| Recommendations | Owners, follow-up questions and next actions for each finding |
| Performance narrative | Weekly review text and a leadership brief, with different views for different audiences |
| Follow-through | An action log that carries decisions into the next review |
| Measurement and planning | A suggested test and a forecast or budget implication for every finding |
| Data judgement | Knowing when a number is unreliable, and saying when the cause is unknown |

## Limits
The data is synthetic and cleaner than real data. The plan is built from the same model as the actuals, so it is more accurate than a real forecast. Channel revenue is whatever the analytics tag reports, rescaled to backend, with no attribution or marketing-mix model. About 1% of normal weeks are flagged because weekly revenue naturally moves by about 2.4%.

## What I would build next
A measurement and planning module: a test designer (geo holdout, budget step) for cases where the driver stays uncertain, and a budget scenario view that uses diminishing returns, so learning from tests flows into the next forecast.
