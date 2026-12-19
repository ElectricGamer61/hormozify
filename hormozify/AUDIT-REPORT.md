# AUDIT REPORT - structure, voice and delivery

The report is the product. A business owner should be able to read the first page, understand what is holding them back, and know what to do this week. The marketer should be able to hand it over without editing.

---

## 1. Voice and writing rules

- **Professional consultant voice.** Calm, direct, specific. No persona, catchphrases, profanity or hype. Confident because of the evidence, not because of the tone.
- **Address the client as "you".** Refer to the business by name in headings and the summary.
- **Lead with the conclusion.** Every section opens with its verdict, then the evidence, then the fix.
- **Plain English.** Define every metric on first use ("CAC, the cost to acquire one customer"). Short paragraphs, no filler, no "In today's competitive landscape".
- **Specific over general.** Quote the actual headline, name the actual page, give the actual rewrite. Numbers as numbers ("3 of 12 pages", "$84 per lead").
- **Balanced.** Name what is working, with evidence, before or alongside what isn't. Strengths tell the client what to protect.
- **No em dashes.** Use a plain hyphen, a comma or a new sentence.
- **Frameworks in your own words.** Name the framework and cite the book in the finding's "Why it matters". Quotes from the books stay under 15 words and appear rarely.
- **Attribution** follows BRAND.md. With attribution `on` (default), name the frameworks and list the books in the Methodology appendix. With attribution `off`, describe the principles without naming Hormozi or the books anywhere in the report.
- Never imply that Alex Hormozi or Acquisition.com reviewed, endorsed or is connected to the audit.

---

## 2. Report structure (Full, Book and Diagnostic audits)

Write the Markdown file in this order. Section numbers are fixed so reports are consistent across clients and audit types. Section audits use the shorter structure in part 3.

### Cover
- Title: **"<Audit type> Audit: <Client name>"**. Use: "Growth Audit" (Full), "Offer Audit" / "Lead Generation Audit" / "Money Model Audit" (one Book audit), "Offer & Lead Generation Audit" (two), "Paid Ads Audit", "Constraint Audit", "Website Audit", or the section name ("Guarantee Audit", "Lead Magnet Audit"). With attribution on, the eyebrow line above the title may name the book ("$100M Offers lens").
- Prepared for: client name and URL. Prepared by: from BRAND.md, left off if blank. Date.
- Scope line: audit type, pages reviewed (count), ads reviewed (count), data provided (for example "client-reported funnel numbers for October").

### 1. Executive summary (one page maximum)
1. **Verdict** - two or three sentences: where the business stands and the single biggest opportunity.
2. **The constraint** - one sentence, plus confidence (High / Medium / Low).
3. **Headline score** - as defined in AUDIT.md Step 4 for this scope, with its rating band. In a Full audit, also give the three book scores in one line ("Offers 54 · Leads 61 · Money Models not scored").
4. **Top 3 moves** - numbered; each is one line with the expected effect and the metric that will show it worked.
5. **What's working** - two or three strengths to protect.

### 2. Scorecard
- Book table (Full audits and multi-book audits): Book | Score | Rating | One-line reason. In a single Book audit, skip this table; the module table is the scorecard.
- Module table: Module | Score | Rating | Confidence | One-line reason. An "Insufficient evidence" module shows its partial score in brackets, rating "Not scored", and a note that it is excluded from the totals.
- Under the tables, one sentence on scoring: "Each check is scored 0-2 against a fixed rubric; scores exclude checks we could not verify (see Section 8)."

### 3. The constraint
- The constraint in one sentence.
- The reasoning: which gate failed (Constraint diagnostic), the evidence and the math. Show the math as a short table or a few lines, with every input labeled client-reported or estimated.
- What becomes the next constraint once this one is fixed.
- The one number to watch.

### 4. Findings
Group by book in lever order: $100M Offers first, then $100M Leads, then $100M Money Models (with attribution off: Offer, Lead generation, Monetization). Inside each group, order by severity. Each finding uses this block:

```
#### F<n>. <The problem stated as a plain fact>
Severity: Critical | High | Medium | Low      Module: <code and check IDs>      Effort: Low | Medium | High

**What we found.** <Evidence: exact quote or description, with the URL or source.>

**Why it matters.** <The principle and its consequence for THIS business, with the framework and book.>

**Recommendation.** <Specific action. Who does it.>

**Example.** <A ready-to-use rewrite, script, offer structure or layout, when it applies.>
```

Severity:
- **Critical** - this is, or directly feeds, the constraint.
- **High** - a large, near-term impact on leads, conversion or cash.
- **Medium** - meaningful, but not urgent.
- **Low** - polish.

Strengths can appear as short findings marked "Strength" with the evidence and a note on how to protect or extend them.

Aim for 8-15 findings in a Full audit, 5-10 in a Book or Diagnostic audit. Merge small related issues into one finding. Fewer, sharper findings beat a long list.

