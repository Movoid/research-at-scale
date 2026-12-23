# Research-at-Scale Playbook: Platforms, Reverse-Sourcing & Vetting

Load this reference when you need concrete channels, search tactics, or a vetting checklist to uncover high-quality datasets. Adapt freely to the domain and available tools.

---

## 1. Platform & Channel Map (Where Hidden Data Actually Lives)

| Channel Type | Examples | What It's Best For | How to Access |
| :--- | :--- | :--- | :--- |
| **Live lifestyle & practitioner communities** | Xiaohongshu, Zhihu, Bilibili, Douban, Niuke, Reddit, HN, niche forums | Discovering *hidden* tools, WeChat/Alipay mini-programs, shared spreadsheets, maintainer names, and unfiltered pitfalls (**comment sections often beat post bodies**) | Browser / platform CLIs (e.g., `opencli`, `agent-browser`, native browser) — generic search APIs miss most posts and comments |
| **Private domains & vertical circles** | WeChat/Alipay mini-programs, Feishu/Notion/Tencent shared docs, Zhishi Xingqiu (知识星球), Telegram channels, brokerage/industry report portals | Long-term maintained historical tables, vertical insider toolkits, analyst-compiled datasets, and early niche releases | Trace clues from community screenshots, watermarks, comments, and tutorials |
| **Low-cost data marketplaces** | Taobao, Xianyu, creator shops, short-term memberships | Cheap curated tables (a few to a few dozen RMB), **"代找" (search-for-hire) services**, bundled industry reports, and ex-practitioner SOPs or historical datasets | Browser / platform search; inspect previews, update logs, and buyer reviews |
| **Official & open bulk archives** | Official archive indexes, Wayback Machine / web archives, public APIs, GitHub repos/releases, academic data appendices | Authoritative baseline registries (denominators), recovering **deleted historical pages**, and primary-source spot-checking | Bulk exports, paginated indexes, archive snapshots, or structured downloads |
| **Digital exhaust & periphery signals** *(AltData / Scuttlebutt)* | Procurement bids (招投标/中标), regulatory/EIA filings (环评/备案/交易所问询函), job boards, patent filings, ad libraries (e.g., Meta Ads Library), prediction markets (e.g., Polymarket), video/podcast transcripts | Early proxy signals before PR/news catches up; triangulating claims via suppliers, competitors, ex-employees, or paying customers *(verify before treating as fact)* | Platform/official portals, transcript search, browser inspection |

## 2. Reverse-Sourcing Tactics

- **Search how practitioners look it up, not just the answer**: Query workflow and artifact keywords (e.g., `"历年 X 汇总 Excel"`, `"X 时间表 每日更新"`, `"哪家 X 数据库/小程序好用"`, `"X tracker spreadsheet"`, `"how to check historical X"`).
- **Mine comment sections, screenshots, and watermarks**: Post bodies are often fluff or lead-gen; **top comments, Q&A threads, screenshots, column headers, and watermarks** in live communities almost always reveal the real mini-program, tool, or maintainer—search those exact names to reach the upstream source.
- **Mine spoken content & periphery actors**: When text search comes up empty, check **video/podcast transcripts** (e.g., YouTube, Bilibili) and periphery sources (suppliers, ex-employees, negative reviews, bid records) that have weaker PR filters than the primary target.
- **Check for shared upstreams**: If multiple tables or posts repeat the exact same typos, gaps, or row order, treat them as one upstream source rather than independent verification.

## 3. Evaluating Paid Datasets (Match Scrutiny to Cost)

- **Trivial, bounded cost (e.g., a few to a few dozen RMB/USD) → bias toward action**: Don't demand 100% proof upfront or reject a cheap listing just because the preview looks partial, slightly dated, or awkward to export. Even partial records, column clues, or a fast dead-end check can pay off massively. Note any visible caveats briefly and recommend taking the low-risk shot.
- **Meaningful spend or recurring subscriptions → vet before buying**: Check whether it keeps **historical records** (past closed batches, first-open dates, multi-year history rather than overwritten current status), can be **exported/computed** (CSV/Excel vs. locked screenshots), and holds up on a few tricky spot-checks (older years, less popular or renamed items) beyond the seller's showcase.
- **Safety red flags (any price)**: Flag unclear provenance involving unauthorized personal data, shared-account logins, or unfamiliar macros/executables.
- **Hand off clearly (zero unauthorized action)**: Give the verified link/channel, price, expected upside vs. visible caveats, and (if useful for pricier items) 2–3 short questions the user can ask the seller. Never fabricate listings, prices, or links.

## 4. Quick Sanity Checks Once You Have Bulk Data

- **Denominator & missingness**: Establish an independent denominator when possible; when no full registry exists, state explicitly that the true population is unknown and gauge coverage via multi-source overlap, marginal new finds, and known blind spots. Never fill missing values with zero.
- **Same-cohort & definition checks**: Compare the same matched cohort across years alongside overall averages (to avoid composition-shift illusions), and spot-check column definitions/footnotes across years before merging.
- **Silent truncation**: Verify total counts, unique keys, and last pages on exports or paginated tables so you don't analyze a clipped slice.
