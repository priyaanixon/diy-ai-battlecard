# Our Product Context

Read on every run by the diy-ai-battlecard skill. Keep it factual — the prototype comparison depends on this file being accurate, and every claim in the battlecard should trace here.

## Basics
- **Product name:** [Your Product Name]
- **What it does (1 plain sentence):** [e.g., Auto-drafts security questionnaire answers from verified docs with human sign-off]
  - *Test:* a smart person outside your company understands it with no follow-up questions.
- **Category:** [The category the product competes in — and what DIY workflow it replaces]

## Pricing & cost
- **Annual starting price:** [$X/year on Growth]
  - *Source:* [Price list / `[VERIFY: current price]`]
  - *Note:* use the price the target buyer will actually pay, not the entry tier if they'll outgrow it.
- **Realistic first-year cost for the target buyer:** [Subscription + implementation + internal setup hours]
  - *Rule:* implementation and setup time are almost never zero, even when onboarding is self-serve.
- **What DIY costs today (in time):** [Hours/month spent maintaining the prompt, pipeline, and edge cases — `[ESTIMATE: basis]` if not measured]
  - *Why it matters:* the Day-90 breakdown compares this to the subscription. Without it, the comparison is one-sided.

## Production safeguards DIY lacks
These are the mechanisms the battlecard is built on. Each one needs a name and a "when it breaks" trigger.

| Safeguard | What it does | When DIY fails without it |
|---|---|---|
| **Source-doc citations** | [e.g., Every answer links to the verified doc it came from] | [The prompt can't detect a doc change, so stale answers go out undetected] |
| **Human sign-off routing** | [e.g., Slack approval before export] | [No one is accountable when an output is wrong] |
| **Export audit log** | [e.g., Who approved what and when] | [A failed audit has no trail to defend] |
| **Role permissions** | [e.g., Only admins can verify] | [Anyone can mark an answer verified] |
| **[Additional safeguard]** | [what it does] | [when DIY fails without it] |

**Rule:** if a safeguard is not in this table, it can't be a failure mode in the battlecard. The battlecard's credibility depends on the mechanisms being real and named.

## Setup & effort
- **Verified setup window:** [e.g., Upload 3 past files and go live in 1 afternoon]
  - *Source:* [Customer data / `[ESTIMATE]` / `[VERIFY]`]
- **Buyer-side effort:** [Hours, and whose time]
- **What the buyer has to do vs. what we do:** [Migration, training, integration work]

## DIY-wins boundary (required)
- **When the buyer should just use DIY:** [e.g., Under 2 runs per month with 1 owner and zero external compliance risk]
  - *Test:* a real buyer could read this and decide to keep their prompt. If nobody would be deterred, it's not a boundary.
  - *Rule:* name the threshold — team size, run volume, source count, approver count. "It depends" is not a rule.
- **The edge cases that push a buyer past DIY:** [What specific situation makes DIY insufficient — e.g., "more than one approver," "SOC 2 evidence required," "a second source doc"]
- **What we tell a rep to say when DIY wins:** [One line a rep can actually say, e.g., "You're under the threshold — stay on your prompt and come back when you hit X"]

## Proof
- **Verified proof points:** [Only confirmed metrics, customer outcomes, or certifications]
  - *Format:* [claim] — [source] — [date].
- **Customer outcomes against DIY:** [Cases where a buyer switched from a DIY workflow — with a real quote or metric, or `[PROOF NEEDED]`]
- **Proof gaps:** [What the battlecard would like to claim but can't source]

## Competitive frame
- **The DIY alternatives buyers actually use:** [Named tools — ChatGPT, Claude Projects, Zapier, n8n, custom scripts]
- **Where DIY is genuinely good:** [The use cases where it's the right answer — the battlecard must say this fairly]
- **Where we're stronger:** [Dimension + source or `[ESTIMATE]`]
- **Where DIY is stronger than us:** [Dimension + source — required, not optional]

## Constraints
- **Claims we must not make:** [e.g., "can't say we replace the prompt entirely," "can't name a competitor"]
- **Legal / review required for:** [Customer names, pricing comparisons, security claims]
- **Pricing effective through:** [When this price changes — prevents stale battlecards]

## Last validated
- **Date:** [YYYY-MM-DD]
- **Owner:** [Who keeps this current]
- **Confidence:** [High / Medium / Low — and why]
