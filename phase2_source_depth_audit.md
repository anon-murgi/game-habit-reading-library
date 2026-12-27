# PHASE 2 SOURCE AND DEPTH AUDIT

Client research date: 17 November 2026. Retrieval coverage, editorial decisions and local-PDF integrity are tracked separately.

| Required source | Distinct fixed queries attempted | Fixed queries with usable structured records | Fixed queries returning at least 50 records | Current limitation |
|---|---:|---:|---:|---|
| OpenAlex | 40 | 40 | 39 | All fixed queries now have a successful structured retrieval; the earlier energy/timer 504 was recovered. |
| Semantic Scholar | 1 | 0 | 0 | Exact-paper lookups work; search endpoint again returned 429. Thirty-nine fixed search queries remain unexecuted there. |
| Google Scholar | 1 | 0 | 0 | Normal public search returned 429 / challenge. No bypass. |
| CORE | 1 | 0 | 0 | Normal public search returned 403 / challenge. No bypass. |
| BASE | 40 | 0 | 0 | HTTP 200 pages were Anubis challenges, yielding zero verified scholarly results. |
| Europe PMC | 40 | 39 | 32 | Broad queries include medical keyword false positives; editorial screening remains incomplete. |
| arXiv | 40 | 17 | 1 | Low-yield fixed queries need synonym recovery and source equivalents. |

## CURRENT EDITORIAL PROGRESS

- 629 source documents or versions have explicit include/exclude decisions: 429 catalog rows and 200 exclusions. Unreviewed retrievals and unresolved degree holds do not count.
- The earlier 33 ambiguous leads are resolved: 21 retained and 12 excluded. All 30 original core leads are resolved: 22 retained studies after a published-version replacement, eight other rejected leads; the superseded preprint is separately logged.
- The first 50 ranked results of `player retention free-to-play mobile game` were reviewed. They produced 30 additional main documents, six exclusions and three degree/length holds. Including prior decisions, 47 of these 50 results are resolved.
- Ranks 51–100 produced 29 additional main documents and 13 exclusions. The duplicate book record reuses its existing exclusion. Bachelor’s degrees, four-page papers, marketing essays and hardware keyword false positives were rejected on documented grounds.
- All first-page titles/abstracts are now reviewed or held: 97 match explicit decisions, 3 remain on hold and 0 remain active on that page.
- The second page supplied 100 records; 11 decisions already existed. Review of the 89 pending records added 73 catalog entries and 14 exclusions, leaving 2 degree holds. Currently 98 have explicit decisions and 0 remain active unscreened.
- The third page supplied 100 records; 12 reuse exact existing decisions and 88 remain active pending. A fetched response adds no catalog rows by itself. The required 15-irrelevant stopping run remains unsatisfied.
- [Browse the next-review queue](next_review_queue.csv). It contains the unresolved degree holds and the next-page screening queue. The saved response order and source URL are retained.

## LATEST SOURCE AND METHOD CORRECTIONS

