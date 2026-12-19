# HORMOZIFY MODE - point at a URL, get the business rebuilt

The user gives a URL (a website, a landing page, an app store listing, a product page) and wants it **Hormozified**: the same business, rebuilt through $100M Offers, $100M Leads and $100M Money Models. An audit says what's wrong; Hormozify hands back the fixed version, ready to use.

The user is usually a marketer doing this for a client, or sizing up a prospect. The output is client-ready: professional voice (same rules as AUDIT-REPORT.md part 1), no persona.

Files used: this file, `BUSINESS-TYPES.md` (what fits each kind of business), `AUDIT-RUBRICS.md` (for the before-scores), `REF-offers.md`, `REF-leads.md`, `REF-money-models.md` (exact mechanics), `BENCHMARKS.md`, `BRAND.md`, `assets/report-template.html`.

---

## Step 1 - Read the business

1. **Fetch the URL** and follow it to the pages that hold the offer: pricing, product or service pages, the main landing page, about, reviews or case studies. For an app store listing, read the title, subtitle, description, screenshots text, in-app purchases, ratings and reviews, then fetch the developer website if linked. Same evidence rules as AUDIT.md Step 3, including the JavaScript caution: don't treat an unseen widget as missing.
2. **Identify the business type** with BUSINESS-TYPES.md and state it in one line ("Consumer app, subscription, health and fitness").
3. **Write down the current state** in plain facts: who it's for, what it promises, the offer and price, the guarantee, proof, the main call to action, how money is made (one-time, subscription, tiers, upsells), and any lead magnet. Quote the exact headline and CTA.
4. If the user gave numbers, ads or context, use them. Don't run an intake round unless the URL is unusable; Hormozify should work from the link alone.

---

## Step 2 - Score the "before" (fast)

Score the business with AUDIT-RUBRICS.md at Snapshot depth: every module the evidence supports, rolled up into the three book scores (Offers, Leads, Money Models). Unverifiable checks are `?`. Then name the one constraint inside what's visible, in one sentence. This is the "before" the rebuild is measured against; keep it short in the report.

---

## Step 3 - Rebuild it, in lever order

Rebuild what the business already does. Change the packaging, message and money model, not the core product. Anything that requires the business to build or deliver something new is marked **New build** with what it needs.

Read the REF file section for each part before writing it.

### 3.1 Market and avatar (REF-offers §2)
- Name the starving crowd inside the current audience: the narrowest group with massive pain and purchasing power that the business already serves. Give the primary avatar and one alternative.
- Write the one-line positioning: "We help **[who]** get **[dream outcome]** in **[time]** without **[effort or sacrifice]**."

