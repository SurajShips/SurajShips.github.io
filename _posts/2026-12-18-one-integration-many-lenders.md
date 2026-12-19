---
# A WRITING NOTE. The file name sets the date: YYYY-MM-DD-short-title.md
published: false   # change to true (or delete this line) to show it
title: "One integration, many lenders: what I learned building a multi-lender offer engine"
summary: "What changes when partners plug into one platform instead of integrating lender by lender, and why approvals went up."
read_time: "3 min read"
---

At FinBox, banks, NBFCs and consumer platforms wanted to offer loans inside their own products. The obvious path was to integrate each partner with each lender, one by one. That doesn't scale: every new lender meant new work for every partner, and every partner ended up with a different experience.

## The decision: one architecture, many lenders

We built a unified, API-driven architecture with a real-time multi-lender offer engine. A partner integrates once. Behind that one integration, the engine checks eligibility across lenders and returns offers in real time, with a fallback when one lender declines.

The results: 10+ partners went live on these journeys, disbursing ₹200 Cr+ a month, and approval rates rose from 18% to 25%.

## Why approvals went up

A single-lender journey has one chance to say yes. A multi-lender journey gives each borrower several chances, as long as the platform can match them to the right lender quickly.

## Three lessons

**1. Flexibility is a product requirement, not an engineering detail.** Every lender has different rules, documents and decision logic. The architecture had to absorb those differences without making the borrower's experience worse.

**2. The funnel tells you where to build next.** SQL dashboards, API analytics and A/B tests on KYC and documentation flows showed exactly where borrowers dropped off. Improving verification success by 15% was worth more than any new feature.

**3. Integrations are revenue.** Each smooth integration brought partners live faster and drove disbursals, which is how the work added ₹15 Cr in partner ARR.

Read the full [case study](/work/finbox-multi-lender-orchestration/).
