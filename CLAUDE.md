# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and credibility.

## Respect the builder
- **Never mock the DIY prototype.** The champion or engineer on the call probably built it. Validate that it worked for v1, then shift focus to what happens at scale or when the builder goes on leave.
- **Treat the prototype as evidence of demand, not naivety.** A team that built a working automation has already proven they care about the problem — that's a better buying signal than a team that hasn't.
- **Name what the prototype got right** before naming what breaks. A battlecard that opens with "this will fail" gets ignored by the person who built it.
- **The builder is often the champion.** The person who wrote the prompt is the person who will advocate for the software — or block it. Write for them, not at them.

## Failure modes grounded in mechanics
- **No fear-mongering or fake stats.** Base failure modes strictly on provided call notes and concrete workflow mechanics: source drift, permissions, audit logs, edge cases.
- **Mark unverified dollar figures `[ESTIMATE]`** — with the basis, e.g., `[ESTIMATE: 10 hrs/mo × $95/hr, unconfirmed]`.
- **Name the mechanism, not the outcome.** "Source drift will break this" is a fear claim. "When the source doc changes, the prompt has no way to detect it, so the output keeps the old answer" is a mechanism.
- **Every failure mode names when it happens.** "At scale" isn't a trigger — "when more than one person edits the source, or the doc is versioned" is.
- **No failure mode without a call note or a mechanics argument.** If neither exists, it's a `[HYPOTHESIS]`, not a finding.

## State when DIY wins
- **Every battlecard must include a clear rule on when the buyer should keep their prompt/automation and not buy software yet.**
- **The rule should be actionable**, not a hedge — e.g., "If you have one source doc, one owner, and under 20 runs a month, stay on your prompt." A rule that says "it depends" is not a rule.
- **Name the threshold, not the vibe.** Team size, run volume, number of sources, number of approvers — the specific number where DIY stops working.
- **DIY winning is a valid outcome.** A battlecard that never concludes "don't buy yet" isn't a battlecard — it's a pitch.

## Accuracy
- **No invented call notes.** Use only what's in the provided input.
- **No invented competitor or pricing facts.** Mark missing facts `[VERIFY: specific fact]`.
- **Preserve hedges.** "The champion said it mostly works" stays that — not "the champion said it works."
- **Distinguish the prototype from the product.** What the champion built is not the same as what the buyer would be replacing with software; say which one a failure mode applies to.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/diy-ai-battlecard/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save `01-diy-battlecard.md` and `02-day-90-tco.md` inside `outputs/YYYY-MM-DD-[slug]/`.
- **Always include the readiness check** when the skill defines one — saved as `00-readiness-check.md` in Code/Cowork, or a final section in chat.

## When rules conflict
- **Respect beats urgency.** A battlecard that mocks the builder loses the deal, even if the failure modes are real.
- **Mechanics beat fear.** A named mechanism beats a scary outcome every time.
- **Honesty beats persuasion.** If DIY genuinely wins for this buyer, say so — a rep who tells a champion "stay on your prompt for now" earns the next conversation.
- **Specific beats sweeping.** "The prompt breaks when two people edit the source doc" beats "DIY doesn't scale."