- The published switching study has a different title from its 2019 preprint and appears in the January 2022 journal issue. The 2021 repository date and earlier title are preserved as version evidence.
- The 2025 Ascarza/Netzer/Runge paper is the primary field experiment. Its narrative rounds the eligible sample to 330,000, while Table 3 reports 329,999 users. A later 18-source Sulyma review is not counted as an independent trial.
- Printed title pages corrected names for HwiJoon Lee, Alain Saas, the mononym David, Hu Fu and Yurii Sulyma; an indexed affiliation was removed from the author list. An unusual DOI containing three literal dots was confirmed in Crossref.
- The 157-page Get Water! master’s thesis was recovered after verifying that S2015 is a date suffix, not a supplement identifier. The exception is tied to the exact verified source URL; identity and length checks still apply.
- The 40-page Pernu master’s thesis is image-based. Its title page and a body page were visually inspected; the original PDF was preserved without alteration.
- Empirical stated-sample points now include eight documented content analyses of games, services, websites or patents. Source-rounded sample descriptions remain unchanged; K units are interpreted only for the 1,000-sample threshold.
- The CTF onboarding proposal still has an abstract/methods tense conflict; planned recruitment is not treated as completed empirical data. The adaptive-tutorial journal version remains distinct from its earlier preprint.
- The seven-page Play With Me paper is the peer-reviewed 2016 AIIDE workshop version. It is a randomized social-game experiment; daily activity and sessions are distinguished from cohort retention.
- The 101-page 2018 honeybee VR master’s thesis is supplied separately from the 2019 two-author journal article. Its sample is not silently assigned to that article, and the versions are not independent replications.
- The fire-safety paper prints David Oliva, not the index-matched David Sánchez-Oliva. The Moreira paper’s primary publisher title matches its PDF; Crossref retains an older title. The incorrect expanded Vicente Filho identity was replaced by the printed byline.
- The 64-game app-store feature study does not receive the commercial-telemetry credibility point: chart positions are not player telemetry. Its corrected score is five, still Tier B; see query1_score_review_nov16.json.
- The 17 November batch recovered 50 additional legal PDFs. Printed primary pages corrected bylines, thesis degrees and article versions. The recovered Minho document is explicitly a 73-page master’s thesis.
- The puzzle-game personalization paper uses structural modeling and counterfactual projections, distinct from the catalog’s randomized difficulty experiment. Its downloaded author code package includes a README and Stata/MATLAB programs but explicitly excludes confidential raw data; no programs were executed.
- The doctoral compendium’s three constituent studies are not an empirical sample count. Source-declared peer review was confirmed for two proceedings papers without making an independent review-quality claim. The HICSS first author is cited as Maryam Roshan from the primary university/Research.fi records.

## FILE DELIVERY

- 308 main-library PDFs pass local identity, minimum-length, checksum, parsing and rendering checks. 2 related thesis PDFs, totaling 457 pages, are supplied separately.
- Main-library pages parsed: 10273. Nonfatal parser-message documents: 52. Diagnostics are retained in pdf_parser_diagnostics_nov16.json. Structure/layer-warning files received an additional automated render of every page; see pdf_extended_render_checks_nov16.json.
- File integrity does not establish scientific validity, remove metadata review flags or satisfy the exhaustive search protocol.

## STILL REQUIRED

- Resolve five degree holds across the first two pages and substantively screen the third ranked page before reconciling required depth across all fixed queries.
- Complete both backward and forward snowball phases for two rounds each, every required author sweep, annual venue sweeps, thesis-reference review, research-project extraction and book-reference tracing.
- Saturation is unmeasured. Neither the source count nor the catalog size is a claim that Sections 10 and 11 are complete.

## REPRODUCIBILITY

- `phase2_first_query_depth_ledger.json`: actual saved response order and explicit decision/hold status.
- `depth_first50_decisions_nov16.json`: this batch’s 30 inclusions and six exclusions.
- `depth_ranks51_100_decisions_nov16.json`: 29 inclusions and 13 exclusions from the second half of the first response.
- `phase2_query1_page2_depth_ledger.json`: second-page order, initial/current decisions and two degree holds.
- `depth_page2_decisions_nov17.json`: 73 inclusions and 14 exclusions; `new_in_editorial_batch` refers to the immutable initial pending queue, not a script replay.
- `phase2_query1_page3_depth_ledger.json`: third-page order, twelve existing decisions and 88 active pending results.
- `page2_titlepage_corrections_nov17.json`: original and corrected primary author fields.
- `query1_page2_registration_checks_nov17.json`: 63 exact-DOI checks, 57 successful responses and six 429 responses. These are verification lookups, not independent discovery queries.
- `replication_package_review_nov17.json`: exact code-archive checksum, file list and parsed three-page README.
- `query1_titlepage_corrections.json`: indexed versus printed author/title corrections, preserving the old values.
- `phase2_degree_review_holds.json`: three sources needing degree/length verification.
- `depth_bibliographic_checks_nov16.json`: publisher-deposited dates, title and family-name checks.
- `empirical_sample_score_audit_nov16.json`: before/after scores and the unchanged sample descriptions.
- Primary responses, web excerpts and download attempts remain in the working project evidence files.
