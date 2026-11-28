# Coverage limits and open gaps

## What the scan did not cover
- **Broad full-text searches were not paged.** Without quotation marks, Taylor & Francis ("Anywhere" field) returned 169,489 / 59,453 / 211,014 / 751,514 hits for the four queries, and Frontiers returned 24,056 / 10,413 / 13,831 / 11,722. For Taylor & Francis I title-screened the first 30 relevance-ranked results for "agent harness" and opened five confusable ones. I also paged the Abstract-field versions of all four queries to the end (108 pages, 10,711 results, titles only; see README). That pass missed OGSAgent (record 19), which the exact-phrase full-field search found, so it is not a substitute for a full-text search.
- **Unscreened Taylor & Francis leads.** Titles from the Abstract-field pass that concern LLM agents but were not opened, so they are not records: CartoAgent (multimodal LLM multi-agent cartographic framework, IJGIS 2025, doi 10.1080/13658816.2025.2507844); From questions to queries: an AI-powered multi-agent framework for spatial text-to-SQL (doi 10.1080/17538947.2026.2687193); An LLM-based multi-agent system to assist early-stage product design and evaluation (doi 10.1080/09544828.2026.2616583); Generative AI for interdisciplinary collaborative design: an agent-based workflow orchestration framework (doi 10.1080/09544828.2026.2629762); Vibe researching: can AI agents with skills replace or augment social scientists? (doi 10.1080/21620555.2026.2707167); The moral case for using language model agents for recommendation (doi 10.1080/0020174X.2025.2515579). These look like LLM-agent applications rather than harness papers, judged from titles only.
- **Only six platforms.** IEEE Xplore, Springer Nature Link, Scopus, Taylor & Francis, Wiley and Frontiers. No preprint servers, ACM Digital Library, Google Scholar or ScienceDirect were part of this scan, so recent preprints and ACM-only papers may be missing. Some ACM-published papers appear only because Scopus indexes them.
- **Four exact phrases only.** Papers about the same idea under other names (for example "agent runtime", "agent framework" or "scaffold") were not searched.
- **IEEE evidence is thinner.** All result lists were screened, but the per-query page counts were not logged.
- **EKB Digital Library** returned no exact matches. It is a catalogue discovery tool, not a full-text search, so this does not show the literature is absent.

## What was read
- Summaries are from abstracts or publisher pages. I did not read PDFs or full texts for any record.
- Full-text access through EKB was not established for any record.
- Record 31 (editorial) had no abstract in Scopus, so it is title and type only.
- Record 28 is a proceedings container. Only record 27 from it was individually checked.

## Dates and metadata
- Scopus-only records (21-31) show catalogue years, not publisher first-online dates. The publisher check was blocked.
- Records 36-38 (Springer chapters): authors and container book were not recovered. The titles, links and first-online dates were checked.
- Records 13 and 14 show a 2027 catalogue year but a 2026 first-online date on the publisher page. Both are given.
- A forthcoming book, "Agent = Model + Harness" (Apurva Misra, Apress), is on topic but is not counted: catalogue dates conflict (December 2026, copyright 2027, ISBN due 13 January 2027). https://link.springer.com/book/9798868835865

## Earlier leads not verified
Three items surfaced in earlier searches but were not checked in this scan, so they are not included as records: a paper called RePAIR (Information Processing & Management), a statistics-agent survey, and LAMBDA.

## Evidence quality across the records
Taken from the summaries, not a finding of this scan:
- Several domain harness papers report small or demo-scale evidence (for example record 2 on five datasets, record 5 with no detected difference on holdout, record 24 as a four-page demo, record 25 as a poster).
- Several records are conceptual or descriptive (1, 4, 14, 15).
- I did not see a record in this set that compares several harness designs under controlled conditions across different models. That may be because the scan was limited to abstracts and four phrases. It is a question for a fuller review, not a conclusion.

## What a next step would be
- Add other databases and preprint servers, and more search phrases.
- Read the full text of the records closest to the question.
- Record first-online dates for the Scopus-only records.
