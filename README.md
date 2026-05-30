# Subspace.money — Product Teardown
**Vocallabs.ai · Product Intern Assignment · May 2026**

---

## What's in this repo

| File | What it is |
|------|-----------|
| `Subspace_Product_Teardown.pdf` | Full teardown — 5 feedbacks across all product pillars |
| `subspace-redesign-mockup.html` | Interactive mockup of the redesigned home screen (Feedback #01) |

---

## The 5 Feedbacks (quick summary)

| # | Pillar | Observation |
|---|--------|-------------|
| 01 | UX + GTM | Home screen has no clear first action — 4 competing tiles, blank state, and a leaked code string (`quickPayments.noOptions`) |
| 02 | Features | Shared subscriptions run on blind trust between strangers — users are losing real money with no recourse |
| 03 | UX + Competitor Analysis | A full chat product (Group / Private / Anonymous) sits in the main nav with no clear purpose |
| 04 | UX + Features | Wallet shows "Locked Amount" with zero explanation — suppressing top-up conversions |
| 05 | GTM + Potential Collaborations | The Negotiate API is Subspace's biggest moat but has no B2B GTM — Minna Technologies built a $100M+ business doing exactly this with banks |

---

## About the mockup

`subspace-redesign-mockup.html` is a side-by-side before/after of Feedback #01.

Open it in any browser — no install needed.

It shows:
- **Current screen:** the 4-tile cluttered home, blank empty state, and the leaked i18n key
- **Proposed redesign:** a single onboarding question that routes users into the right flow

The point isn't that the visual is final — it's to show concretely what "replace 4 tiles with one clear question" actually looks like in practice.

---

## How I approached this

I went through the Subspace web app as a real user — signed up, explored shared subscription groups, checked the wallet, clicked through every tab. 

The leaked code string and the Play Store reviews about people losing money on shared subscriptions were the two things that stood out most immediately. The rest came from digging into the product more carefully and looking at how similar companies (Minna Technologies) have grown.

---

*Built for the Vocallabs.ai Product Intern assignment. Happy to walk through any of this in detail.*
