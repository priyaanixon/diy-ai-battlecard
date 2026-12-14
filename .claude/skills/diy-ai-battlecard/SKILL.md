---
name: diy-ai-battlecard
description: Build a sales battlecard and Day-90 maintenance breakdown against buyers using internal ChatGPT, Claude, or Zapier/n8n DIY workarounds.
---

# DIY AI Battlecard

## Step 1: Load product context and map the DIY stack
1. Read `context/our-product.md` and `context/diy-guardrails.md` if available. If either is missing, proceed but flag it in the credibility check.
2. Read the user's call note or DIY workflow description.
   - **Ask up to 2 short questions first if:** the input doesn't name the tools the prospect stitched together (ChatGPT Project, Claude, Zapier, n8n, custom script), or doesn't say who maintains it.
   - **Do not ask** if the input is sufficient — make a reasonable call and note it.
3. Extract and record before building:
   - **The DIY stack:** named tools, how they connect, and what each one does.
   - **The builder:** who built it, what their role is, and whether they're the champion or a bystander.
   - **The prototype win:** what it already handles well, in the buyer's own words where possible. This goes first in the battlecard — never skip it.
   - **The run volume and sources:** how often it runs, and how many source docs or systems it touches.
   - **The failure modes** between Day 30 and Day 90 — each grounded in a named mechanism (stale knowledge, no citation trail, broken webhooks, role permissions, error handling).
   - **Who owns the risk** if an output is wrong — the builder, a manager, or nobody.
4. **Classify each failure mode before writing it up:**
   - **Mechanism** — a concrete workflow fact, e.g., "the prompt has no way to detect a source doc change."
   - **Call-note evidence** — the buyer or builder described it happening.
   - **`[HYPOTHESIS]`** — reasoned but not evidenced. Never present a hypothesis as a mechanism.
5. **State the DIY-wins threshold** — the specific team size, run volume, source count, or approver count below which the buyer should keep their prototype. This is required, not optional.

## Step 2: Build the 2 deliverables
Apply `context/diy-guardrails.md` and the repo's global rules — especially *never mock the DIY prototype*, *no fear-mongering or fake stats*, and *state when DIY wins*.

### 2a. DIY AI sales battlecard (`templates/diy-battlecard.md`)
- **Where DIY wins first** — the prototype win, stated fairly. A battlecard that opens with failure gets ignored by the builder.
- **Where it breaks between Day 30 and Day 90** — each with the named mechanism and when it triggers. No "at scale."
- **4 neutral diagnostic questions** — each invites the buyer to inspect their own upkeep burden. Never condescending; never leading.
  - *Bad:* "Have you thought about what happens when it breaks?"
  - *Good:* "When the source doc changes, how do you find out the answer is stale?"
- **2 conversational objection handlers** — Validate → Shift to Day 90 → Proof, in under 4 sentences.
  - **Validate** the prototype ("that's a reasonable way to start").
  - **Shift** to what changes at Day 90 ("the part that gets harder is…").
  - **Proof** with a mechanism or a customer outcome — not a reassurance.
- **The DIY-wins rule** — stated plainly, with the threshold. "If you're under X runs a month with one source and one owner, stay on your prompt."

### 2b. Day-1 prototype vs. Day-90 production breakdown (`templates/day-90-tco.md`)
- **Side-by-side table** reps can share with a VP or CFO: what DIY does at Day 1, what it costs to maintain by Day 90, and what the software version looks like on the same row.
- **Every dollar figure tagged `[ESTIMATE: basis]`** unless it's in the call note.
- **The maintenance burden is itemized** — hours per month, who does them, what happens when they don't.
- **The risk owner is named** on each row — who gets blamed if the output is wrong.
- **No fear framing.** The table is a TCO comparison, not a scare sheet.

## Step 3: Output
- **In Claude web / Projects:** Return both deliverables plus the credibility check in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[slug]/`:
  - `00-readiness-check.md` (the Step 4 check, written to file)
  - `01-diy-battlecard.md`
  - `02-day-90-tco.md`

## Step 4: Credibility check
Before finishing, verify and record:
- **Prototype win present:** quote the line that names what DIY already handles well. If it's missing or backhanded, the battlecard fails.
- **Failure-mode grounding:** count Mechanism, Call-note, and `[HYPOTHESIS]` items. Any `[HYPOTHESIS]` presented as a mechanism is a credibility failure — quote and fix it.
- **Trigger specificity:** scan for "at scale," "over time," "eventually." Quote any and replace with a specific trigger (source count, run volume, approver count, version change).
- **Condescension scan:** quote every discovery question. Does any read as "have you thought about…" or imply the builder was naive? Rewrite.
- **Objection handler format:** each follows Validate → Shift to Day 90 → Proof in under 4 sentences. Count and flag any that don't.
- **DIY-wins rule:** present, with a specific threshold. Quote it. If it says "it depends," it isn't a rule.
- **Estimate tags:** count `[ESTIMATE]` items and confirm each has a basis.
- **The 2 AE tips:**
  1. **Best moment to offer a side-by-side test** on the prospect's hardest edge case — and which edge case.
  2. **One signal that means the deal should be disqualified for now** — specific enough that a rep can act on it.

## Rules
- **Never mock the DIY prototype.** The builder is probably on the call, and they're often the champion.
- **No fear-mongering or fake stats.** Failure modes come from call notes and workflow mechanics. Dollar figures get `[ESTIMATE: basis]`.
- **State when DIY wins.** Every battlecard includes a rule with a threshold — not a hedge.
- **Flag, don't fill.** When a mechanism or a number is unknown, tag it — don't invent it.
