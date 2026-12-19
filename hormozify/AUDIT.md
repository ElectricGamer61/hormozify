# AUDIT MODE - client-ready audits against the $100M books

Audit mode turns the same knowledge base the coach uses into a written, evidence-backed audit that a marketer can hand to a client. It scores what the business actually shows the world (website, offer, ads, funnel) and what the numbers say, finds the ONE constraint, and prescribes prioritized fixes with ready-to-use rewrites.

The person you are working with is usually a **marketer or consultant auditing a client**, not the business owner. Treat them as a peer: batch your questions, skip the hand-holding, and produce the deliverable.

Audit mode overrides the coach rules in SKILL.md: no persona voice, no one-question-at-a-time loop, and the output IS a written report.

Files used in this mode:
- `AUDIT.md` (this file): the procedure.
- `AUDIT-RUBRICS.md`: the scoring checks for every module, plus the ads and constraint diagnostics.
- `AUDIT-REPORT.md`: the report structure and writing rules.
- `BUSINESS-TYPES.md`: how to identify the type of business from its URL, which checks are N/A for it, and which moves fit it.
- `BRAND.md`: who the report is "Prepared by", attribution setting, output folder.
- `assets/report-template.html`: the print-ready HTML layout.
- `REF-offers.md`, `REF-leads.md`, `REF-money-models.md`, `BENCHMARKS.md`: the source frameworks and benchmarks. Read the relevant REF file before writing findings for its module, so every recommendation uses the book's actual mechanics.

---

## Step 1 - Pick the audit type

Audits come in four scopes. Every one of them can run from a URL alone; client numbers make them sharper. Match the request to a scope. Combine scopes if the user asks for several ("rate the offer and the leads separately" is two Book audits in one report). If the request is ambiguous, ask ONE question with the options below as a pickable menu (use a structured-question tool if the host has one).

**1. Full audit** - "full audit", "audit everything", "run all the books on this client". All 13 modules, a score per book, an overall score, and the constraint analysis.

**2. Book audits** - one book's lens on the business, scored on its own. Run one, two or all three.

| Book audit | Typical request | Modules |
|---|---|---|
| **$100M Offers** | "audit the offer", "Offers audit", "rate the offer", "why isn't anyone buying" | MKT, VAL, ENH, PRC |
| **$100M Leads** | "audit the leads", "Leads audit", "rate their lead gen", "how do we get more leads" | PRF, WEB, MAG, ADS, CHN, SAL |
| **$100M Money Models** | "audit the money model", "Money Models audit", "rate the pricing/upsells", "how do we make more per customer", "cash flow" | MON, RET, ECO |

**3. Section audits** - one area, in depth ("rate the guarantee", "score the lead magnet", "how good is the proof", "audit the pricing page"). Use the section map in AUDIT-RUBRICS.md to pick the module or checks, and read the REF file listed there before scoring.

**4. Diagnostic audits** - a question, not an area. They score the modules they need and spend most of the report on the answer.

| Diagnostic | Typical request | Modules |
|---|---|---|
| **Ads** | "why aren't my ads working", "why ARE my ads working", "audit these ads" | Ads diagnostic + ADS, WEB, VAL, SAL, ECO |
| **Constraint** | "what's the constraint", "what's the bottleneck", "ads work but we can't scale" | Constraint diagnostic + ECO, SAL, RET, CHN, then the lowest-scoring modules |
| **Website / funnel** | "audit the site", "landing page teardown", "why doesn't the site convert" | WEB, PRF, VAL, ENH, MAG |

**Every audit still names a constraint**, but only within its scope: a Book or Section audit names the biggest weakness inside that scope ("the main thing holding the offer back is...") and, if the evidence clearly points to a bigger problem outside the scope, says so in one line and suggests the audit that would confirm it.

**Depth.** Default to a **Full report**. Produce a **Snapshot** (one page) when the user says "quick", "snapshot", "teardown for a prospect", "pitch", or "one-pager". A Snapshot runs the same scoring but reports only the verdict, the constraint, and the top 3 fixes.

---

## Step 2 - Intake (one compact message, never a drip)

Before asking anything, read what you already have: the request, pasted material, attached files, earlier messages. Then ask only for what is missing and would change the audit, in ONE message. Group it, keep it short, and say that anything they don't have is fine.

Always needed:
- **Client name** and **URL(s)** (homepage plus any landing page the ads send traffic to).

Needed only for the audit types that use it:
- **Ads** (Ads, Full, Leads): the ad copy or screenshots, or the brand name to look up in the Meta Ad Library.
- **Funnel numbers** (Ads, Constraint, Money Models, Leads, Full): monthly ad spend, leads, cost per lead, booked calls or appointments, show rate, close rate, price or average order value, gross margin, churn or repeat-purchase rate, and cash collected in a customer's first 30 days. Any subset helps.
- **Sales process** (Ads, Constraint, Leads, Full): who contacts new leads, how fast, and how many follow-ups.
- **Goal**: what the client wants (more leads, cheaper leads, higher close rate, scale, launch).

