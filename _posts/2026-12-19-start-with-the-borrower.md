---
# A WRITING NOTE. The file name sets the date: YYYY-MM-DD-short-title.md
published: false   # change to true (or delete this line) to show it
title: "Start with the borrower, not the journey"
summary: "Why I research the borrower persona and write the problem statement before designing a single screen of a lending journey."
read_time: "3 min read"
---

When a partner asks for a new loan journey, the tempting move is to open a flow from a previous project and adapt it. Onboarding, KYC, underwriting and disbursal look the same on a whiteboard, whether the loan is personal, business, MSME, auto or microfinance.

They aren't the same for the people going through them. So every journey I build starts with two things, before any screen.

## 1. The borrower persona

Who is this borrower, and what is true about them that changes the journey?

- **How they reach the journey.** A salaried borrower applying in a consumer app is a different starting point from a microfinance customer onboarded by a field officer at their door.
- **What they can provide.** Documents, bank statements and credit history vary widely by segment, and every missing input is a potential drop-off.
- **What they're trying to get done.** Speed, the loan amount, or simply a clear answer.

## 2. The problem statement

Then I write down the problem the journey has to solve, in one or two sentences, for that segment. For example: field teams lose time on manual hand-offs between onboarding, underwriting and disbursal. Or: partners need to reach many lenders without building a separate integration for each.

A clear problem statement settles arguments later. When a new feature request comes in, the question becomes "does this move the problem?", not "is this a good idea?"

## Then the journey

Only then do I design the flow: which checks run where, which third-party APIs sit behind each step, where a borrower can drop off and how to recover them. The aim is simple: get as many of the right borrowers through as possible, with the least friction.

This is how I worked on the [microfinance LOS](/work/m2p-microfinance-los/), where the field team's reality shaped a mobile-first workflow, and on the [multi-lender journeys](/work/finbox-multi-lender-orchestration/) at FinBox, where the segment decided which lenders and checks mattered.
