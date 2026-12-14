# Sales Call Note: DIY AI Objection (B2B SaaS, 140 Employees)

**Source type:** Sales call note
**Call date:** [YYYY-MM-DD]
**Prospect:** B2B SaaS, 140 employees
**Roles on call:** RevOps Manager (built the workaround — the builder) + VP of Sales (sponsor)
**DIY stack:** Shared Claude Project + 6 old security questionnaire spreadsheets + Zapier webhook posting CSV links into Slack
**Reported DIY cost:** "basically nothing" — `[CONFIRM: actual Zapier/tooling spend, if any]`
**Stated software price in objection:** $6,000/year
**Entity profile:** [Provided / `[VERIFY: no product context supplied — facts below used as source]`]

> **Fidelity note:** the verbatim objection and the friction details are preserved exactly as noted. Extraction, tags, and interpretation are in the sections after them.

---

## 1. Verbatim objection (RevOps Manager)
> "Honestly, I got 80% of the way there in one Saturday using a Claude Project and Zapier. Hard to justify paying $6,000 a year when our current setup costs basically nothing."

**Extraction:**
- **The builder is the objector.** The RevOps Manager built the workaround and is the one resisting the purchase. He is also the champion — the person the battlecard has to win over, not argue with.
- **The timeline is specific:** "one Saturday." The prototype win is real and fast, and the battlecard must acknowledge it.
- **The 80% claim is the buyer's own framing.** Don't argue it's 60% — accept the 80% and talk about the last 20%.
- **The cost comparison is cash-only.** "Basically nothing" is true for cash and silent on maintenance time. That's the gap the Day-90 TCO fills — without claiming the cash cost is high.
- **The price is stated:** $6,000/year, and the buyer is comparing it to near-zero. That's the objection to answer.

## 2. Prototype win (what the DIY setup actually does well)
- **Fast to build:** one Saturday, by the person who understands the workflow.
- **Zero procurement:** no legal, no security review, no vendor onboarding.
- **Covers the common case:** 6 past spreadsheets loaded, and 80% of the answers come out usable.
- **Cheap in cash:** "basically nothing."
- **This section goes first in the battlecard.** The builder is on the call; the first mention of his work is a genuine compliment.

## 3. Hidden friction (mentioned later in the call)

Each item is now classified as a failure mode with its mechanism and trigger.

| Friction | Mechanism — what actually breaks | Trigger — when it happens | Class | Risk owner |
|---|---|---|---|---|
| **Stale source docs** | Two of the six uploaded spreadsheets still list a 365-day data retention window instead of 90 days. The prompt has no way to detect that the source is outdated, so it keeps producing the old answer. | When the retention policy changed — and any time a source doc is updated | Call-note evidence | [RevOps Manager / Security Lead — `[CONFIRM]`] |
| **No citation trail** | The output doesn't link back to the approved policy doc, so the Security Lead has to check every CSV line by line. | Every export — 3 hours per batch | Call-note evidence | Security Lead |
| **Bus factor of one** | Only the RevOps Manager has edit access to the Zapier flow and prompt instructions. | When he's OOO, leaves, or is pulled onto another project | Call-note evidence | [Nobody named — `[CONFIRM: who covers for him?]`] |

**Notes on the friction:**
- **Every item is call-note evidence, not a hypothesis.** The buyer described each one happening. That makes them usable in the battlecard without hedging.
- **The stale-doc issue is the strongest mechanism** — it's a concrete example of source drift that already happened, with a specific number (365 vs. 90 days). That's the one to lead with.
- **The 3-hour Security Lead check is the hidden cost in the "basically nothing" claim.** Three hours per batch is not nothing, and it's the number the Day-90 TCO needs.
- **The bus factor has no named risk owner.** That's itself a finding — `[CONFIRM: who covers for him?]` The answer "nobody" is the most important thing the battlecard can surface.

## 4. What this input gives the battlecard

| Battlecard section | What the input supplies | What it lacks |
|---|---|---|
| **Prototype win** | Fast build, zero procurement, 80% coverage, cheap cash | A direct quote to use verbatim — the objection itself works |
| **Failure modes** | Three concrete, call-note-evidenced mechanisms | The dollar cost of the Security Lead's 3 hours — `[ESTIMATE: basis]` needed |
| **Diagnostic questions** | The three friction points each map to a question | Volume/run data — not in the note, `[CONFIRM]` |
| **Objection handlers** | The exact objection, verbatim, with the $6,000 comparison | A customer outcome to use as proof — `[PROOF NEEDED]` |
| **DIY-wins threshold** | Run volume not stated | The threshold input — `[CONFIRM: runs per month]` |

**The single biggest gap:** the note doesn't state how often the workflow runs. Without that, the DIY-wins threshold can't be applied, and the disqualification rule can't be stated. `[CONFIRM: how many questionnaires per month?]`

## 5. Diagnostic question mapping

The three friction points map to three of the four battlecard questions. The fourth (volume) has no input and must be asked on the next call.

1. **On stale sources:** "When a policy doc changes — say the retention window — how does the Claude Project find out?" → *Listen for:* manual re-upload, or "I don't know."
2. **On the citation trail:** "When the Security Lead checks the CSV, what is she checking it against?" → *Listen for:* "the approved policy doc" — which is the citation the tool should be providing.
3. **On the bus factor:** "If you were out for two weeks, who would fix the Zapier flow if it broke?" → *Listen for:* "nobody" or a name that isn't on the call.
4. **On volume:** `[ASK ON NEXT CALL]` — not in the note.

## 6. Flags for the skill

- **`[FLAG: the builder is the objector]`** — the RevOps Manager built it and is resisting. The battlecard is written for him, not at him. Open with the prototype win.
- **`[FLAG: 80% is the buyer's number]`** — accept it. The argument is about the last 20%, not about re-grading his work.
- **`[FLAG: "basically nothing" is true for cash]`** — don't claim DIY is expensive in cash. The hidden cost is 3 hours per batch of Security Lead time, plus the stale-doc risk.
- **`[FLAG: stale docs are a live example, not a hypothetical]`** — 365 vs. 90 days is a real, specific drift. Lead the failure modes with it.
- **`[FLAG: no run volume]`** — the DIY-wins threshold can't be applied. `[CONFIRM: questionnaires per month]` before stating the disqualification rule.
- **`[FLAG: no risk owner for the bus factor]`** — "nobody covers for him" is the finding. Surface it; don't smooth it over.
- **`[FLAG: no proof point]`** — there's no customer outcome or metric in the note. Every proof element in the battlecard becomes `[PROOF NEEDED]`. Don't invent one.
- **`[FLAG: two roles, two registers]`** — the RevOps Manager needs to hear that his build was smart; the VP of Sales needs the bus-factor and audit-trail risk. The battlecard may need to serve both.

## 7. Entity profile gaps
Fields a full `context/our-product.md` would need that this note doesn't supply:
- Confirmed software price and what's included at $6,000/year — `[VERIFY]`
- The DIY-wins threshold inputs (run volume, number of sources, approver count)
- A customer outcome from a similar DIY-to-software switch — `[PROOF NEEDED]`
- The loaded hourly rate for the Security Lead's 3 hours — `[ESTIMATE: basis]`
