# Sales Battlecard: [Our Product] vs. Internal DIY AI ([DIY Stack])

**Source:** [Call note / workflow description — link or file]
**DIY stack:** [Named tools — ChatGPT Project / Claude / Zapier / n8n / custom script]
**Builder:** [Role, and whether they're the champion or a bystander]
**Target buyer:** [Role and segment — from `context/our-product.md`]
**DIY-wins threshold:** [From `context/our-product.md` — the specific number below which they should keep the prototype]

> **Rules before you fill this in:**
> - **The first mention of the DIY workflow is a genuine compliment.** The builder is probably on the call.
> - **Every failure mode names a mechanism and a trigger.** No "at scale." No fear claims.
> - **The DIY-wins rule is required**, with a threshold and a script the rep can say verbatim.
> - **No invented numbers.** Dollar figures get `[ESTIMATE: basis]`.

---

## Snapshot
- **What they built:** [1-line summary of the prompt/automation setup]
- **Who owns it:** [Role maintaining it today]
- **Core buyer belief:** [Why they think buying software is unnecessary right now — in their words if possible]
- **Run volume & sources:** [How often it runs, how many source docs/systems it touches]

## Where DIY legitimately wins (say this out loud)
- **[Win 1]:** [Why it was smart for prototyping or low volume — quote the buyer if possible]
- **[Win 2]:** [Zero procurement delay / zero license spend / built by the person who understands the workflow best]
- **Disqualify if:** [Volume/risk threshold where they should keep the DIY build — from `context/our-product.md`]
  - *Rep script:* "[Verbatim line, e.g., 'You're under the threshold — stay on your prompt and come back when you hit X.']"

## Where DIY breaks down at scale (Day 30–90)

Each failure mode names the mechanism, the trigger, and the classification. No "at scale."

| Failure mode | Mechanism — what actually breaks | Trigger — when it happens | Class | Risk owner |
|---|---|---|---|---|
| **Source & prompt drift** | [e.g., The prompt has no way to detect a source-doc change, so stale answers go out undetected] | [e.g., When a policy or pricing doc is updated] | Mechanism / Call-note / `[HYPOTHESIS]` | [Who gets blamed] |
| **Governance & sign-off** | [e.g., No citation trail means the buyer can't prove where an answer came from] | [e.g., When an enterprise prospect asks for the source] | [Class] | [Owner] |
| **Silent failures & bus factor** | [e.g., A broken Zapier step fails silently; nobody notices until an export is wrong] | [e.g., When the builder is OOO or leaves] | [Class] | [Owner] |

**Table rules:**
- **No row without a mechanism and a trigger.** If you can't name both, it's a `[HYPOTHESIS]` — label it or cut it.
- **The mechanism test:** could you explain *why* it breaks to a skeptical engineer, using only the workflow? If not, it's a hypothesis.
- **Every row names a risk owner** — who gets blamed if the output is wrong.

## Diagnostic discovery questions (ask neutrally)
Each question invites the buyer to inspect their own upkeep burden. Neutral, one requirement each, no condescension.

1. **"[Question about how updated source docs get synced into the prompt]"**
   - *Listen for:* Manual copy-pasting into project files every few weeks.
   - *If they don't have a process:* [Move on — don't force it]
2. **"[Question about verifying where a specific answer came from before sending externally]"**
   - *Listen for:* Someone manually double-checking every row anyway.
   - *If they don't verify:* [Note it — that's the governance gap]
3. **"[Question about what happens when the person who built the flow is out for two weeks]"**
   - *Listen for:* Only one person knows how the prompts or webhooks are wired.
4. **"[Question about volume growth over the next two quarters]"**
   - *Listen for:* Upcoming hiring, enterprise deals, or audit deadlines.

**Question rules:**
- **No leading questions.** "Don't you worry about scale?" is leading; "How many runs a month before this gets hard to maintain?" isn't.
- **No condescension.** Scan for "have you considered…" and "did you think about…" — both read as challenges to the builder.
- **The bad version to avoid:** "Have you thought about what happens when it breaks?"

## Objection handlers (Validate → Shift to Day 90 → Proof)

### Objection 1: "We already built this in ChatGPT / Claude in an afternoon."
- **Talk track:** [3–4 conversational sentences. Validate the prototype genuinely → shift to what changes after it works → proof with a mechanism, customer outcome, or side-by-side result. No "yes, but."]
- **Validate:** [The specific thing the prototype got right]
- **Shift to Day 90:** [What gets harder after the prototype works]
- **Proof:** [Mechanism / customer outcome / side-by-side — not a reassurance]

### Objection 2: "Our ops engineer wired it up in Zapier / n8n for $20/month."
- **Talk track:** [3–4 conversational sentences]
- **Validate:** [The engineer's work was a reasonable v1]
- **Shift to Day 90:** [What the $20/month doesn't cover — maintenance, error handling, the bus factor]
- **Proof:** [Mechanism / customer outcome / side-by-side]

**Handler rules:**
- **No "yes, but" openings.** "Yes, but" signals the validation was fake.
- **Proof must be a mechanism, a customer outcome, or a side-by-side result** — not "we're more reliable."
- **Under 4 sentences.** A rep can't deliver five under pressure.

## The side-by-side offer
- **The offer:** "[Specific enough to accept — e.g., 'Send us the questionnaire that took the longest last quarter and we'll run it through both.']"
- **The edge case to ask for:** [The buyer's messiest real file — not a hypothetical]
- **What the comparison will show:** [The mechanism difference, stated in advance]
- **What happens if DIY wins the comparison:** [Say it — this is where credibility is earned]

## What this battlecard does not do
- **It doesn't mock the build.** The builder is often the champion.
- **It doesn't claim DIY is broken.** DIY works for v1; the argument is about the last 20%.
- **It doesn't invent failure modes.** Every row is a mechanism, a call note, or a labeled `[HYPOTHESIS]`.
- **It doesn't hide where DIY wins.** The disqualification rule is required, not optional.
