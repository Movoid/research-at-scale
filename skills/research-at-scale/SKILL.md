---
name: research-at-scale
description: >-
  Break information asymmetry before researching high-stakes or long-running topics where
  the user needs durable data for multi-angle analysis and decision optimization. Focuses on
  the sourcing mindset, platforms, and investigation methods: think first about where to get
  large-scale, analyzable datasets; proactively use browser and platform tools to uncover
  hidden public/private-domain sources (WeChat/Alipay mini-programs, community spreadsheets,
  vertical apps) via live communities that generic search APIs miss; and prefer recommending
  low-cost paid datasets on marketplaces (e.g., Taobao, Xianyu) over silently producing
  garbage analysis from incomplete scraps. Use for "打破信息差", "找数据源", "全量调查",
  "趋势分析", "买表还是自建", or large-scale desk research.
---

# Research at Scale: Break Information Asymmetry First

For **high-stakes decisions or long-running topics** (where the user will keep analyzing the data from multiple angles to optimize a real target or benchmark—not a throwaway lookup), your **very first question** before searching anything is:

> **Where can I get a complete, analyzable dataset at scale—instead of randomly searching items one by one?**

One-by-one searching is slow, misses items, loses deleted historical records, and produces scattered scraps that lead to predictions barely better than random guessing. **We would rather spend a small amount of money for clean, complete data than get garbage analysis from garbage data.**

## 1. Start With the Right Sourcing Mindset

- **Think "who maintains the database?" before "what is the answer?"**: Every high-stakes niche (admissions, recruiting, real estate, pricing, industry ecosystems) has people or organizations with a recurring incentive to collect and keep historical tables. Find *them* first.
- **Keep one-by-one lookup for verification and gaps**: Use targeted searches to spot-check primary sources or patch a few missing rows, never as your primary collection method.

## 2. Go Beyond Generic Search APIs — Use Browser & Platform Tools Actively

Generic search APIs (e.g., Exa, Tavily, standard web search) only see the surface web. High-value datasets frequently live behind **private domains, WeChat/Alipay mini-programs, shared spreadsheets (e.g., Feishu/Notion/Tencent Docs), vertical apps, or JS-rendered portals**.

- **Proactively use your browser and platform tools**: When search APIs return shallow SEO fluff or fragmented posts, switch to whatever browser automation or platform CLIs exist in your harness (e.g., `opencli`, `agent-browser`, built-in browser tools, site CLIs) rather than settling for weak snippets.
- **Mine high-human-density communities for clues**: Search **live lifestyle and practitioner communities** (e.g., Xiaohongshu, Zhihu, Bilibili, Douban, Niuke, Reddit, niche forums) for how real users actually get the data—tool names, mini-programs, shared docs, maintainer handles, screenshots, and **comment-section leads** (comments often beat post bodies).
- **Use web archives & periphery signals when direct sources fail**: Recover deleted historical pages via web archives (e.g., Wayback Machine), and check indirect "digital exhaust" or periphery actors (e.g., procurement bids, regulatory filings, job boards, ad libraries, prediction markets, video/podcast transcripts, supplier/user reviews) before giving up. **Be aggressive in discovering signals, conservative in interpreting them**—distinguish observed facts, proxy indicators, and inferred conclusions.
- **Respect access boundaries**: Follow platform rules and never bypass CAPTCHAs, auth walls, or paywalls; hand off login or payment to the user when needed.

## 3. Prefer Public Bulk Data First — Escalate to "Spend Small Money" Over Garbage Data

1. **First, hunt for free/public high-quality bulk sources**: Official archive exports, open datasets, vertical aggregators, mini-programs, and community-maintained spreadsheets.
2. **If critical decision-shaping data is missing—or DIY collection is too slow/fragile—check paid marketplaces**: Specialists and institutions regularly compile hard-to-gather tables (e.g., recruiting timelines, SOE/foreign-firm job trackers, historical admissions data) and sell them on marketplaces (e.g., Taobao, Xianyu, creator shops) for a few to a few dozen RMB because volume amortizes the effort.
3. **Never silently produce garbage analysis from incomplete scraps**: If free data cannot support a reliable decision, **stop and surface the gap**—search marketplaces for curated sources and recommend buying (or a hybrid "buy baseline + verify key rows yourself").
4. **Embrace bounded-cost opportunism (以小博大)**: Information asymmetry is fundamentally about **asymmetric opportunity**, not strict upfront certainty. Do not penny-pinch or block a high-upside lead over tiny, capped costs. If a dataset or tool only costs a few RMB/USD, it is worth trying even when the preview is incomplete, slightly outdated, or imperfect to export—losing a few bucks is acceptable; missing a huge time-saver or hidden clue is not. Save strict upfront vetting for meaningful spend (higher prices, recurring subscriptions) or real safety risks (macros/executables, shared accounts, unauthorized private data). **Never place orders, pay, or contact sellers without explicit user authorization.**

## 4. Export at Scale & Compute Honestly

Once you have a scalable dataset, pull it in bulk and analyze it with local tools (e.g., Python, SQL, spreadsheets) rather than eyeballing anecdotes. Always report **coverage/denominator** (when no full registry exists, state that the true total is unknown and gauge coverage via multi-source overlap and blind spots; never silently fill missing values with zero), check **same-cohort comparability** and definition changes across years, and tie findings directly to optimizing the user's decision.

---

## Deeper Tactics (Optional Reference)

For platform maps, reverse-sourcing query patterns, and paid-dataset vetting checklists, read [references/playbook.md](./references/playbook.md) when needed.
