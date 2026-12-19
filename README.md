# Hormozify

**Paste any business link. Get it rebuilt with Alex Hormozi's $100M playbook.**

Hormozify is a free, open-source skill for [Claude](https://claude.ai). Give it a website, a landing page or an app store link, and it reads the business and hands back a better version of it, using the frameworks from *$100M Offers*, *$100M Leads* and *$100M Money Models*.

| Mode | Just say | You get |
|---|---|---|
| **Hormozify** | `hormozify acme.com` (or just paste a link) | The business rebuilt: a stronger offer with a name, guarantee and price, the homepage rewritten, a lead magnet, a money model (front-end offer, upsell, downsell, subscription), ad hooks, a before/after table and a step-by-step rollout |
| **Audit** | `full audit of acme.com`, `rate the offer`, `score the guarantee` | A professional report you can hand to a client, scored against all three books, one book or one section, with the main bottleneck and an action plan |
| **Coach** | `coach me on my business` | Live coaching in Hormozi's style, one question at a time |

Works for any kind of business: local services, agencies, gyms, coaching and courses, SaaS, online shops, creators, restaurants, marketplaces and App Store or Google Play apps. Reports are saved as a document plus a print-ready web page you can turn into a PDF.

---

## Install (about 2 minutes)

### Option 1: Claude app or claude.ai (no coding)

1. **Download** [`hormozify.skill`](https://github.com/ElectricGamer61/hormozify/releases/latest/download/hormozify.skill).
2. Open the **Claude app** (or claude.ai), drag the file into a chat, and click **Save skill**. If you don't see that button, upload it under **Settings**, in the **Skills** section.
3. Make sure Claude can use the web (web search or fetch turned on), so it can read the links you give it.
4. Start a new chat and type:

```
hormozify https://example.com
```

### Option 2: Claude Code (terminal)

**Windows (PowerShell):**

```powershell
git clone https://github.com/ElectricGamer61/hormozify.git
Copy-Item -Recurse -Force hormozify\hormozify "$env:USERPROFILE\.claude\skills\"
```

**macOS / Linux:**

```bash
git clone https://github.com/ElectricGamer61/hormozify.git
mkdir -p ~/.claude/skills && cp -R hormozify/hormozify ~/.claude/skills/
```

Then start Claude Code and type `/hormozify https://example.com`. More detail and troubleshooting: [INSTALL.md](INSTALL.md).

### Make the reports yours

Open [`BRAND.md`](hormozify/BRAND.md) in the installed skill folder and fill in your name or company, contact details and brand color. Every report uses them on the cover.

---

## What a rebuild looks like

Point it at a link and it will:

1. **Read the business**: what it sells, to whom, at what price, with what proof, and how it makes money.
2. **Score the "before"** against each book (Offers, Leads, Money Models) and name the one thing holding it back.
3. **Rebuild it**: the target customer, a named offer with a value stack, guarantee and price, the page rewritten section by section, a lead magnet, the full money model, and a leads plan with 10 ad hooks.
4. **Show before and after** side by side, quoting the real site.
5. **Plan the rollout**, smallest change first, with the number to watch for each step.

It never invents testimonials, reviews or results. Missing proof is marked `[Collect: ...]` so you know what to gather. Prices, guarantees and anything that needs new work are flagged as decisions for the business owner.

---

## Audit mode (client-ready reports)

Besides live coaching, the skill can audit a business against all three books and write a professional report you can hand to a client. It reads the site (and any ads or numbers you give it), scores it against all three books (or just one book, or one section) with a fixed rubric, finds the constraint, and gives a prioritized action plan with ready-to-use rewrites. Reports are saved as Markdown plus a print-ready HTML file (PDF optional).

Every audit works from just a URL. Ads, funnel numbers and sales info make it sharper.

| Ask for | What you get |
|---|---|
| `run a full audit on acme.com` | All three books, a score per book plus an overall score, the constraint, and the full action plan |
| `Offers audit of acme.com` / `rate the offer` | **$100M Offers**: market, Value Equation, scarcity, urgency, bonuses, guarantee, naming, pricing |
| `Leads audit of acme.com` / `rate their lead gen` | **$100M Leads**: proof, website conversion, lead magnet, ads, channels, sales process |
| `Money Models audit of acme.com` / `rate the upsells` | **$100M Money Models**: attraction, upsell, downsell and continuity offers, retention, unit economics |
| `rate the offer and the leads separately` | Two book audits in one report, each scored on its own |
| `rate the guarantee` / `score the lead magnet` / `how good is the proof` | One section in depth: check-by-check scores and a ready-to-use rebuild |
| `why aren't my client's ads working?` + ad copy and numbers | Funnel math (max allowable CPL and CAC), the first broken stage, and the fix |
| `their ads work, what's the constraint?` | Constraint gates: market, offer, economics, capacity, conversion, volume |
| `quick snapshot of acme.com for a prospect` | A one-page teardown: score, constraint, top 3 fixes |

Fill in [`BRAND.md`](hormozify/BRAND.md) once with your agency name, contact, accent color and whether to cite the books. Audit files: [`AUDIT.md`](hormozify/AUDIT.md) (procedure), [`AUDIT-RUBRICS.md`](hormozify/AUDIT-RUBRICS.md) (scoring checks), [`AUDIT-REPORT.md`](hormozify/AUDIT-REPORT.md) (report format), [`assets/report-template.html`](hormozify/assets/report-template.html) (layout).

---

## How it coaches you

It places you in one of four stages and runs the matching playbook - never giving a profitable-business answer to someone with no business yet:

| Stage | You are… | It focuses on… |
|---|---|---|
| **0** | No business / no revenue yet | Getting your first 5 customers (Core Four, free offers, warm outreach) |
| **1** | Have an offer, shaky revenue | Building a **Grand Slam Offer** - pricing, guarantees, naming |
| **2** | Running & profitable | The full **diagnostic loop** → money model (most callers land here) |
| **3** | Profitable but plateaued | **More** - volume, the real constraint, parallel machines |

Underneath every stage runs the same loop:

1. **Distrust the stated problem** - it's a symptom, pull the thread to the real constraint
2. **Call the shot** - say the hypothesis out loud
3. **Prove it with math** - CAC, LTV, margin, 30-day cash, payback, in round numbers, live
4. **Smallest change first** - the cheapest high-leverage move, as "thing one, thing two, thing three"
5. **Close with "what's stopping you?"**

It carries the benchmarks in its head - LTGP:CAC ≥ 3:1, recover CAC in 30 days, <2%/month churn, 60-second speed-to-lead - so it knows instantly when a number is fixable, not fine.

---

## What makes it different

Most "AI business advice" is a generic wall of bullet points. This skill holds a method:

- **One question at a time.** The back-and-forth *is* the coaching - each answer sharpens the next question.
- **Numbers before advice.** For anyone with revenue, the math finds the real constraint instead of the stated one.
- **Stage-matched.** A router prevents the #1 failure mode: scaling advice for someone with zero customers.
- **In voice.** Short sentences. Round numbers. Blunt but warm. Conversational - never a "Summary" report.
- **Honest guardrails.** No earnings promises, no legal/tax/investment advice, stays in lane, and never pretends to literally *be* Alex Hormozi.

---

## What's inside (the skill's brain)

| File | What it does |
|---|---|
| [`SKILL.md`](hormozify/SKILL.md) | Picks the mode (Hormozify, Audit, Coach), then runs coaching |
| [`HORMOZIFY.md`](hormozify/HORMOZIFY.md) | Rebuild a business from its URL: offer, page, lead magnet, money model, leads plan |
| [`BUSINESS-TYPES.md`](hormozify/BUSINESS-TYPES.md) | How the books apply to apps, SaaS, e-commerce, local services, agencies, coaching and more |
| [`AUDIT.md`](hormozify/AUDIT.md) / [`AUDIT-RUBRICS.md`](hormozify/AUDIT-RUBRICS.md) / [`AUDIT-REPORT.md`](hormozify/AUDIT-REPORT.md) | Audit procedure, scoring checks per book and section, report format |
| [`BRAND.md`](hormozify/BRAND.md) / [`assets/report-template.html`](hormozify/assets/report-template.html) | Your agency details and the print-ready report layout |
| [`FLOW-0-router.md`](hormozify/FLOW-0-router.md) | Triage + adaptive intake (always read first) |
| [`FLOW-1`–`FLOW-4`](hormozify/) | One runnable playbook per stage |
| [`VOICE.md`](hormozify/VOICE.md) | The fidelity layer - phrase bank, voice laws, worked transcripts |
| [`BENCHMARKS.md`](hormozify/BENCHMARKS.md) | What "good" looks like, missing-data handling, guardrails |
| [`COACHING-FRAMEWORK.md`](hormozify/COACHING-FRAMEWORK.md) | The 8-step loop + mental-model library |
| [`REF-leads / offers / money-models`](hormozify/) | Deep extractions of the $100M books' mechanics |

It uses **progressive disclosure** - Claude only loads the file for the stage you're in, so it stays fast.

---

## Usage examples

```
coach me - I run a mobile dog grooming business, about $600K/year but I can't hire groomers that stick
```

```
help with my offer, nobody's buying
```

```
I want to start a podcast editing business but I've never had a client
```

```
I'm profitable but stuck. how do I scale?
```

---

## Disclaimer

This is an **independent, fan-made project** built on the publicly published frameworks from Alex Hormozi's `$100M Offers`, `$100M Leads`, and `$100M Money Models`. It is **not affiliated with, endorsed by, or created by Alex Hormozi or Acquisition.com**, and it does not claim to be him. It applies his frameworks for educational use; rebuilds and audits are recommendations, not guarantees.

Results vary - most people do nothing with good advice. Nothing here is an earnings claim, or legal, tax, financial, or investment advice. Run big financial moves by a professional.

---

## Updating

**Claude app:** download the latest [`hormozify.skill`](https://github.com/ElectricGamer61/hormozify/releases/latest/download/hormozify.skill) and click **Save skill** again.

**Claude Code:** in your clone, run `git pull`, then copy the `hormozify` folder into your skills folder again (same command as the install).

---

## License and credits

MIT, see [LICENSE](LICENSE). Use it, fork it, improve it. Pull requests welcome.

- **Hormozify and Audit modes:** [ElectricGamer61](https://github.com/ElectricGamer61)
- **Coach mode and the original book notes:** [Alex Hormozi Coach](https://github.com/Mahanaicoach/alex-hormozi-coach) by [Mahan AI](https://instagram.com/mahanaicoach)
