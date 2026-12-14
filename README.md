# DIY AI Battlecard (Claude)

Turn buyer objections like *"our ops person built a ChatGPT Project / Zapier / n8n flow for this"* into a candid 1-page sales battlecard and a Day-90 hidden-cost breakdown.

## What you get
- **DIY AI sales battlecard** — the prototype win stated first, failure modes grounded in mechanisms with named triggers and risk owners, four neutral diagnostic questions, two Validate → Shift → Proof objection handlers, and a required DIY-wins rule with a threshold.
- **Day-1 vs. Day-90 breakdown** — a VP/CFO-facing TCO table with a maintenance-burden itemization, a risk-owner column, `[ESTIMATE: basis]` tags on every dollar figure, and a required row where DIY wins.
- **A readiness check** — prototype-win presence, mechanism-vs-hypothesis counts, condescension scan, trigger specificity, and two AE tips, saved as `00-readiness-check.md`.
- **Respectful disqualification** — every battlecard states the specific threshold below which the buyer should keep their prototype, with a script the rep can say verbatim.

## What this showcases (Product Marketing)
- **Modern competitive framing:** Treats internal LLM prompts and no-code automations as the real #1 competitor instead of pretending only SaaS rivals exist.
- **Respectful disqualification:** Admits when a weekend prompt is genuinely good enough so reps earn credibility with technical buyers — and gives them the exact words to say it.
- **Production-gap math:** Separates fun weekend prototyping from Day-90 reality (stale source docs, silent hallucinations, permissions, audit trails, and bus-factor maintenance) — with the failure mode grounded in a mechanism, not a fear claim.
- **The builder is the champion:** Every asset is written for the person who built the prototype, not at them. The battlecard opens with what their build got right.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/our-product.md` and `context/diy-guardrails.md` (templates included).
- **A call note that names the DIY stack and the builder.** Without them, the battlecard can't ground its failure modes.

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `DIY AI Battlecard`.
2. Open `.claude/skills/diy-ai-battlecard/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/our-product.md`
   - `context/diy-guardrails.md`
   - Both files inside `.claude/skills/diy-ai-battlecard/templates/`
4. Start a chat in that project and paste a sales call note describing the prospect's DIY stack (or test with `inputs/example-diy-objection.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and both templates into a normal chat along with your call notes — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/diy-ai-battlecard.git
   cd diy-ai-battlecard
