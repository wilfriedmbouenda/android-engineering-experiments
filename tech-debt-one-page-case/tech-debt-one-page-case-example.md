# The one-page tech-debt case: filled example

> A made-up grocery app, to show what a filled page looks like. Every name and number here is invented.

**Debt:** checkout event bus  
**Owner:** Sam, Android  
**Date:** March 2

## The decision I'm asking for
Approve 5 days in the next sprint for the first step, done as part of "Save a card for later".

## 1. The problem, in business words
Changes to checkout take about 3 times longer than changes to other screens, and checkout started 2 of our last 3 production incidents. The next quarter's roadmap has 4 checkout features.

## 2. Where the debt is, and how you know
The checkout flow passes state through a homemade event bus (about 40 events) instead of a ViewModel. The last 6 checkout tickets took a median of 8 days, against 3 days for other screens. Two incident reports point to events arriving in the wrong order.

## 3. What changes for the business when it's fixed
Checkout features ship at the same pace as the rest of the app, and the team stops losing days to checkout incidents during promotions.

## 4. The cost of doing nothing
About 5 extra days on each of the 4 roadmap features: roughly 20 engineer-days this quarter. The incident risk stays during the summer promotion.

## 5. The first small step, and what it costs
Move the payment step (8 of the 40 events) to a ViewModel with one state, behind a feature flag. One engineer for 4 days, plus 1 day of QA. Easy to roll back with the flag.

## 6. The evidence that would justify going on
Keep going if the next 2 payment-step tickets close in under 4 days and the payment step causes no incident for 6 weeks. If not, stop and leave the rest as it is.

## 7. The project it can ride along with
"Save a card for later" is planned next quarter and changes the payment step. Do the first step as part of that feature.

---

The debt never goes to zero. The goal is to create less of it, and to say so early when a fast feature will cost options later.