### 5. Action plan
A table sorted by priority (constraint first, then ICE):

| # | Action | Finding | Owner | Timeline | Metric to watch |
|---|---|---|---|---|---|

Group the rows under three headings: **This week**, **Next 30 days**, **Next 90 days**.

### 6. Rewrites and assets
Ready-to-use material, collected in one place:
- Headline options (3) and subheadline for the main page.
- The offer, restructured: name (MAGIC), dream outcome, stack of components and bonuses, guarantee, scarcity or urgency.
- Lead magnet concept: name, type, the narrow problem it solves, the next step it leads to.
- Ad angles: 5-10 call-outs with one value line each.
- Scripts where relevant: speed-to-lead call opener, referral ask, secret-shopper test.
Skip any item the audit type didn't cover.

### 7. KPIs to track
The numbers that prove progress, with their current value (or "unknown") and a target from BENCHMARKS.md: for example CAC, LTGP:CAC, 30-day cash, close rate, show rate, speed to lead, churn.

### 8. Data gaps and assumptions
- Every check scored `?`, grouped, with what would resolve it.
- Every estimate and its basis.
- What the audit could not see (pages behind logins, ad account data, sales calls).

### Appendix A. Methodology
- What was reviewed and when.
- The scoring scale (0/1/2, `?`, N/A) and rating bands.
- Frameworks applied, by book (if attribution is on): *$100M Offers* (2021), *$100M Leads* (2023), *$100M Money Models* (2025) by Alex Hormozi. State that the audit applies these published frameworks independently.

### Appendix B. Evidence log
A table of every page and ad reviewed: URL or source | what it is | key observations.

---

## 3. Section audit structure (one area, in depth)

For "rate the guarantee", "score the lead magnet", "how good is the proof". Shorter than a full report, deeper on the one area.

### Cover
Same as part 2, titled with the section ("Guarantee Audit: <Client>"). Scope line names the module and checks covered.

### 1. Verdict
Two or three sentences, the section score and rating band, and the one change that would lift it most.

### 2. Check-by-check scorecard
Every check in the module (or the requested checks): Check | Score (0/1/2/?/N/A) | What we saw (with source) | What "2" would look like for this business.

### 3. Findings
The same finding block as part 2, 3-6 findings, ordered by severity, including strengths.

### 4. The rebuild
The section rewritten, ready to use. Give two or three options where judgment is involved. Examples: a guarantee rebuilt with each of the four guarantee types that fit, with the recommended one first; a lead magnet concept with name options, type, delivery and CTA; a proof plan with what to collect, from whom, and where it goes on the page; a pricing page with tiers, anchor and recommended option.

### 5. Next steps and data gaps
Three actions with owner and metric, then any `?` checks and how to resolve them. If the evidence points to a bigger problem outside this section, say so in one line and suggest the audit that would confirm it.

### Appendix
Methodology (short) and evidence log, as in part 2.

---

## 4. Snapshot structure (one page)

For prospects and quick reads. Same scoring underneath, much less on the page.

1. Title, client, date, and Prepared by (if set).
2. **Verdict** (two sentences) and **overall score**.
3. **Book scores** (one compact table; module scores instead for a Book audit snapshot).
4. **The constraint** (one sentence and the evidence behind it).
5. **Top 3 fixes**, each with a one-line rewrite or example.
6. **Next step** - one line on what a full audit or engagement would cover. Keep it factual, not salesy, and only include it if the user wants a pitch.

---

## 5. Building the HTML (print-ready) version

After the Markdown is final:

1. Copy `assets/report-template.html` to the output folder with the same base name as the Markdown file and an `.html` extension.
2. Replace every `{{PLACEHOLDER}}` in the template: brand details from BRAND.md, client name, dates, scores.
3. Build the body from the Markdown using the template's components (documented in comments inside the template): `.pill`, `.score-grid`, `.finding`, `.callout`, tables. Keep the section order and numbering identical to the Markdown.
4. Rating classes: `strong` (80-100), `solid` (60-79), `weak` (40-59), `critical` (0-39). Severity classes: `sev-critical`, `sev-high`, `sev-medium`, `sev-low`, `sev-strength`.
5. Escape any `<`, `>` and `&` that appear inside quoted page text.
6. Delete every section and component the report doesn't use. No placeholder text may remain; search the file for `{{` before delivering.

**PDF (optional).** If a Chromium-based browser is available from the shell, print the HTML to PDF:

- Windows (Edge): `& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="<out.pdf>" "<file.html>"`
- macOS (Chrome): `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --no-pdf-header-footer --print-to-pdf="<out.pdf>" "<file.html>"`

Use absolute paths. If no browser is available, tell the user to open the HTML and use Print, then Save as PDF.

---

## 6. Chat summary after delivery

Keep it to a few lines:
- Verdict and overall score.
- The constraint.
- The top 3 moves.
- File paths (Markdown, HTML, PDF if made).
- The two or three data gaps that would most change the audit, if the user can get them.
