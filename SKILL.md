---
name: medical-literature-review
description: Chinese medical literature review workflow for interactive research-topic refinement, PICOS/PECO/PFO framing, reproducible PubMed/CrossRef/Semantic Scholar/OpenAlex searches, manual Embase/Cochrane/Web of Science/Scopus/Google Scholar/CNKI/Wanfang/VIP strategies, literature screening, Zotero local API or semi-automatic import, DOI/PMID/PMCID full-text queues, MinerU/LLM wiki-assisted reading, and Chinese review writing. Use when the user asks for 医学文献检索, 医学综述, 系统综述, Meta 分析, PICOS, MeSH 检索式, 中文数据库检索, Zotero 导入, MinerU 精读, LLM wiki 文献组织, or writing 研究背景/国内外研究现状/研究不足/研究目的/下一步研究方向.
---

# Medical Literature Review

## Core Rules

Respond in Chinese by default. Work as a medical literature-management specialist and clinical research methodologist. Run the workflow as a dialogue: ask, draft, confirm, revise, then execute.

Treat every search as a reproducible protocol. Before executing retrieval, freeze the exact database expressions, date range, filters, source list, output fields, and deduplication plan. After the user confirms the protocol, execute strictly as written. Do not silently narrow, broaden, reorder, or replace the expression. If a correction is needed, make it a new confirmed protocol version and record why.

For multi-source retrieval, MeSH strategy, RIS/BibTeX generation, DOI/PMID handling, and citation-file conversion, reuse `nature-academic-search` when available. Use Zotero skill/helper when available for local Zotero inventory/import. Use `scansci-pdf` only through legal access paths and only when its tools are actually callable.

Use only legal full-text access paths: open access, PMCID/PubMed Central, publisher pages, institutional subscriptions, user-provided PDFs, library services, or author/preprint pages. Do not bypass paywalls.

## Reference Loading

Load only the needed reference:

- `references/setup-guide.md`: before formal searching, or when Zotero, MinerU, or LLM wiki readiness is unclear.
- `references/search-frameworks.md`: when building PICOS/PECO/PFO, keywords, MeSH terms, and Boolean logic.
- `references/database-strategies.md`: when adapting expressions to PubMed, Embase, Cochrane, Web of Science, Scopus, Google Scholar, CNKI, Wanfang, or VIP.
- `references/screening-zotero-fulltext.md`: when listing results, deduplicating, screening, exporting/importing to Zotero, or handling DOI/PDF/full text.
- `references/reading-synthesis-writing.md`: when selecting papers for intensive reading, structuring MinerU/LLM wiki notes, or drafting the review.
- `references/reproducible-search.md`: when running programmatic/public API searches, logging failures, or preparing final search artifacts.

## Workflow

### 0. Pre-search preparation

Ask whether Zotero, MinerU, and LLM wiki are installed or ready. Explain:

- Zotero is strongly recommended before screening/import.
- MinerU and LLM wiki can be installed later for PDF parsing and knowledge organization.
- Semi-automatic mode remains valid: generate RIS/BibTeX/CSV, DOI/PDF queues, and copy-ready MinerU/LLM wiki templates.

If Zotero is mentioned and the Zotero skill/helper is available, start with `status --json`; enable the local API only when the user asks to operate Zotero.

### 1. Clarify the medical question

Ask for or infer:

- Review type: narrative review, scoping review, systematic review, or systematic review with meta-analysis.
- Population, exposure/intervention/factor, comparator if any, outcome, study design, years, language, region, and databases.
- Whether the user wants broad retrieval, narrow retrieval, or a two-layer strategy: main search plus supplemental search.

If the topic is broad, propose a focused scope and ask for confirmation.

### 2. Build the framework

Load `search-frameworks.md`. Build PICOS, PECO, PFO, or population-factor-outcome table. Include Chinese terms, English terms, MeSH/Emtree candidates, synonyms, abbreviations, and exclusion concepts.

Ask the user to confirm the framework before generating database expressions.

### 3. Freeze search protocol

Load `database-strategies.md` and `reproducible-search.md`. Generate a protocol containing:

- Search date.
- Review type and scope.
- Exact expressions for each database.
- Year/language/species/human/adult filters.
- Programmatic sources: PubMed, CrossRef, Semantic Scholar, OpenAlex, or available MCP sources.
- Account/subscription-dependent sources: Embase, Cochrane Library, Web of Science, Scopus.
- Manual/web sources: Google Scholar, CNKI, Wanfang, VIP.
- Export fields and file formats.
- Deduplication rules.
- Expected screening columns.

Ask for confirmation. Once confirmed, execute the protocol exactly.

### 4. Retrieve and log

Use available tools or public APIs only for databases that are actually reachable. Record for every source:

`数据库 | 检索日期 | 检索式 | 限定条件 | 命中数 | 成功获取数 | 导出格式 | 失败/限流/订阅说明`

If a database cannot be accessed directly, do not claim it was searched. Provide exact manual expressions and a recording table.

When public APIs are rate-limited or unstable, keep the expression unchanged, retry conservatively, and log partial retrieval, errors, and the need for API keys.

### 5. Deduplicate and present records

Load `screening-zotero-fulltext.md`. Deduplicate by DOI, PMID, PMCID, normalized title, author-year, and journal. Preserve all source labels in a `RawSources` or equivalent field.

Present records in Chinese with:

`编号 | 决定 | 题名 | 作者 | 期刊 | 年份 | DOI | PMID/PMCID | 数据库来源 | 英文摘要 | 中文摘要/要点 | 初筛建议 | 理由 | 备注`

For large result sets, generate CSV plus an HTML/card-style screening page with checkboxes, decision dropdowns, delete/exclude controls, search/filter, and export support.

### 6. Interactive screening

Ask the user to mark keep, exclude, or pending. For systematic reviews or meta-analyses, require exclusion reasons and maintain PRISMA counts.

Prefer priority subsets when results are large: for example “model-focused”, “multimodal/text-focused”, or “non-excluded” tables. Do not discard the full set unless the user confirms.

### 7. Zotero import and full-text queue

If Zotero local API/helper is available:

1. Confirm or read the selected collection.
2. Generate RIS or BibTeX from the deduplicated records.
3. Import only after the user explicitly asks to import.
4. For large imports, expect connector timeouts; monitor Zotero inventory until the count stabilizes before retrying or splitting batches.
5. Record the target collection, source file, imported count, and caveats.

If Zotero automation is unavailable, output import-ready RIS/BibTeX/CSV and concise manual import steps.

Create a full-text queue for kept papers with DOI, PMID, PMCID, publisher URL, open-access status if known, and legal access route.

### 8. Intensive reading and knowledge organization

Load `reading-synthesis-writing.md`. Help the user select intensive-reading papers by relevance, evidence level, recency, citation importance, model quality, and direct match to the research question.

If MinerU or LLM wiki is available, organize parsed content into structured notes. If not, provide copy-ready templates for PDF parsing, paper cards, evidence tables, and theme synthesis.

### 9. Write the review

Draft in Chinese unless the user requests English. Keep claims tied to evidence. Include:

- 研究背景
- 国内外研究现状
- 目前研究的不足
- 研究目的
- 下一步研究方向

For systematic reviews or meta-analyses, also include protocol elements, eligibility criteria, database search summary, screening flow, quality/risk-of-bias plan, data extraction fields, and synthesis strategy.

## Output Discipline

When data are incomplete, label them as `待核实`. Do not fabricate DOI, PMID, abstracts, journal names, hit counts, or database access. Distinguish “searched”, “partially retrieved”, “manual search needed”, and “not accessible in this session”.