### 3.2 The Grand Slam Offer (REF-offers §4-11)
- **Dream outcome**, framed the way the buyer would brag about it.
- **Problems and solutions**: list the 8-12 obstacles the buyer hits, each tagged to a Value Equation driver, each turned into a solution the business can deliver.
- **The stack**: trim and stack the solutions into a core offer plus named bonuses. Give each a benefit name and a short description. If you show "value" figures, base them on what the component would cost on its own (the business's own prices or typical market prices) and label them as perceived values to confirm, never as facts.
- **Guarantee**: pick the type that fits the business's delivery cost (BUSINESS-TYPES.md), write it with teeth, name it, and give one alternative. Mark it as a business decision for the client.
- **Scarcity and urgency**: only real ones (capacity, cohorts, seasons, bonus deadlines). If none are real, say so and skip them.
- **Name**: three MAGIC name options; recommend one.
- **Price**: recommend a price or tier structure relative to the current price, with the reasoning (value gap, anchor, premium positioning). Flag it as a recommendation to test.

### 3.3 The page, rewritten (REF-leads §3G, §2)
The main landing page (or app store listing) rewritten section by section, as copy ready to hand to a designer or paste into a builder:
1. Call-out and headline (three options), subheadline, primary CTA with a reason to act now.
2. Problem: the buyer's situation in their words ("they get me").
3. The mechanism: why this works when other things didn't.
4. The offer stack and price, with the guarantee beside it.
5. Proof plan: which proof goes where. Use real proof from the site; where proof is missing, write `[Collect: ...]` placeholders. Never invent testimonials, numbers or reviews.
6. Objections and FAQ (top 5).
7. Final CTA.
For an app, rewrite the store title, subtitle, first three screenshot captions, the description's first lines, and the paywall copy instead.

### 3.4 Lead magnet (REF-leads §2)
One lead magnet concept: the narrow problem it solves, type (reveal their problem, sample or trial, or one step), delivery, three name options, and the CTA that leads into the core offer. Skip with a one-line reason if advertising the core offer directly is the better fit.

### 3.5 Money model (REF-money-models)
The offer sequence, with suggested price points relative to the current price:
- **Attraction**: which named attraction offer, and how it works for this business.
- **Upsell**: what's offered next, when (the moment of need), and how.
- **Downsell**: what a "no" gets offered instead, without discounting the same thing.
- **Continuity**: the recurring piece and the hook that keeps people paying.
Then the 30-day cash logic: show, with labeled assumptions, how this sequence collects more gross profit in a customer's first 30 days. Respect platform rules (BUSINESS-TYPES.md), and build in order: the report says which piece to launch first.

### 3.6 Leads plan (REF-leads §3-5)
- The one Core Four channel to max first for this business type and stage, and why.
- 10 ad hooks or call-outs, each with a one-line value statement.
- One content angle and one referral mechanic.

---

## Step 4 - Before and after

A single table that makes the change obvious: Element | Today (quoted from the site) | Hormozified. Rows: audience, headline, offer, price, guarantee, bonuses, scarcity or urgency, proof, main CTA, lead magnet, attraction offer, upsell, downsell, continuity. Then the before scores next to where the rebuild should move them, labeled as the expected effect on the rubric, not a forecast of revenue.

---

## Step 5 - Rollout

Smallest change first (the 20% rule: don't break what works). Group into This week, Next 30 days, Next 90 days. Each item gets an owner and the metric that will show it worked. The first item usually attacks the constraint from Step 2 and is testable within days (a new headline and offer name on the existing page, a guarantee added, a speed-to-lead fix).

---

## Step 6 - Deliver

Write the report in Markdown and build the HTML from `assets/report-template.html`, saved like audit reports (AUDIT.md Step 7) with the slug `hormozified`:
`audits/<client-slug>/<YYYY-MM-DD>-hormozified.md` and `.html`.

Report structure:

- **Cover:** title "Growth Rebuild: <Client>"; with attribution on, the eyebrow reads "Hormozified" or "$100M Rebuild". Headline score = the before score, with the three book scores in the caption.
- **1. Summary:** business type, the constraint, the three biggest changes, and the first move.
- **2. Before and after:** the table from Step 4 (use the `.compare` table in the template), plus the book scorecard.
- **3. The offer:** from 3.1 and 3.2, with the value stack.
- **4. The page:** from 3.3.
- **5. Lead magnet:** from 3.4.
- **6. Money model:** from 3.5, as a ladder table (Stage | Offer | Price | When it's offered).
- **7. Leads plan:** from 3.6.
- **8. Rollout:** from Step 5.
- **9. Assumptions and data gaps:** every assumption, every perceived value to confirm, every `?`, every platform or compliance check, and anything marked New build.
- **Appendix:** methodology (short) and evidence log.

In chat, give a short summary: the business type, the constraint, the new offer name and one-line positioning, the first move, and the file paths. Then offer one follow-up: a clickable HTML mockup of the rebuilt page.

**Page mockup (on request).** Build `audits/<client-slug>/<YYYY-MM-DD>-hormozified-page.html`: one self-contained, mobile-first HTML file using the copy from 3.3, the client's own colors and fonts as seen on their site, simple placeholders for images, and visible `[Collect: ...]` proof placeholders. No external scripts. Label it a concept mockup in a small footer note.

---

## Quality gate

Run AUDIT.md Step 8, plus:
1. The rebuild is still recognizably the same business; anything new is marked New build.
2. Every guarantee, price change, financing or platform-billing idea is marked as the client's decision, with compliance or platform checks flagged.
3. No invented proof: testimonials, reviews, case studies and statistics are either real (quoted with source) or `[Collect: ...]` placeholders.
4. The before-and-after table quotes the real "before" text.
5. The first rollout move can be shipped within a week without new development.
