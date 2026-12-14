# Day-1 Prototype vs. Day-90 Production Reality

**Source:** [Call note / workflow description — link or file]
**DIY stack:** [Named tools]
**Target buyer:** [Role and segment]
**Prepared for:** [VP / CFO / champion — say which, because the register differs]
**Pricing used:** [From `context/our-product.md` — with effective-through date]

> **Rules before you fill this in:**
> - **Every dollar figure is tagged `[ESTIMATE: basis]`** unless it's in the call note. An untagged dollar figure is an invented number.
> - **Include what DIY costs today.** A table that shows only our subscription cost and our benefits is one-sided and will be dismissed.
> - **Keep the software column honest.** Include what the software doesn't do, or the table fails the same test as a one-sided comparison.
> - **No fear framing.** This is a TCO comparison, not a scare sheet.
> - **Name the risk owner on each row** — who gets blamed if the output is wrong.

---

## Side-by-side comparison

| Operational layer | Internal DIY ([DIY stack]) | [Our Product] | Risk owner (DIY) | Cost basis |
|---|---|---|---|---|
| **Day-1 build cost** | [Low cash / few hours of builder time] | [Subscription price + setup window] | [Builder] | [Call note / `[ESTIMATE: basis]`] |
| **Keeping knowledge current** | [Manual re-uploads & prompt edits — `[ESTIMATE: X hrs/mo]`] | [Built-in sync / versioning] | [Builder] | [`[ESTIMATE: basis]`] |
| **Review & audit trail** | [Ad-hoc Slack/spreadsheet checks] | [Built-in citations & approval log] | [Builder / manager] | [Call note / `[VERIFY]`] |
| **Ongoing maintenance owner** | [Internal builder — `[ESTIMATE: X hrs/mo]`] | [Vendor-maintained] | [Builder] | [`[ESTIMATE: basis]`] |
| **Failure mode when wrong** | [Silent wrong output sent externally] | [Low-confidence flag + required sign-off] | [Who gets blamed — name the role] | [Mechanism / call note] |
| **What DIY does better** | [e.g., Zero procurement delay, built by the person who understands the workflow] | [What the software doesn't do as well] | — | [Call note / honest assessment] |

**Row rules:**
- **The last row is required.** A TCO table with no row where DIY wins is one-sided — same test as a competitor comparison with no competitor-winning row.
- **Every row names a risk owner** on the DIY side. A failure mode with no owner has no consequence, and a CFO will notice.
- **Every dollar figure has a basis.** `[ESTIMATE: 10 hrs/mo × $95/hr, unconfirmed]` — not a bare `[ESTIMATE]`.

## The maintenance burden, itemized

What the buyer actually spends to keep the prototype running. This is the half of the comparison that's usually omitted.

| Maintenance task | Frequency | Hours per month | Who does it | What happens when it's skipped |
|---|---|---|---|---|
| [e.g., Re-uploading updated source docs] | [Monthly] | [X hrs] | [Role] | [Stale answers go out] |
| [e.g., Fixing broken webhook steps] | [Ad hoc] | [X hrs] | [Role] | [Exports fail silently] |
| [e.g., Manually double-checking answers] | [Per run] | [X hrs] | [Role] | [The automation isn't saving what it looks like it saves] |
| **Total** | | **[X hrs/mo — `[ESTIMATE: basis]`]** | | |

- **The manual double-check is the one buyers undercount.** If someone still verifies every answer, the automation is a drafting tool, not an automation — and the hours are still being spent.
- **The bus factor is the row a CFO notices.** If one person does every task in this table, the cost of them leaving is the whole table.

## Year-1 cost comparison

| Cost line | DIY | [Our Product] | Source |
|---|---|---|---|
| Cash cost | [$20/mo in tooling — call note] | [$X/year subscription] | [Call note / price list] |
| Builder/maintenance time | [X hrs/mo × loaded rate = $Y/year — `[ESTIMATE: basis]`] | [Setup hours + admin time — `[ESTIMATE: basis]`] | [`[ESTIMATE]`] |
| Implementation / setup | [Already built — but count the build hours] | [Setup window + buyer-side effort] | [Call note / product context] |
| **Year-1 total** | **[$Z]** | **[$W]** | |

- **The DIY cash cost is tiny and that's true.** Don't hide it. The argument isn't that DIY is expensive in cash — it's that it's expensive in time, risk, and bus factor.
- **Count the build hours** in the DIY column. "We already built it" doesn't mean it was free.
- **Include our setup cost** in ours. Implementation is almost never zero, even when onboarding is self-serve.

## What this table does not claim
- **It doesn't claim DIY is expensive in cash.** It's not — that's why it was a reasonable first choice.
- **It doesn't claim DIY fails.** It claims the last 20% costs more than it looks like at Day 1.
- **It doesn't invent numbers.** Every dollar figure is a call note or an `[ESTIMATE: basis]`.
- **It doesn't hide where DIY wins.** The final comparison row and the DIY-wins rule in the battlecard are required.

## Open items
- `[CONFIRM: actual hours/month the builder spends on maintenance]`
- `[CONFIRM: loaded hourly rate for the builder's role]`
- `[VERIFY: current subscription price and effective date]`
- `[CONFIRM: who is the risk owner if an output is wrong — the builder, a manager, or nobody?]`
