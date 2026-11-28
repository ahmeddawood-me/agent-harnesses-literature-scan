# Agent Harnesses: a targeted literature scan

A targeted scan of recent academic literature on **agent harnesses**: the code around an LLM agent that handles tools, memory and context, control flow, verification and error recovery. It is about harnesses that run agents, not evaluation harnesses, although evaluation work that uses the term shows up in the results and is labelled.

Scan date: 22 November 2026. Author: Ahmed Dawood (MBA, AI for Business, AASTMT). The searches and first-pass summaries were done with an AI assistant working through my institutional access to the Egyptian Knowledge Bank (EKB). Summaries come from abstracts and publisher pages, not full-text reading.

## What this is, and is not

This is a map of what a targeted scan found. It is **not** a systematic review and does not claim to be exhaustive. The 38 numbered records are not 38 equally relevant papers: they include surveys, domain applications, evaluation work, an editorial and one proceedings container.

## Files

| File | Content |
|---|---|
| [records.md](records.md) | All 38 records, with authors, venue, dates, a short summary, evidence level and link |
| [taxonomy.md](taxonomy.md) | A grouping of the records by what they contribute, with record numbers |
| [gaps.md](gaps.md) | Coverage limits, unverified items and open questions |

## Method

Exact-phrase queries, run in each platform's own search engine:

1. "agent harness"
2. "agent harnesses"
3. "harness engineering"
4. "agent scaffolding"

Platforms searched: IEEE Xplore, Springer Nature Link, Scopus, Taylor & Francis Online, Wiley Online Library, Frontiers (frontiersin.org). I also checked the EKB Digital Library catalogue, which returned no exact matches for any of the four phrases.

Raw hits per query (Q1 / Q2 / Q3 / Q4). These are raw counts, not relevant papers, and they overlap, so do not add them:

| Platform | Q1 | Q2 | Q3 | Q4 | Notes |
|---|---|---|---|---|---|
| IEEE Xplore | 7 | 6 | 11 | 5 | Public session. All result lists screened; per-query page counts were not logged. |
| Springer Nature Link | 114 | 114 | 115 | 147 | Public session. Result pages reviewed to the last page (6, 6, 6 and 8 pages). |
| Scopus | 32 | 32 | 19 | 17 | EKB session. Title/abstract/keyword search, newest first, reviewed to the last page. |
| Taylor & Francis | 1 | 0 | 4 | 4 | EKB session. Exact-phrase searches ("...") reviewed fully, 1 page each. |
| Wiley | 3 | 4 | 6 | 6 | Public session. One page each. |
| Frontiers | 1 | 0 | 0 | 0 | Public session. |

Screening: I kept records where "harness" or "scaffolding" meant the infrastructure around an LLM agent, plus adjacent work (surveys, memory, evaluation, safety) that a harness researcher would want to know about. I excluded other senses of the words, such as electrical wiring harnesses, biology and medicine uses of "harness" as a verb, and educational "scaffolding". Records that were adjacent rather than direct are labelled as such in [records.md](records.md).

**Taylor & Francis, additional pass (28 November 2026).** Unquoted searches over "Anywhere" (full text) return 169,489 / 59,453 / 211,014 / 751,514 results for the four phrases, which is about 1,700 to 7,500 pages each at 100 per page. I did not page those. Instead I ran the same four phrases unquoted but limited to the Abstract field and paged every results page at 100 per page:

| T&F, Abstract field, unquoted | Results | Pages viewed |
|---|---|---|
| agent harness | 1,058 | 11 of 11 |
| agent harnesses | 379 | 4 of 4 |
| harness engineering | 2,383 | 24 of 24 |
| agent scaffolding | 6,891 | 69 of 69 |

That is 108 pages and 10,711 results. I screened the titles. Most results are other senses of the words (biomedical scaffolds, "harnessing" as a verb, education scaffolding, wire harnesses, multi-agent control theory). The titles did not reveal any new paper on harnesses for LLM agents. A handful of LLM-agent application papers appeared and are listed in [gaps.md](gaps.md) as unscreened leads, not as records. Titles only were screened; abstracts were not opened.

An important limit: the known T&F record, OGSAgent (record 19), does not appear in these Abstract-field results. It was found by the exact-phrase search over all fields. So the Abstract-field pass is not a superset of the earlier searches and does not show that nothing else is missing.

**Other limits:** Frontiers unquoted variants (24,056 / 10,413 / 13,831 / 11,722 hits) were not paged. See [gaps.md](gaps.md) for the full list.

## Why this matters for scientific work

Most of the records are software-engineering or security work. A few apply harness ideas in science and engineering settings, and these are the ones most relevant to AI for scientific workflows:

- Record 6: runtime assessment, deterministic checks and failure memory for CFD automation.
- Record 15: a comment arguing for an autonomy safety harness for self-driving laboratories.
- Record 19: an MCP-based multi-agent framework for geographic information services.

I am looking at how harness design affects the reliability and cost of LLM agents on literature work across scientific fields. This repo is the starting literature map for that question, not a set of results.

## Reuse

Please check any record against its source link before citing it. Dates are as shown by each publisher or catalogue; several Scopus records have a catalogue year only.
