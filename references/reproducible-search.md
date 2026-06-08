# 可复现检索执行

## Protocol Before Search

Before retrieval, create or present a protocol with:

- Topic and review type.
- PICO/PECO/PFO framework.
- Exact expressions by database.
- Date range and filters.
- Search date.
- Source list grouped by access level.
- Output fields and file formats.
- Deduplication method.
- Planned screening subsets.

Ask for user confirmation. After confirmation, execute exactly the protocol.

## Search Versions

If the user changes the scope or result count is impractical, create a new version:

- `V1 broad search`
- `V2 narrow search`
- `V3 supplemental multimodal/text search`

Do not overwrite prior expressions. Keep all versions in the search log.

## Programmatic Retrieval Logging

For every programmatic source, log:

```markdown
## Source | Search name
- search_date:
- hit_count:
- retrieved_count:
- export_file:
- status: completed / partial / failed / inaccessible
- note:

```text
exact expression or query string
```
```

Use separate fields for hit count and retrieved count. APIs may return a count that differs from fetched records.

## Public API Fallbacks

When no MCP tools are available, public APIs can be used when allowed by policy and access:

- PubMed: NCBI ESearch/EFetch.
- CrossRef: Works API.
- Semantic Scholar: Graph API; may need API key to avoid HTTP 429.
- OpenAlex: Works API.

Keep PubMed field-tagged expressions only for PubMed. For CrossRef/OpenAlex/Semantic Scholar, convert the confirmed concepts into fixed plain-language query strings and record each string separately.

## Failure Handling

Do not hide failures. Record:

- SSL/network interruption.
- HTTP 429 rate limiting.
- Subscription or institutional login required.
- API entitlement missing.
- Tool unavailable in the current session.
- Partial retrieval.

If a source fails, continue with remaining sources and preserve the failed source in the log with the exact query.

## Output Artifacts

For medium or large projects, produce:

- Search protocol Markdown.
- Execution log Markdown.
- Raw all-sources CSV.
- Deduplicated screening CSV.
- Priority screening CSV when the full set is large.
- Interactive HTML screening file when useful.
- RIS/BibTeX for Zotero import when requested.
- Zotero import log if imported.

Use UTF-8-BOM for CSV intended for Excel. If Windows Markdown viewers show mojibake, write Markdown as UTF-8-BOM.

## Accuracy Rules

- Do not fabricate metadata.
- Do not translate absent abstracts as if they exist.
- Mark missing metadata as `待核实`.
- Preserve DOI, PMID, PMCID, source, search name, and screening note fields whenever possible.
- For Chinese summaries, state whether they are direct translations, concise summaries, or machine-assisted notes.
