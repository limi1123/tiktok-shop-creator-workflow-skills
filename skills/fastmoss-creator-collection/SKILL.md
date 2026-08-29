---
name: fastmoss-creator-collection
description: Execute controllable-Chrome FastMoss collection for US TikTok Shop creators: discover candidates, capture visible evidence, review creator details, deduplicate records, and export a verified workbook. Use for RPA-style FastMoss collection, not for defining affiliate strategy or sending outreach.
---

# FastMoss Creator Collection

Use this skill for the **RPA execution layer** of TikTok Shop creator collection: operate FastMoss in a controllable Chrome session, gather visible candidate evidence, review creator details, deduplicate, and export the result.

This skill does not decide the affiliate program, commission rate, sample policy, or outreach message. Before collecting, read `C:\Users\Administrator\.codex\plugins\cache\personal\luan-skills-pack\0.1.0+codex.20260816070344\skills\tiktok-shop-affiliate-program\SKILL.md` and apply its `Creator Qualification Standard`, unless the user provides an explicit replacement rule.

## Required Browser Surface

- If Chrome is involved, use `chrome:control-chrome` first and preserve the independent controllable Chrome session.
- FastMoss is the primary evidence source. Do not substitute blocked, logged-out, or guessed search-engine data.
- Never read cookies, localStorage, passwords, tokens, or browser profile storage.
- If FastMoss asks for login, leave the page open, ask the user to log in, and wait for `登录好了`.
- If a CAPTCHA appears, hand it to the user. Do not bypass it.

## Inputs and Defaults

Confirm or infer only these collection inputs:

- Market: United States by default.
- Product scope: POD/custom apparel first, then user-approved adjacent categories.
- Starting source: English keywords, specific competitor products, shops, or creator lists.
- Qualification standard: the affiliate skill's default standard, or explicit user thresholds.
- Target: requested number and Priority A/B/C mix; quality beats filling a quota.
- Output mode: latest-only replacement by default; append only when the user asks.

For POD, do not restrict discovery to short-sleeve T-shirts unless the user explicitly does so. Search relevant printable categories such as long sleeves, sweatshirts, hoodies, tanks/crop tops, kids/baby apparel, hats, tote bags, mugs, blankets, pet apparel, socks, and shoes when appropriate.

## RPA Collection Workflow

### 1. Prepare a traceable search plan

- Use several English keywords rather than one broad query. Start with product/niche language such as `graphic tee`, `custom t shirt`, `personalized shirt`, `mama shirt`, `teacher shirt`, `custom sweatshirt`, `custom hoodie`, `long sleeve shirt`, `custom hat`, `custom tote bag`, or user-supplied niche terms.
- For every counted product result, save the exact keyword, page, product ID, product title, product URL, and the associated creator relationship.
- Do not claim result or page counts unless saved IDs and links support every count.

### 2. Locate active, relevant product and shop evidence

- Prioritize visible sales in the last 7 days, then last 30 days, then continuous recent sales and creator/video activity.
- Capture shop name/link and product title/link/ID. Record visible sales, GMV, price, creator/video indicators, and time window when present.
- Exclude or flag irrelevant categories and obvious IP-dependent products before they contaminate the candidate pool.

### 3. Build the raw candidate pool

- Open FastMoss pages for associated creators, selling creators, affiliate creators, or collaboration content.
- Save the visible creator handle/name, FastMoss ID/link, TikTok link if shown, source shop/product, search keyword, and visible performance signals.
- A creator relationship shown in FastMoss is research evidence only. It is not collaboration consent.

### 4. Review each shortlisted creator detail page

- In `视频分析`, inspect recent commerce videos, preferably `近28天` or the closest visible window. Capture representative video date, promoted product, views, video sales/revenue, and engagement when visible.
- In `带货分析` and `带货商品列表`, inspect recent carried products. Label fit as `POD/direct fit`, `adjacent fit`, `weak fit`, or `unrelated`, with a short evidence-based reason.
- Record visible 30-day GMV, recent orders/items, followers, recent activity date, and category. Keep unavailable data as `unknown`.
- Preserve exact FastMoss labels. `达人出单率` is a platform signal, not verified logistics fulfillment. Do not relabel it as fulfillment rate.
- Record public email only when visibly displayed. Preserve a truncated address exactly as displayed; never infer a full email.

### 5. Apply the qualification standard and deduplicate

- Apply the affiliate skill's relevance, recent-GMV, order, two-month activity, video-evidence, IP-risk, scoring, and Priority A/B/C rules.
- When the user gives explicit thresholds, use those instead and state the override in the output.
- Deduplicate in this order: FastMoss creator detail ID, stable creator URL, normalized TikTok handle.
- Keep all repeated shop/product sources on a single creator record; never count the same creator once per source product.
- Exclude or downgrade creators whose only evidence is unrelated, inactive, or IP-dependent content.

## Required Record Fields

Capture only visible values; leave absent fields blank or `unknown` as appropriate.

`达人名称, FastMoss ID, 达人主页链接, TikTok账号或链接, 达人类目, 近30天GMV, 近期出单件数, 粉丝数, 最近相关活动日期, 代表带货视频播放量, 代表视频商品/日期, 近期带货商品, POD匹配度, 达人出单率(平台信号), 邮箱, 搜索关键词, 参考竞品店铺, 参考竞品标题, 来源商品链接, IP/风险备注, 优先级, 评分, 筛选理由`

## Export Workflow

Use the bundled scripts where they match the requested delivery:

1. `scripts/fastmoss_collect_creators.js` to build and save the candidate set.
2. `scripts/fastmoss_backfill_creator_emails.js` only to revisit visible contact areas for already collected creators.
3. `scripts/fastmoss_clean_creator_contacts.js` to remove truncated email fragments from actionable contact fields and mark them review-only.
4. `scripts/fastmoss_export_creator_table.py` to export CSV/XLSX.

For a workbook, inspect existing headers and style before editing. Preserve the requested mode, include source URLs, keep numeric metrics numeric where possible, freeze the header row, size URL columns for reading, and visually inspect the completed output.

## Final Report

Always report actual, not target, numbers:

- raw candidate count, deduplicated count, and final selected count;
- Priority A/B/C and category split;
- public-email count and the number of review-only/truncated contact values;
- keywords, pages, products, and shops actually covered;
- thresholds that were verified, `unknown`, overridden, or unavailable;
- login, CAPTCHA, rate-limit, incomplete page, and platform-signal limitations;
- output file paths.

Never state that a creator set is complete, qualified, or outreach-ready when the visible evidence does not support that conclusion.