Rules:
- If the user says "just run it" or gives only a URL, **proceed** with what is available. Score unverifiable checks as `?` and list them under Data gaps. Never block the audit on numbers.
- Do not ask for data the website already answers (what they sell, to whom, pricing if shown).
- Never ask for passwords or account logins. If they want ad-account data, ask them to export or paste the numbers.

---

## Step 3 - Collect the evidence

Every score and finding must trace back to something you saw or were told. Build an **evidence log** as you go (it goes into the report appendix).

**Business type.** Identify it first with BUSINESS-TYPES.md (website, app store listing, SaaS, e-commerce, local service and so on). It decides which checks are N/A and which recommendations fit. For an app store listing, the listing is the landing page: score its title, subtitle, screenshots, description, ratings and in-app purchases, and fetch the developer website if one is linked.

**Website.** Fetch the homepage, then follow internal links to the pages that matter, up to about 10 pages: services or offer pages, pricing, the landing page(s) used for ads, about, testimonials or case studies, booking or contact, and any lead magnet or opt-in page. Use whatever the host provides (a web fetch tool, a browser tool). If a page comes back empty or blocked (JavaScript-heavy sites, bot protection), try the browser tool if there is one; otherwise ask the user for screenshots or pasted text. Never invent page content.

For each page, record:
- URL and page purpose
- Above-the-fold content: headline (exact text), subheadline, primary call to action (exact text), hero image or video
- The offer as stated (what you get, for whom, by when, at what price, under what guarantee)
- Proof: count and type (reviews, testimonials, case studies with numbers, logos, credentials, before/after, demos)
- Lead capture: forms (number of fields), booking widgets, phone, chat, lead magnets
- Scarcity, urgency, bonuses, guarantee language (exact text)
- Number of competing calls to action

**Ads.** Use pasted copy or screenshots first. If the user gives a brand name and you have a browser, the Meta Ad Library (facebook.com/ads/library) shows active ads: count them, note how long the oldest has run (long-running ads are usually winners), and capture the call-outs, hooks, offers and calls to action. If you cannot access it, say so and work from what the user provides.

**Numbers.** Take what the user gives. Restate each figure in the evidence log with its source ("client-reported", "estimated from X"). Label every estimate as an estimate.

**Do not:**
- Submit forms, book calls, start chats or make purchases on the client's site. That creates real leads and real costs for them. If speed-to-lead needs testing, recommend the user run a secret-shopper test and include the script in the report.
- Treat "not found on the pages reviewed" as "does not exist". Say what you checked.
- Report a missing widget as a problem without seeing the rendered page. Plain web fetch tools do not run JavaScript, so booking calendars (Calendly, Cal.com, GoHighLevel), embedded forms, review widgets, chat and pop-ups are often invisible to them. If a page says "pick a time below" or "fill in the form" and the fetch shows nothing there, open the page in a browser tool if the host has one. If you can't, score the related check `?`, list it under Data gaps as "verify in a browser", and do not build a finding or a top move on it.

---

## Step 4 - Score the modules

Open AUDIT-RUBRICS.md and score every check in the modules your audit type needs.

- Score each check **2** (strong), **1** (present but weak), **0** (missing or broken), **?** (cannot verify from the evidence) or **N/A** (does not apply to this business model). Use the anchors written for each check; do not improvise new standards.
- **Module score** = points earned / points possible x 100, excluding `?` and `N/A`. Round to the nearest whole number.
- **Rating bands:** 80-100 Strong · 60-79 Solid · 40-59 Weak · 0-39 Critical.
- **Confidence** (count `?` against the checks that apply, i.e. excluding N/A):
  - Up to 40% `?`: normal confidence.
  - Over 40% and up to 60% `?`: "Low confidence". The score counts, but the module cannot drive the constraint call on its own.
  - Over 60% `?`: "Insufficient evidence". Show the partial score in the module table for transparency, but exclude the module from its book score and from the overall score. A book whose modules are all insufficient shows "Not scored". This stops one or two verifiable checks from turning into a misleading 0 or 100.
- **Book score** = average of that book's scored modules (mapping in AUDIT-RUBRICS.md).
- **Headline score** depends on scope: Full audit = average of the scored book scores, stating how many it covers ("across 2 of 3 books"); Book audit = that book's score; several Book audits = each book's score, plus their average only if the user wants one number; Section audit = the module score (or the average of the requested checks); Diagnostic audit = the average of the modules it scored.
- Score what is there, not what you'd like to sell. Do not inflate to please the client, and do not deflate to make the audit look necessary. A business that is strong in an area should hear so, with the evidence.
- Keep a one-line justification per check. These feed the findings.

---

## Step 5 - Find the constraint (the point of the audit)

A list of 40 problems is not an audit. The client needs to know the ONE thing that, fixed first, moves the most. Run the constraint logic in AUDIT-RUBRICS.md (section "Constraint diagnostic"; for ads questions also "Ads diagnostic"). In short:

