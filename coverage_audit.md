# COVERAGE AND FILE AUDIT

**The reading library is usable. The full research prompt remains incomplete.**

Catalog: 429. Verified local PDFs: 308. Unresolved copies: 121. Local-file audit: PASS.

| Requirement | Current | Minimum | Met |
|---|---:|---:|---|
| Documents explicitly screened | 629 | 400 | YES |
| Catalog documents | 429 | 250 | YES |
| Verified local OA PDFs | 308 | 150 | YES |
| Out-game-focus rows | 251 | 60 | YES |
| Minimum in every category | 17 | 15 | YES |
| Doctoral/master’s theses | 46 | 20 | YES |
| GOV/IND reports | 15 | 15 | YES |
| Code/data/list resources | 21 | 20 | YES |
| Distinct API query strings | 210 | 150 | YES |
| Books | 27 | 25 | YES |
| Backward snowball rounds | 0 | 2 | NO |
| Forward snowball rounds | 0 | 2 | NO |
| All required authors swept | 0 completed | All | NO |
| Venue/year sweeps | Incomplete | All required | NO |
| Last 3 qualifying batches each add fewer than 3 rows | Unmeasured | Required | NO |

## CATEGORY COVERAGE

| Category | A tier | B tier | C tier | Local PDFs | OA-HTML | Paywalled | Unknown access | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 3 | 18 | 1 | 14 | 0 | 0 | 8 | 22 |
| B | 8 | 16 | 9 | 22 | 3 | 0 | 8 | 33 |
| C | 0 | 16 | 1 | 12 | 0 | 0 | 5 | 17 |
| D | 8 | 23 | 3 | 22 | 4 | 0 | 8 | 34 |
| E | 3 | 8 | 10 | 14 | 0 | 0 | 7 | 21 |
| F | 5 | 25 | 6 | 23 | 2 | 1 | 10 | 36 |
| G | 5 | 17 | 10 | 19 | 1 | 0 | 12 | 32 |
| H | 14 | 15 | 17 | 37 | 2 | 0 | 7 | 46 |
| I | 6 | 13 | 12 | 24 | 1 | 0 | 6 | 31 |
| J | 11 | 48 | 19 | 61 | 1 | 2 | 14 | 78 |
| K | 7 | 11 | 1 | 15 | 0 | 0 | 4 | 19 |
| L | 10 | 16 | 8 | 25 | 3 | 0 | 6 | 34 |
| M | 2 | 13 | 11 | 20 | 0 | 1 | 5 | 26 |

## CHECKS COMPLETED

- Every supplied PDF: PDF header, size over 50 KB, no password, SHA-256 checksum, document identity, type-specific physical-length minimum, all-page text parsing, and first/last-page rendering.
- 10273 main-library pages parsed; 0 local-PDF audit errors.
- Catalog CSV schema, identifiers, duplicate DOIs/titles, source traces, finding length and credibility arithmetic are checked separately in checkpoint_validation.json.
- The study plan validates exact current sequence numbers and local-file availability for every core reading.

## STILL REQUIRED

- Complete the Phase 2 source/depth audit, two backward and two forward snowball rounds, all required author works sweeps, venue/year sweeps and saturation tests; continue resolving missing local PDFs.
- Next exact step: Screen position 201 in phase2_query1_page3_active_queue.json: Experimentation in Gaming: an Adoption Guide. Retain the 5 unresolved degree holds and continue the first fixed-query depth sweep.
- Complete mandatory source tiers, search depth, thesis-reference screening and the full book-reference tracing procedure.
- Inspect project data files and reuse licenses; a source inventory is not data ingestion.
- Resolve metadata and peer-review warnings on REVIEW-tagged rows; local file checks do not validate scientific claims.

## RELATED FULL TEXTS

2015 doctoral dissertation, 356 pages: The Development and Validation of the Game User Experience Satisfaction Scale (GUESS); 2018 master’s thesis, 101 pages: A Virtual Reality Role-Playing Serious Game for Experiential Learning. These separate versions do not resolve the journal articles or count toward main-catalog quotas. The ZIP contains 310 PDF files in total. See related_fulltexts.csv and related_fulltext_audit.json.

## INTERPRETATION LIMITS

Physical PDF pages can include covers, wrappers and preliminary matter. Bibliographic page counts are preserved when known. Dates can denote online publication, a thesis title-page year or a selected manuscript version. Findings usually summarize abstracts unless additional full-text review is recorded. Intention, enjoyment, actual return, spending and harm are distinguished; none is an automatic substitute for another.

[Detailed PDF checks](<pdf_audit.json>) · [Download manifest](<download_manifest.csv>) · [Current state](<state.md>)


## ORIGINAL-SOURCE PARSER MESSAGES

52 main PDFs emit nonfatal parser messages, commonly font metrics or repaired outlines. All supplied files passed parsing and first/last-page rendering. Every page of 9 PDFs reporting structure/layer errors was additionally rasterized: 765 pages, 0 errors. This automated check does not imply visual review of every page. See pdf_parser_diagnostics_nov16.json and pdf_extended_render_checks_nov16.json.
