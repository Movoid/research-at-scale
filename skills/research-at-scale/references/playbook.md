# Research-at-Scale Playbook: Platforms, Reverse-Sourcing & Vetting

Load this reference when you need concrete channels, search tactics, or a vetting checklist to uncover high-quality datasets. Adapt freely to the domain and available tools.

---

## 1. Platform & Channel Map (Where Hidden Data Actually Lives)

| Channel Type | Examples | What It's Best For | How to Access |
| :--- | :--- | :--- | :--- |
| **Live lifestyle & practitioner communities** | Xiaohongshu, Zhihu, Bilibili, Douban, Niuke, Reddit, niche forums | Discovering *hidden* tools, WeChat/Alipay mini-programs, shared spreadsheets, maintainer names, and real user reviews of data sources | Browser / platform CLIs (e.g., `opencli`, `agent-browser`, native browser) — generic search APIs miss most posts and comments |
| **Private domains & vertical tools** | WeChat/Alipay mini-programs, Feishu/Notion/Tencent shared docs, vertical web apps | Long-term maintained historical databases and structured tables that official pages have already deleted | Trace clues from community screenshots, watermarks, comments, and tutorials |
| **Low-cost data marketplaces** | Taobao, Xianyu, creator shops, niche paid newsletters/memberships | Cheap curated tables (often a few to a few dozen RMB) maintained by specialists for high-demand niches (recruiting, admissions, industry lists) | Browser / platform search; inspect previews, update logs, and buyer reviews |
| **Official & open bulk archives** | Official archive indexes, public APIs, GitHub repos/releases, academic data appendices | Authoritative baseline registries (denominators) and primary-source spot-checking | Bulk exports, paginated indexes, or structured downloads |

## 2. Reverse-Sourcing Tactics

- **Search how practitioners look it up, not just the answer**: Query workflow and artifact keywords (e.g., `"历年 X 汇总 Excel"`, `"X 时间表 每日更新"`, `"哪家 X 数据库/小程序好用"`, `"X tracker spreadsheet"`, `"how to check historical X"`).
- **Follow visual & metadata trails**: Screenshots, column headers, watermarks, and comment threads in community posts almost always reveal the upstream tool or maintainer—search those exact names to reach the original source.
- **Check for shared upstreams**: If multiple tables or posts repeat the exact same typos, gaps, or row order, treat them as one upstream source rather than independent verification.

## 3. Vetting Low-Cost Paid Datasets (Before Recommending)

1. **Does it actually answer the decision?** Check whether it keeps **historical records** (e.g., past closed batches, first-open dates, multi-year history) rather than overwriting with today's status, and whether it can be **exported/computed** (CSV/Excel/structured table, not locked screenshots).
2. **Spot-check beyond the seller's showcase**: Test a few tricky cases (an older year, a less popular entity, a renamed item) against primary sources; flag red flags (unclear provenance, unauthorized personal data, shared-account logins, unfamiliar macros/executables).
3. **Hand off clearly (zero unauthorized action)**: Give the verified link/channel, price, what the sample confirmed or left unverified, rough time saved vs. DIY, and optional short questions the user can ask the seller (historical coverage, export format, update cadence). Never fabricate listings, prices, or links.

## 4. Quick Sanity Checks Once You Have Bulk Data

- **Denominator & missingness**: Know the true target population; report coverage explicitly and note whether missing data clusters in older years or smaller entities. Never fill missing values with zero.
- **Same-cohort & definition checks**: Compare the same matched cohort across years alongside overall averages (to avoid composition-shift illusions), and spot-check column definitions/footnotes across years before merging.
- **Silent truncation**: Verify total counts, unique keys, and last pages on exports or paginated tables so you don't analyze a clipped slice.
