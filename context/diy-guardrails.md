# DIY AI Competitive Guardrails

Read on every run by the diy-ai-battlecard skill. This file holds **process rules** — how to compete against a buyer's internal build without insulting it. Product facts live in `context/our-product.md`.

## Rules for winning against internal builds

### 1. Compliment the builder first
- **Principle:** Saying *"that's actually the smartest way to test whether the workflow matters"* disarms defensiveness immediately.
- **Test:** read the opening of the battlecard. Does it name what the prototype got right before it names anything that breaks?
- **Rule:** the first mention of the DIY workflow is a genuine compliment — not a backhanded one. "It's impressive you got this far with a prompt" is not a compliment.
- **Why:** the builder is usually the champion. If the battlecard reads as a critique of their work, they'll defend the prototype instead of evaluating the software.

### 2. Sell Day 90, not Day 1
- **Principle:** Anyone can get an 80% demo in an afternoon with an LLM prompt. Budgets unlock for the last 20%: source freshness, permissions, auditability, and not waking an engineer when an API schema changes.
- **Test:** does every failure mode in the battlecard describe something that happens *after* the prototype works — not something that stops it from working at all?
- **Rule:** the Day 1 vs. Day 90 framing runs through the whole battlecard. Don't argue DIY is broken; argue it's incomplete for the last 20%.

### 3. Use edge cases, not hypotheticals
- **Principle:** Offer to run the buyer's messiest real file through both their prompt and your product side by side.
- **Test:** is the offer specific enough to accept? "Let's do a side-by-side" isn't; "send us the questionnaire that took the longest last quarter" is.
- **Rule:** every battlecard ends with a concrete side-by-side offer, named edge case included.

## Rules for failure modes

Every failure mode must be one of three things. Label it.

- **Mechanism** — a concrete workflow fact. "When the source doc changes, the prompt has no way to detect it, so the output keeps the old answer."
- **Call-note evidence** — the buyer or builder described it happening. "The champion said the webhook broke twice last month."
- **`[HYPOTHESIS]`** — reasoned but not evidenced. Never presented as a mechanism.

**The mechanism test:** could you explain *why* it breaks to a skeptical engineer, using only the workflow itself? If not, it's a hypothesis.

**The trigger test:** does the failure mode name *when* it happens? "At scale" isn't a trigger. "When more than one person edits the source doc" is.

**The specificity test:** does the failure mode name the *component* that fails? "The prompt" is too vague; "the prompt has no way to detect a source-doc change" names the mechanism.

## Rules for the DIY-wins threshold
- **Every battlecard states a threshold** — the specific team size, run volume, source count, or approver count below which the buyer should keep their prototype.
- **No hedged thresholds.** "It depends" isn't a rule. "Under 2 runs/month with 1 owner and zero external compliance risk" is.
- **The threshold comes from `context/our-product.md`** — not invented on the spot.
- **The rep line is written out verbatim** — e.g., "You're under the threshold — stay on your prompt and come back when you hit X." A threshold with no script is a rule the rep won't use.

## Rules for the Day-90 TCO breakdown
- **Every dollar figure is tagged `[ESTIMATE: basis]`** unless it's in the call note. An untagged dollar figure is an invented number.
- **Include what DIY costs today.** The TCO table compares subscription cost against the buyer's current maintenance burden — omitting the DIY cost makes the comparison one-sided.
- **Name the risk owner on each row** — who gets blamed if the output is wrong. A row with no owner is a failure mode with no consequence.
- **No fear framing.** The table is a TCO comparison, not a scare sheet. If it reads as a warning, it will be dismissed.
- **Keep the software column honest.** Include what the software *doesn't* do, or the table fails the same test as a one-sided comparison.

## Banned phrases
| Avoid | Why | Instead |
|---|---|---|
| toy script | Insults the builder | "A good way to test whether the workflow matters" |
| amateur hack | Same | "A reasonable v1" |
| AI wrapper | Dismissive of the whole category | Name what it actually does |
| game-changing | Empty superlative | State the specific improvement |
| seamless | Hides friction | Describe the actual steps |
| revolutionary | Same | Describe the specific change |

Also cut: *just a prompt, glorified spreadsheet, duct-tape solution.* These are variants of "toy script" and read the same way to the person who built it.

## Rules for objection handlers
- **Validate → Shift to Day 90 → Proof**, in under 4 sentences.
- **Validate** the prototype genuinely — not "that's interesting, but…"
- **Shift** to what changes after the prototype works — not to what's wrong with it now.
- **Proof** with a mechanism, a customer outcome, or a side-by-side result — never a reassurance.
- **No "yes, but" openings.** "Yes, but" signals the validation was fake.

## Rules for diagnostic questions
- **Neutral and inspection-inviting.** The question should help the buyer look at their own upkeep burden, not expose them.
- **Bad:** "Have you thought about what happens when it breaks?"
- **Good:** "When the source doc changes, how do you find out the answer is stale?"
- **One requirement per question.** Don't stack.
- **No leading questions.** "Don't you worry about scale?" is leading; "How many runs a month before this gets hard to maintain?" isn't.
- **No condescension.** Scan for "have you considered…" and "did you think about…" — both read as challenges.

## When rules conflict
- **Respect beats urgency.** A battlecard that mocks the builder loses the deal, even when the failure modes are real.
- **Mechanics beat fear.** A named mechanism beats a scary outcome every time.
- **Honesty beats persuasion.** If DIY genuinely wins for this buyer, say so — a rep who tells a champion "stay on your prompt for now" earns the next conversation.
- **Specific beats sweeping.** "The prompt breaks when two people edit the source doc" beats "DIY doesn't scale."
