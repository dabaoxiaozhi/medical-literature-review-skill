# 文献筛选、Zotero 导入与全文处理

## Screening Table

For small batches, show 10-20 records at a time. For large searches, create CSV and an HTML/card-style screening page.

Core fields:

```markdown
| 编号 | 勾选 | 删除/排除 | 决定 | 题名 | 作者 | 期刊 | 年份 | DOI | PMID/PMCID | 数据库来源 | 英文摘要 | 中文摘要/要点 | 初筛建议 | 理由 | 备注 |
|---:|---|---|---|---|---|---|---:|---|---|---|---|---|---|---|---|
```

Use concise Chinese abstract summaries. If the user asks for Chinese abstracts, translate or summarize directly when feasible. Do not require an API key unless the task is too large for manual/LLM translation in the current session.

## Deduplication

Deduplicate in this priority order:

1. DOI exact match after lowercasing and removing `https://doi.org/`.
2. PMID exact match.
3. PMCID exact match.
4. Normalized title: lowercase, remove punctuation/articles/extra spaces.
5. Highly similar title plus matching first author and year.
6. Chinese title and English title suspected to represent the same study: mark as `疑似重复，需用户确认`.

Retain the record with better metadata:

1. DOI/PMID/PMCID present.
2. Complete journal/year/volume/pages.
3. Complete abstract.
4. More authoritative or traceable source.

Preserve all source labels in `RawSources` or notes.

## Interactive Screening

Ask the user to mark:

- `保留`
- `排除`
- `待定`

For systematic reviews or meta-analyses, require exclusion reasons. Common reasons:

- 人群不符
- 暴露/干预不符
- 结局不符
- 研究类型不符
- 非原始研究
- 重复发表
- 无全文或信息不足
- 动物/体外研究
- 会议摘要、学位论文或灰色文献不纳入

Maintain PRISMA counts:

```markdown
| 阶段 | 数量 | 说明 |
|---|---:|---|
| 数据库检索获得 |  |  |
| 其他来源获得 |  |  |
| 去重后 |  |  |
| 标题摘要筛选排除 |  |  |
| 全文评估 |  |  |
| 全文排除 |  | 按原因拆分 |
| 最终纳入定性综合 |  |  |
| 最终纳入 Meta 分析 |  |  |
```

## Priority Tables for Large Result Sets

When the full set is hard to screen, create focused subsets while preserving the full set:

- `priority`: records marked keep or matching a special method/topic flag.
- `model-focused`: records clearly about prediction models, risk scores, nomograms, machine learning, or statistical model development/validation.
- `non-excluded`: keep plus pending.
- Topic-specific subsets, such as EHR/NLP/multimodal, imaging, biomarkers, or intervention studies.

## Zotero Import

If the Zotero skill/helper is available:

1. Run `status --json`.
2. If the local API is disabled and the user asked to operate Zotero, run `enable --restart`.
3. Use `collections` or `selected-target --json` to confirm the target collection.
4. Generate RIS or BibTeX from deduplicated records.
5. Import only after the user explicitly asks to import.
6. For large imports, the connector request may time out while Zotero continues processing in the background. Monitor `inventory --json` until the count stabilizes. Do not immediately retry a large import unless the collection count stops increasing.
7. Record the target collection, source file, import file, imported count, and caveats.

If automation is unavailable, output import-ready files and steps:

1. Open Zotero and create/select project collection.
2. File -> Import.
3. Select RIS/BibTeX.
4. Confirm imported items appear in the collection.

## RIS Field Mapping

Recommended RIS fields:

- `TY - JOUR`
- `T1 - Title`
- `AU - Author` repeated
- `T2` or `JO - Journal`
- `PY - Year`
- `DA - Date`
- `DO - DOI`
- `UR - URL`
- `AB - Abstract`
- `N1 - PMID/PMCID/source/search name/screening notes`
- `ER -`

Use UTF-8 or UTF-8-BOM for Windows-friendly files. Prefer UTF-8-BOM for CSV opened in Excel.

## Zotero Organization

Suggested collection/tag structure:

- Main collection named after the project.
- Tags or subcollections: `Included`, `Excluded`, `Pending`, `Full text needed`, `Intensive reading`.
- Exclusion reason tags: `exclude_population`, `exclude_exposure`, `exclude_outcome`, `exclude_design`, `duplicate`, `no_full_text`.
- Method tags: `prediction_model`, `nomogram`, `machine_learning`, `deep_learning`, `ehr`, `nlp`, `multimodal`, `external_validation`.

## Full-text Queue

Use legal access only. Create a queue:

```markdown
| 编号 | 题名 | DOI | PMID | PMCID | 开放获取状态 | 推荐获取路径 | PDF 状态 | 备注 |
|---:|---|---|---|---|---|---|---|---|
```

Recommended legal access routes:

- PMCID/PubMed Central.
- Publisher open access.
- Unpaywall or other open-access resolver if available.
- Institutional subscription.
- Author homepage or preprint server.
- User-provided PDF.
- Library document delivery.

If `scansci-pdf` tools are callable, use legal-only or institutional-access routes by default. Do not use or recommend illicit paywall bypass.

## Intensive Reading Priority

Prioritize:

- Guidelines, consensus papers, or high-citation classic studies.
- Recent high-quality systematic reviews or meta-analyses.
- Large prospective cohorts, external validation studies, or high-quality real-world studies.
- Studies directly matching the user's population, exposure, outcome, and modeling method.
- Studies that clarify controversies or research gaps.