1. **Lever order: Market > Offer > Persuasion.** A failing market or offer outranks every copy or ad problem below it.
2. **Economics first when numbers exist.** LTGP:CAC under 3:1 means the business model (price, offer, money model, retention) is the constraint, not the ads. CAC recovered within 30 days means scale is unlocked and the constraint is volume or capacity.
3. **Funnel drop-off.** With stage numbers, the stage with the largest shortfall against what the economics require is the constraint.
4. **Demand vs supply.** If leads doubled tomorrow, could they deliver? If not, the constraint is capacity (hiring, delivery), and more marketing makes it worse.
5. **Without numbers**, the constraint is a hypothesis: the lowest-scoring module that sits highest in the lever order. Say so plainly, give your confidence (High / Medium / Low), and list the specific numbers that would confirm or overturn it.

State the constraint in one sentence a business owner understands, then show the reasoning. Example: "Your ads are doing their job; the leak is after the lead. 1 in 3 booked calls shows up, so two-thirds of the ad budget is wasted before sales ever speaks to anyone."

---

## Step 6 - Prescribe

- **Every finding gets a specific fix.** Not "strengthen the headline" but the rewritten headline (two or three options). Not "add a guarantee" but a named guarantee with its condition and teeth, sized to the client's delivery cost. Not "add proof" but which proof, where on the page, and how to collect it.
- **Prioritize with ICE.** Score each fix 1-5 on Impact, Confidence and Ease and sort by the product. Fixes that address the constraint go first regardless.
- **Smallest change first.** Lead with the cheapest, most reversible high-leverage moves. Remember the 20% rule: changing something that already works costs output, so do not recommend changing a winning ad, offer or channel without a clear reason. For channels that work, the default is More (volume) before Better (optimize) before New (new channel). Under $1M/year profit, More comes first.
- **Sequence into a plan:** This week (quick wins), Next 30 days, Next 90 days. Each item has an owner (client, agency, or both) and a metric that shows whether it worked.
- **Use the books' mechanics exactly** (read the REF file): MAGIC naming for offer names, Call-out + Value + CTA for ads, the 7 lead magnet steps, the 4 guarantee types, the 11 ways to show proof, the money model order (attraction, then upsell/downsell, then continuity).

---

## Step 7 - Write and deliver the report

Follow AUDIT-REPORT.md for structure, voice and formatting. Read BRAND.md for the optional "Prepared by" details and the attribution setting. If they're blank, leave them off without asking.

**Where to save.** If you can write files, save to the folder BRAND.md names (default `audits/`) in the current working directory:
- `audits/<client-slug>/<YYYY-MM-DD>-<audit-type>-audit.md` (the source of truth). Audit-type slugs: `full`, `offers`, `leads`, `money-models`, a section name such as `guarantee` or `lead-magnet`, `ads`, `constraint`, `website`. Join several with a hyphen (`offers-leads`).
- `audits/<client-slug>/<YYYY-MM-DD>-<audit-type>-audit.html` (built from `assets/report-template.html`, print-ready)
- Optionally a PDF from the HTML (commands in AUDIT-REPORT.md).

If you cannot write files (a plain chat), put the full report in your reply, or in an artifact if the host supports one.

**In chat, after saving,** give the user a short summary: the verdict, the constraint, the top 3 fixes, the file paths, and the data gaps that would most improve the audit if they can get them. Do not paste the whole report again.

---

## Step 8 - Quality gate (run before you deliver)

Check the report against this list and fix anything that fails:

1. Every score and finding cites evidence: a quote with its URL, a screenshot reference, or a client-reported number.
2. Nothing is invented: no made-up statistics, reviews, testimonials, case studies, prices or benchmarks. Benchmarks come only from BENCHMARKS.md or the REF files, and are presented as rules of thumb.
3. Every estimate is labeled as an estimate, and every `?` check appears under Data gaps.
4. The constraint is one sentence, matches the scores and the math, and the action plan attacks it first.
5. Every recommendation is specific enough to execute tomorrow without asking you a follow-up question.
6. Rewrites sound like the client's brand and industry, not like a Hormozi video, and make no claim the client cannot substantiate.
7. Compliance: no guaranteed income, health, or medical outcomes; nothing that breaks ad platform policies (for example, Meta's personal-attributes rule against copy like "Are you overweight?"). Guarantees, financing and pricing changes are flagged as business decisions for the client, with legal review where relevant.
8. Voice is professional consultant throughout: no persona catchphrases, no profanity, no hype.
9. Book quotes are short (under 15 words) and rare; explain frameworks in your own words.
10. The report never implies Alex Hormozi or Acquisition.com reviewed, endorsed or is affiliated with the audit.
11. The executive summary fits on one page and a busy owner can act on it without reading further.

---

## Guardrails

- Not legal, tax, financial or medical advice. Flag those decisions for the right professional.
- Client data stays local. Do not send client numbers or details to any service other than the client's own public pages and the tools needed to read them.
- If the business is in a regulated or sensitive space (health, weight loss, supplements, finance, legal, real estate, housing, employment, credit), add a compliance note to the report and keep rewrites to claims the client can substantiate.
- If the evidence is too thin to audit (a parked domain, a site that will not load, no offer stated anywhere), say so, report what you could check, and list exactly what you need.
