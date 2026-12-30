# ai-gongwen-writing

English | [中文](README.cn.md) · [Research Skillbox](https://github.com/windyvictor/research-skillbox)

A Chinese official-document and workplace-writing skill. It combines 20+ genre formulas, measurable style parameters derived from 229 real official documents and 77 Party-building materials, statutory rules for the 15 legally defined document types, and compliance guardrails for AI-assisted drafting.

## Why this skill

Official writing fails early when the wrong genre is chosen, when invented facts fill a template, or when a draft reads like an essay rather than a real document. This skill separates four concerns: **structure** (how to write the genre), **measurement** (what a real document looks like), **rules** (what the regulations allow), and **compliance** (what AI must not do with the material).

### What you get

- A genre decision grounded in a decision tree and Article 8 of the *Regulations on the Handling of Official Documents of Party and Government Organs*
- Quantitative style parameters for long transactional documents: sentence length, enumeration-comma density, heading depth, modal-verb quotas, section weight
- A zero-dependency checker (`scripts/check_params.py`) that reports only hard genre mismatches, never treats the median as a pass mark
- Statutory writing rules, formulaic opening/closing clauses, and seven authentic government documents for layout reference
- AI compliance checks: classified material stays off public models, policy citations are verified against official sources, AI drafts are never treated as final
- Three unified placeholder forms, summarised with every delivery

**Workflow:** routine documents (notices, short requests, letters, replies, public notices, certificates) take a fast path and return the text plus a list of missing items. Long or high-stakes documents take a full path: choose genre and domain → gather and clear facts → draft → checklist and script review → deliver.

## Use it for

- Choosing the correct document type, including 请示 vs 报告 and 通知 vs 通报
- Drafting, revising, shortening, or expanding official and workplace documents
- Calibrating the "official tone" of a long draft with measurable parameters
- Checking statutory compliance, formatting, and common drafting errors
- Turning meeting records into accurate minutes that keep proposals and decisions distinct

## Design

Four writing domains, each with its own channel: statutory documents use the structure channel only; long transactional documents and 1,000-character Party-building materials use both structure and measurement; workplace genres use structure only. Statutory documents deliberately have no statistical parameters, because their body structure is fixed by regulation rather than by style.

Where the two merged methodologies disagreed — delivery mode, placeholders, antithetical headings, mandatory modals, data density, closing formulas — a single rule now governs each case. See `references/27-双通道文种路由与文体族判定.md`.

## Contents

- `SKILL.md`: fast and full paths, writing rules, the single file index, delivery
- `references/00-*.md` – `25-*.md`: genre guides, prompt patterns, input templates, formatting, decision tree, checklists, workplace writing
- `references/26-*`: statutory genres, handling rules, punctuation and numeral conventions
- `references/27-*`: writing domains, corpus usage and conflict resolution
- `references/28-*`: AI compliance red lines and common official-document errors
- `references/29-*`: revision priorities, script interpretation, methodology statement
- `references/30-*`: formulas, short examples and common errors for requests, reports, letters, replies, opinions, decisions, announcements and minutes
- `references/31-*`: common university documents
- `references/corpus/`: parameter card, title and sentence pattern libraries, corpus DNA documents, 22 synthetic model essays, 7 authentic government documents
- `scripts/check_params.py`: parameter checker (Python standard library only)
- `evals/`: trigger queries and behavioural boundary cases

```bash
python3 scripts/check_params.py draft.md --genre 调研报告
python3 scripts/check_params.py draft.md --match
python3 scripts/check_params.py --list
```

## Core rule

Never invent policy titles, document numbers, dates, people, units, quotations by officials, or performance data. Mark missing fields with `【待补：××】`, `【示意·待核】`, or `【待核对原文】` and list them with the delivery. Keep proposals, disagreements, and decisions distinct in meeting minutes. Do not push a draft toward the statistical median to satisfy the checker.

## Sources & Acknowledgements

This skill is a **merge**, and every source is declared here (the Chinese README has the full table with URLs and evidence tiers).

**Existing skills merged / referenced**

- **公文写作 DNA (lieflat-gongwen)** — https://github.com/larashero3-dotcom/lieflat-gongwen — an existing Skill that was **merged wholesale** into this package: the whole `references/corpus/` layer (parameter card, title and sentence pattern libraries, 4 + 3 corpus DNA documents, 22 synthetic model essays, 7 authentic government documents, `_meta` statistics) plus `scripts/check_params.py` and `scripts/strip_meta.py`. Its parameters come from a full census of 1.02 million characters (229 official documents + 77 Party-building materials). Licensed **PolyForm Noncommercial 1.0.0** — see `LICENSE-lieflat-NC.md`.
- **ai-gongwen-writing (this skill's earlier version)** — https://github.com/windyvictor/ai-gongwen-writing — supplied `references/00`–`25` (structure and workplace-writing layers) and the engineering work in `15`–`18`. MIT.

Where these two skills disagreed — delivery mode, placeholders, antithetical headings, mandatory modals, data density, closing formulas — one rule now governs each case; see `references/27-*`.

**Books and courses**

- 《梅俊·AI 公文写作工具手册》 (Mei Jun, Dedao AI learning circle) → `references/00`–`14`, genre formulas and step-by-step prompts
- 《得到·职场写作训练营》 (Luo Yan, 7th revised edition, 2022.03) → `references/19`–`25` and parts of `05`/`18`

**Statutes, national standards and official material** (full URLs and evidence tiers in `references/26` §7 and `references/28` §7)

- 《党政机关公文处理工作条例》 (中办发〔2012〕14 号), https://www.gov.cn/zwgk/2013-02/22/content_2337704.htm → `26`, `28`
- GB/T 9704-2012, GB/T 15834-2011, GB/T 15835-2011 → `16`, `26` §6 (compiled from publicly available government transcriptions and interpretations; the official standard publications were not obtained)
- 《生成式人工智能服务管理暂行办法》 https://www.gov.cn/zhengce/202311/content_6917778.htm and 《人工智能生成合成内容标识办法》 https://www.gov.cn/zhengce/zhengceku/202503/content_7014286.htm → `28`
- 《保守国家秘密法》 art. 31, 《政务领域人工智能大模型部署应用指引》 (2025-10), 国家保密局「保密观」 reminders → `28`
- Local government error circulars and document-rejection rules (Dazhou, Ningde, Xiantao, Shanghai Baoshan), the Zhengzhou municipal confidentiality notice, official media commentary on AI-assisted drafting → `26`, `28`
- Ministry of Education document rules, the 2024 burden-reduction rules, and published university templates and training materials → `26` §5, `30`, `31`
- Seven authentic documents published on gov.cn, stored under `references/corpus/参考/法定公文样例/` → layout samples only, not normative sources

**Original work in this project**: engineering in `15`/`17`/`18`, the four writing domains and dual-channel routing, conflict resolution (`27`), P0/P1/P2 revision grades (`29`), the genre decision tree, the `SKILL.md` workflow and delivery contract, and `evals/`.

Rights: books and courses are restructured and rewritten, not reproduced verbatim; the corpus layer is redistributed under its own noncommercial licence with that licence attached. Source texts of the corpus are not distributed (copyright), so its frequency figures cannot be independently recomputed; three sample-size conventions coexist and the 184-document per-genre parameters are authoritative (see `references/29` §5). Referenced books, standards, official documents and quotations retain their original rights.

## Install

```bash
git clone https://github.com/windyvictor/ai-gongwen-writing.git
ln -s "$PWD/ai-gongwen-writing" ~/.agents/skills/ai-gongwen-writing
```

## License

The main skill is **MIT** ([LICENSE](./LICENSE)). The corpus under `references/corpus/` comes from the independent project "公文写作 DNA" and is licensed under **PolyForm Noncommercial 1.0.0** ([LICENSE-lieflat-NC.md](./LICENSE-lieflat-NC.md)); noncommercial use, modification, and redistribution are permitted provided that license accompanies it. Keep both license files when redistributing. Referenced books, courses, standards, and quotations retain their original rights.
