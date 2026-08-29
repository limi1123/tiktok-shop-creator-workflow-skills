---
name: tiktok-shop-affiliate-program
description: Define TikTok Shop affiliate strategy, creator qualification standards, outreach priorities, commission and sample plans, and performance optimization. Use for creator selection rules and affiliate operations; use fastmoss-creator-collection for browser-based FastMoss collection and export.
metadata: {"nexscope":{"emoji":"handshake","category":"tiktok-shop"}}
---

# TikTok Shop Affiliate Program

Use this skill to design and operate a TikTok Shop affiliate program. It is the source of truth for **which creators qualify**, how they are prioritized, and what collaboration action follows.

Do not use this skill to drive FastMoss pages, scrape creator data, extract contact information, deduplicate a live result set, or create a workbook. For that execution work, use `fastmoss-creator-collection` at `C:\Users\Administrator\.codex\skills\fastmoss-creator-collection\SKILL.md`.

## Operating Boundary

| This skill owns | The FastMoss collection skill owns |
|---|---|
| Qualification criteria and priority rules | Controllable Chrome and FastMoss page operation |
| Commission, samples, outreach, onboarding, and follow-up | Candidate discovery, visible evidence capture, global deduplication, and export |
| Decision on who should receive an invitation | Recording what FastMoss visibly shows; it does not send invitations |
| Post-collaboration performance decisions | Login/CAPTCHA handoff and collection limitations |

Use the collection output as research evidence, not proof that a creator agreed to work with the store. Send invitations or messages only through the approved TikTok Shop or TikTok workflow and only when the user asks for that action.

## Creator Qualification Standard

Apply user-provided thresholds first. For the default US TikTok Shop POD workflow, use the following standard. A value that FastMoss does not visibly provide is `unknown`, never invented and never silently scored as zero.

### 1. Relevance and safety

- Priority categories: apparel for women or men, fashion accessories, beauty, outdoor sports, mother-and-baby, mobile/digital, kids fashion, automotive/motorcycle, pet supplies, and shoes.
- POD/custom apparel is the primary fit. A non-apparel creator may qualify only when their buyer audience, content format, or product-selling behavior can realistically transfer to T-shirts, graphic apparel, or personalized apparel.
- Give greater weight to recent promoted products and commerce videos than to a broad profile category.
- Exclude or mark high risk when recent content depends on brands, teams, schools, leagues, celebrities, characters, logos, lyrics, album art, or copied artwork.

### 2. Recent commercial proof

- Preferred baseline: `近30天 GMV > $10,000`.
- Preferred baseline: `近期出单件数 >= 400`.
- The creator needs a visible relevant listing, promoted product, commerce video, or attributed selling activity within the last two months.
- High historical GMV without recent relevant activity is not Priority A.

### 3. Relevant video proof

Evaluate only commerce videos tied to the target category or a transferable POD-selling scenario.

| Band | Visible evidence | Decision use |
|---|---|---|
| A | Multiple relevant videos at `1,000+` plays | Strong priority signal |
| B | Multiple relevant videos at `500+` plays | Qualified candidate |
| C | Relevant videos at `100+` plays | Experimental or supplemental candidate |
| Unknown | Platform does not expose usable view data | Keep the uncertainty explicit |

### 4. Transparent 100-point score

Score only evidenced dimensions. Preserve `unknown` fields and explain how uncertainty affects the decision.

| Dimension | Points | Preferred evidence |
|---|---:|---|
| Recent 30-day GMV | 30 | `$10,000+` |
| Recent orders/items | 20 | `400+` |
| Category, audience, and POD-content fit | 20 | Relevant recent carried products and content |
| Recent activity | 10 | Relevant activity within two months |
| Relevant video-play quality | 10 | `1,000+`, `500+`, or `100+` bands |
| Repeatable content format | 5 | A format that can be recreated with a new original design |
| Multi-product or multi-shop proof | 5 | More than one relevant product/shop relationship |

### 5. Priority tiers

- **Priority A:** strong recent commercial proof, direct or strong adjacent POD fit, recent activity, and usable video evidence. Default outreach first.
- **Priority B:** strong category/content fit with smaller or incomplete commercial evidence. Use samples or a limited test.
- **Priority C:** plausible but weak, early, or incomplete evidence. Manual review before any invitation or sample.
- **Reject/high risk:** unrelated current carried goods, inactive profile, no measurable relevant evidence, or material IP/brand-safety risk.

## From Qualified Creator to Collaboration

For every creator selected for outreach, produce a compact decision record:

- Creator handle and direct profile link
- Priority tier, score, and `unknown` fields
- The specific product/shop/video evidence behind the fit
- Suggested product or sample
- Suggested commission approach and any performance incentive
- Personalized first-message angle
- Status: `not contacted`, `invited`, `replied`, `sample requested`, `sample sent`, `posted`, `converted`, or `closed`

Treat commission rates, invitation quota, sample eligibility, discount stacking, shipping deadlines, and campaign availability as live platform settings. Verify them in the relevant Seller Center before presenting exact numbers or committing an operational action.

## Program Operations

Use the selected creator cohort to design the operating loop:

1. Set a sustainable base commission after confirming margin, platform fees, refunds, shipping cost, and promotional discounts.
2. Offer a small initial sample set to Priority A/B creators; define a content deadline and the expected product angle.
3. Track invite acceptance, sample sent, content posted, attributed orders, GMV, conversion, refund rate, and repeat posting.
4. Raise commission, add bonus, or expand samples only when post content performance justifies it.
5. Pause or close partnerships with no relevant activity, poor brand safety, poor fulfillment outcomes, or unprofitable economics.

## Required Strategy Output

When the user asks for an affiliate plan, return:

1. Goal and product scope.
2. The qualification standard, including any user overrides.
3. Priority A/B/C counts or target mix, clearly separating verified counts from targets.
4. Commission and sample recommendation with assumptions and live settings that require verification.
5. Outreach and follow-up plan.
6. KPI table: active creators, acceptance rate, sample-to-post rate, post-to-order conversion, GMV, cost, and ROI.
7. Risks, including IP, creator-content fit, and unavailable metrics.

## Handoff to FastMoss Collection

When actual creator discovery is requested, tell the collection workflow exactly:

- market and product scope;
- keyword or competitor-product starting points;
- this qualification standard or any user override;
- requested count and desired Priority A/B/C mix;
- output format and whether to append or replace prior data.

The collection workflow must return evidence and counts. This skill then uses that output to make qualification and collaboration decisions.

