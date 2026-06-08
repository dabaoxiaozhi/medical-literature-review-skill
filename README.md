# Medical Literature Review Skill / 医学文献检索与综述写作 Skill

[中文](#中文说明) | [English](#english)

## 中文说明

`medical-literature-review` 是一个面向中文用户的医学文献检索、筛选、文献管理、精读组织和综述写作工作流 Skill。它适合用于叙述综述、范围综述、系统综述和系统综述/Meta 分析的前期检索与证据组织。

这个 Skill 的核心定位不是“一次性给出一堆文献”，而是作为交互式流程编排器：先澄清研究问题，再建立 PICOS/PECO/PFO 框架，生成并确认可复现检索式，然后严格按照确认过的检索式执行检索、记录结果、去重、筛选、导入 Zotero、组织全文精读，最后辅助撰写中文综述。

### 主要功能

- 中文医学研究方向澄清与问题收敛
- PICOS、PECO、PFO、研究人群-研究因素-研究结局框架
- PubMed MeSH/自由词检索式生成
- Embase、Cochrane、Web of Science、Scopus、Google Scholar、CNKI、万方、维普等数据库检索式改写
- PubMed、CrossRef、Semantic Scholar、OpenAlex 等可访问源的可复现检索记录
- 对不可直接访问的数据库，生成手动检索方案和记录表
- 文献去重、筛选表、优先筛选表和交互式筛选页面
- Zotero 本地 API 或半自动 RIS/BibTeX/CSV 导入
- DOI、PMID、PMCID 全文获取队列
- MinerU 和 LLM wiki 半自动精读/知识组织模板
- 中文综述写作：研究背景、国内外研究现状、研究不足、研究目的、下一步研究方向

### 关键原则

1. 先制定检索协议，再执行检索。
2. 检索式一经用户确认，必须严格按式执行。
3. 不可访问的数据库不能声称已经检索，只能给出可复现的手动检索方案。
4. 不编造 DOI、PMID、摘要、期刊名、命中数或数据库访问结果。
5. 全文获取只使用合法路径：开放获取、PubMed Central、出版社页面、机构订阅、用户提供 PDF、图书馆文献传递等。
6. Zotero、MinerU、LLM wiki 默认为半自动集成；如果工具不可调用，输出可导入文件和处理清单。

### 安装

在 Codex 中可使用 `skill-installer` 从 GitHub 安装：

```powershell
python C:\Users\xiaozhi\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py `
  --repo dabaoxiaozhi/medical-literature-review-skill `
  --path . `
  --name medical-literature-review
```

安装后请重启 Codex，使新 Skill 被加载。

也可以手动安装：

1. 下载或克隆本仓库。
2. 将整个目录复制到：

```text
C:\Users\<你的用户名>\.codex\skills\medical-literature-review
```

3. 重启 Codex。

### 推荐的使用方式

示例提示：

```text
请使用 medical-literature-review skill，帮我围绕“基于多模态数据融合构建造影剂相关急性肾损伤风险预测模型”制定检索协议。要求先确认 PICOS/PFO 框架，再生成 PubMed、Embase、Web of Science、Scopus、CNKI、万方、维普等数据库检索式。检索式确认后严格执行可访问数据库检索，并列出不可访问数据库的手动检索方案。
```

### 工作流

1. 检索前准备：确认 Zotero、MinerU、LLM wiki 是否可用。
2. 研究问题澄清：确定综述类型、人群、暴露/因素、结局、模型/研究类型、时间范围。
3. 框架构建：生成 PICOS/PECO/PFO 或人群-因素-结局表。
4. 检索协议冻结：输出各数据库检索式、过滤条件、导出字段、去重规则。
5. 严格执行检索：只按确认后的检索式运行。
6. 检索日志：记录命中数、获取数、失败、限流、不可访问原因。
7. 去重与筛选：生成 CSV/HTML 筛选文件，支持保留/排除/待定。
8. Zotero 导入：生成 RIS/BibTeX/CSV，或通过本地 API 导入。
9. 全文队列：按 DOI/PMID/PMCID 组织合法全文获取路径。
10. 精读与综述：用 MinerU/LLM wiki 或替代模板组织证据并撰写综述。

### 数据库访问边界

通常可以程序化或半程序化处理：

- PubMed
- CrossRef
- Semantic Scholar
- OpenAlex
- 当前会话可用的 MCP 学术检索工具

通常需要账号、机构订阅或 API 权限：

- Embase
- Web of Science
- Scopus
- ScienceDirect
- Cochrane Library 的部分导出能力

通常以网页或人工记录为主：

- Google Scholar
- CNKI
- 万方
- 维普
- SinoMed

### Zotero、MinerU、LLM wiki

- Zotero：强烈建议用于文献筛选、导入和管理。Skill 支持本地 API 可用时的 collection 检查、RIS/BibTeX 导入和导入计数核对。
- MinerU：用于 PDF 解析和结构化全文精读；未安装时生成 PDF 解析清单。
- LLM wiki：用于主题、证据链、研究方法、模型性能和局限性组织；未安装时生成可复制的知识库条目模板。

### 仓库结构

```text
medical-literature-review-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── database-strategies.md
    ├── reading-synthesis-writing.md
    ├── reproducible-search.md
    ├── screening-zotero-fulltext.md
    ├── search-frameworks.md
    └── setup-guide.md
```

### 许可与伦理提醒

本 Skill 仅用于合法、可复现的学术文献检索和写作辅助。请遵守数据库许可、出版社版权政策、机构订阅规则和研究伦理要求。

---

## English

`medical-literature-review` is a Chinese-first Codex Skill for medical literature search, screening, reference management, intensive reading, evidence organization, and review writing. It is designed for narrative reviews, scoping reviews, systematic reviews, and systematic reviews with meta-analysis.

The Skill is not meant to be a one-shot paper finder. It works as an interactive workflow orchestrator: clarify the research question, build a PICOS/PECO/PFO framework, generate reproducible search strategies, ask the user to confirm the exact expressions, execute only the confirmed expressions, log retrieval results, deduplicate records, support screening, prepare Zotero import files, organize full-text reading, and help draft a Chinese review.

### Features

- Chinese medical research-topic refinement
- PICOS, PECO, PFO, and population-factor-outcome frameworks
- PubMed MeSH and free-text search strategy generation
- Database-specific strategy adaptation for Embase, Cochrane, Web of Science, Scopus, Google Scholar, CNKI, Wanfang, and VIP
- Reproducible search logs for accessible sources such as PubMed, CrossRef, Semantic Scholar, and OpenAlex
- Manual search plans for inaccessible or subscription-only databases
- Deduplication, screening tables, priority screening files, and optional HTML screening interfaces
- Zotero local API or semi-automatic RIS/BibTeX/CSV import
- DOI/PMID/PMCID full-text access queues
- MinerU and LLM wiki templates for semi-automatic reading and knowledge organization
- Chinese review drafting: background, domestic and international research status, gaps, objectives, and future directions

### Core Principles

1. Build a search protocol before retrieval.
2. Once the user confirms a search expression, execute it exactly as confirmed.
3. Do not claim that inaccessible databases were searched; provide reproducible manual strategies instead.
4. Do not fabricate DOI, PMID, abstracts, journal names, hit counts, or database access results.
5. Use only legal full-text access paths: open access, PubMed Central, publisher pages, institutional subscriptions, user-provided PDFs, and library services.
6. Treat Zotero, MinerU, and LLM wiki as semi-automatic integrations unless their tools are actually callable in the current session.

### Installation

Install with Codex `skill-installer`:

```powershell
python C:\Users\xiaozhi\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py `
  --repo dabaoxiaozhi/medical-literature-review-skill `
  --path . `
  --name medical-literature-review
```

Restart Codex after installation.

Manual installation:

1. Download or clone this repository.
2. Copy the entire folder to:

```text
C:\Users\<your-user-name>\.codex\skills\medical-literature-review
```

3. Restart Codex.

### Example Prompt

```text
Use the medical-literature-review skill to build a reproducible search protocol for constructing a multimodal data-fusion risk prediction model for contrast-associated acute kidney injury. Confirm the PICOS/PFO framework first, then generate search strategies for PubMed, Embase, Web of Science, Scopus, CNKI, Wanfang, and VIP. After confirmation, execute accessible databases strictly according to the confirmed expressions and list manual strategies for inaccessible databases.
```

### Workflow

1. Pre-search setup: check Zotero, MinerU, and LLM wiki readiness.
2. Research question clarification: review type, population, exposure/factor, outcome, model type, study design, and time range.
3. Framework building: PICOS/PECO/PFO or population-factor-outcome table.
4. Protocol freeze: exact expressions, filters, export fields, and deduplication rules.
5. Strict retrieval: execute only the confirmed expressions.
6. Search logging: hit counts, retrieved counts, failures, rate limits, and inaccessible sources.
7. Deduplication and screening: CSV/HTML files for keep/exclude/pending decisions.
8. Zotero import: RIS/BibTeX/CSV or local API import when available.
9. Full-text queue: legal access routes based on DOI/PMID/PMCID.
10. Reading and synthesis: MinerU/LLM wiki or fallback templates, followed by review drafting.

### Database Access Boundaries

Usually programmatic or semi-programmatic:

- PubMed
- CrossRef
- Semantic Scholar
- OpenAlex
- Available academic MCP tools in the current session

Usually account-, subscription-, or API-dependent:

- Embase
- Web of Science
- Scopus
- ScienceDirect
- Some Cochrane Library export workflows

Usually manual or web-based:

- Google Scholar
- CNKI
- Wanfang
- VIP
- SinoMed

### Zotero, MinerU, and LLM wiki

- Zotero: strongly recommended for reference management. The Skill can use the local API when available to inspect collections, import RIS/BibTeX files, and verify import counts.
- MinerU: used for PDF parsing and structured full-text reading; if unavailable, the Skill produces a PDF parsing queue.
- LLM wiki: used to organize themes, evidence chains, methods, model performance, and limitations; if unavailable, the Skill produces copy-ready knowledge-base templates.

### License and Ethics

This Skill is intended for legal, reproducible academic literature search and writing assistance. Users should follow database licenses, publisher copyright policies, institutional subscription rules, and research ethics requirements.
