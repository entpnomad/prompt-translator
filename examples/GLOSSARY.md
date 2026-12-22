# Glossary: what I say → precise term

Copy this file to `docs/GLOSSARY.md` in your project. The prompt translator reads it first and adds a row whenever it translates a new phrase.

## Dictation mishearings
| Dictated | Meant |
|---|---|
| "get hub" | GitHub |
| "post grass" | Postgres |
| "next yes" | Next.js |

## Product / UI
| You say | Precise term | Where |
|---|---|---|
| "make it feel instant" | optimistic UI + skeleton loaders | `src/...` |
| "show it step by step" | progressive disclosure | `src/...` |
| "where people give up" | drop-off / completion rate | `analytics/...` |

## Design
| You say | Precise term | Where |
|---|---|---|
| "it's stuck to the bar" | inconsistent inset; use one spacing token | `styles/tokens...` |
| "greyed out but why?" | disabled state with a visible reason (tooltip) | `components/...` |
| "the page jumps when it loads" | layout shift (CLS) | `...` |

## Business & marketing
| You say | Precise term | Where |
|---|---|---|
| "people keep leaving" | churn | `analytics/...` |
| "monthly money" | MRR (monthly recurring revenue) | `finance/...` |
| "what a customer is worth" | LTV (lifetime value) | `finance/...` |
| "how long to earn back the ad spend" | CAC payback period | `marketing/...` |
| "sell them more of the same" vs "something else" | upsell vs cross-sell | `pricing/...` |
| "show up in ChatGPT" | answer-engine optimisation (AEO) | `marketing/...` |
