# 数据库检索策略

## 数据库分层

按当前会话可执行性分层说明，不要把不可访问数据库写成已检索。

1. 可程序化或半程序化：PubMed、CrossRef、Semantic Scholar、OpenAlex、arXiv、bioRxiv/medRxiv，或当前可用 MCP 源。
2. 账号/订阅/API 依赖：Embase、Cochrane Library、Web of Science、Scopus、ScienceDirect。
3. 网页或人工记录为主：Google Scholar、CNKI、万方、维普、SinoMed。

如果无法直接检索某个库，仍要给出精确表达式、检索日期字段、筛选条件和记录表，方便用户手动复现。

## 检索记录表

```markdown
| 数据库 | 检索日期 | 检索式 | 限定条件 | 命中数 | 成功获取数 | 导出格式 | 备注 |
|---|---|---|---|---:|---:|---|---|
| PubMed |  |  |  |  |  | nbib/RIS/CSV |  |
| CrossRef |  |  |  |  |  | CSV/RIS |  |
| Semantic Scholar |  |  |  |  |  | CSV | 记录 429 限流或 API key 需求 |
| OpenAlex |  |  |  |  |  | CSV |  |
| Embase |  |  |  |  |  | RIS/CSV | 需要账号时手动记录 |
| Cochrane Library |  |  |  |  |  | RIS/CSV |  |
| Web of Science |  |  |  |  |  | RIS/CSV |  |
| Scopus |  |  |  |  |  | RIS/CSV |  |
| Google Scholar |  |  | 前若干页/相关性排序 |  |  | 手动表格 | 结果不稳定 |
| CNKI |  |  |  |  |  | EndNote/RIS/Excel |  |
| 万方 |  |  |  |  |  | EndNote/RIS/Excel |  |
| 维普 |  |  |  |  |  | 题录/Excel |  |
```

## Strict Execution Rule

Once the user confirms a search expression, execute exactly that expression. Do not silently add or remove MeSH terms, title/abstract restrictions, study-design filters, or date ranges. If the result count is too large or too small, propose a new version, record it as `V2`, and ask for confirmation before running.

For broad topics, use two confirmed layers:

- Main search: core disease/exposure/outcome/model concepts.
- Supplemental search: special method concepts such as multimodal, EHR, NLP, imaging, omics, biomarkers, or specific model families.

## PubMed

Use verified MeSH terms only. Mark uncertain terms as `MeSH 候选，待核实`.

Template:

```text
(
  "Population MeSH"[Mesh] OR population synonym*[Title/Abstract]
)
AND
(
  "Exposure MeSH"[Mesh] OR exposure synonym*[Title/Abstract]
)
AND
(
  outcome synonym*[Title/Abstract] OR "Outcome MeSH"[Mesh]
)
AND
(
  prediction model*[Title/Abstract] OR risk prediction[Title/Abstract] OR nomogram[Title/Abstract] OR machine learning[Title/Abstract]
)
AND
("YYYY/MM/DD"[Date - Publication] : "YYYY/MM/DD"[Date - Publication])
```

Use NCBI ESearch count and EFetch retrieved count separately. If they differ, log both and mark for later verification.

## CrossRef / OpenAlex / Semantic Scholar

These sources may not support PubMed field tags. Convert confirmed concepts into fixed short query strings and run each string as a separate recorded search.

Recommended fields:

`Source | SearchName | Title | Authors | Journal | Year | Date | DOI | URL | Abstract | RawSources`

Semantic Scholar without an API key may return HTTP 429. Do not repeatedly hammer the API. Record rate limiting and suggest API key setup for rerun.

## Embase

Use Emtree plus free text:

```text
('population'/exp OR population:ti,ab,kw)
AND
('exposure'/exp OR exposure:ti,ab,kw)
AND
('outcome'/exp OR outcome:ti,ab,kw)
AND
('prediction model*':ti,ab,kw OR 'risk prediction':ti,ab,kw OR nomogram:ti,ab,kw OR 'machine learning':ti,ab,kw OR 'deep learning':ti,ab,kw OR 'artificial intelligence':ti,ab,kw)
AND [start-year-end-year]/py
```

Export RIS or CSV. Record whether conference abstracts are included.

## Cochrane Library

Cochrane is strongest for interventions, reviews, and trials. For risk prediction/modeling topics, search Reviews and Trials separately.

Template:

```text
MeSH descriptor: [Population] explode all trees
AND
(exposure OR intervention):ti,ab,kw
AND
(outcome):ti,ab,kw
```

## Web of Science

Use Topic search. Avoid database-specific subject headings.

```text
TS=((population OR synonym*) AND (exposure OR synonym*) AND (outcome OR endpoint*) AND ("prediction model*" OR "risk prediction" OR nomogram OR "machine learning"))
Timespan: YYYY-YYYY
```

Export `Full Record` and, when needed, `Cited References`.

## Scopus

```text
TITLE-ABS-KEY((population OR synonym*) AND (exposure OR synonym*) AND (outcome OR endpoint*) AND ("prediction model*" OR "risk prediction" OR nomogram OR "machine learning"))
AND PUBYEAR > YYYY
AND PUBYEAR < YYYY
```

Export RIS or CSV. If using pybliometrics/Elsevier API, state the entitlement/API dependency.

## Google Scholar

Use as supplemental/gray-literature source only. Results are unstable and not suited as the sole reproducible source.

Record:

- Query string.
- Date.
- Sorting mode.
- Number of pages inspected.
- Whether duplicates and non-journal records were excluded.

Template:

```text
"exact disease phrase" "exposure phrase" "prediction model"
```

## CNKI / 万方 / 维普

Use Chinese title/subject/keyword/abstract combinations. Provide broad and narrow versions.

Broad:

```text
(疾病词 OR 结局词 OR 缩写)
AND
(暴露词 OR 场景词 OR 干预词)
```

Narrow:

```text
(疾病词 OR 结局词 OR 缩写)
AND
(暴露词 OR 场景词 OR 干预词)
AND
(预测模型 OR 风险预测 OR 风险评分 OR 列线图 OR 机器学习 OR 深度学习 OR 人工智能 OR 多因素模型 OR Logistic回归)
```

Manual record fields:

- 数据库
- 检索日期
- 检索式截图或原文
- 年限/文献类型/学科限定
- 命中数
- 导出文件名
- 手动排除规则

## Results Too Many or Too Few

Too many:

- Keep the broad search as a protocol record.
- Propose a narrower confirmed search adding outcome specificity, model-development terms, title-field restrictions, or study-design filters.
- Produce priority screening tables rather than deleting the broad result set.

Too few:

- Remove overly specific outcome or model constraints.
- Add synonyms, old terms, abbreviations, upper-level concepts, and translated terms.
- Check field tags and date filters.
