# Peter Lynch Archive (Fidelity Magellan, 1977-1990)

A structured Markdown index of Peter Lynch's public communications and the best publicly verifiable sources about him: interviews, talks, his *Worth* magazine columns, Magellan Fund commentary, anecdotes, books and profiles. Modeled on [warren-buffett-archive](https://github.com/dmarlin-umich/warren-buffett-archive).

**This is mostly an index, not a text dump.** Nearly everything Lynch has published is copyrighted or sits behind a paywall, so for those items the repo stores title, date, source URL, a short summary and at most one short quote (one or two sentences), never the text itself. Only one document is full text: the openly licensed Wikipedia article.

## Repository Statistics (compiled 2026-12-04)

- **Total entries:** 59 Markdown files (1 full text, 58 index entries)
- **Words in repo (entries as stored):** 7,662
- **Time span of sources:** 1987-2025 (Worth columns 1993-1999; the Wikipedia full text is a 2026 revision)
- **Verification:** every `source_url` was fetched with `curl` and returned HTTP 200 on 2026-12-04 (status recorded per entry in `CATALOG.json` as `verified_http_status`).
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json); browsable index: [`CATALOG.md`](CATALOG.md)

## Directory Structure

| Directory | Description | Span | Entries | Full text | Index-only |
| --- | --- | --- | ---: | ---: | ---: |
| [`01-interviews/`](01-interviews/) | Interviews (TV, print, podcast) | 1997-2025 | 2 | 0 | 2 |
| [`02-speeches-and-talks/`](02-speeches-and-talks/) | Speeches and Talks | 1994 | 1 | 0 | 1 |
| [`03-essays-and-columns/`](03-essays-and-columns/) | Essays, Columns and Stock-Picker Roundtables (1993-1999) | 1993-1999 | 43 | 0 | 43 |
| [`04-fund-letters-and-commentary/`](04-fund-letters-and-commentary/) | Fidelity Magellan Fund Letters and Commentary | 1987 | 1 | 0 | 1 |
| [`05-personal-anecdotes/`](05-personal-anecdotes/) | Personal Letters, Anecdotes and Stories | 1993-1998 | 6 | 0 | 6 |
| [`06-books/`](06-books/) | Lynch's Books (index only) and Recommended Reading | 1989-1996 | 3 | 0 | 3 |
| [`07-profiles/`](07-profiles/) | Profiles | 2007-2026 | 3 | 1 | 2 |

## Metadata Schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Peter Lynch"
date: "YYYY-MM-DD"        # YYYY-MM when only the month is known (see date_precision)
year: YYYY
category: "interview | speech | column | roundtable | fund-letter | anecdote | book-index | profile"
source: "Publisher or archive"
source_url: "https://..."
word_count: 123            # words in the stored file (index entries are short)
content_type: "index-entry | full-text"
---
```

## Coverage Gaps (honest accounting)

- **No Lynch-authored full text is included.** Worth columns, Frontline, press-club talks and fund letters are all copyrighted; they are indexed only.
- **Worth columns:** all 43 Lynch-authored columns and roundtables listed in the Bishop Rock Capital library (Jan 1993-Jun 1999) are indexed. The links are third-party-hosted PDF copies, not Worth's own site. His first column (Aug/Sep 1992) and any columns not in that library are not covered. One library item ("Winner's Curse", Feb 1999) was excluded because it was written by Michael Peltz, not Lynch.
- **Magellan shareholder letters (1977-1990):** only excerpts of the December 1987 letter were found publicly; no other Magellan letters or annual reports from Lynch's tenure were found online (EDGAR starts after he left).
- **Barron's Roundtables:** Lynch sat on the Barron's Roundtable (the 1992 session is described in *Beating the Street*), but no accessible, verifiable Barron's URL was found, so none are indexed.
- **Interviews and talks:** only three are indexed. Several others (e.g. a 1994 YouTube lecture, a 1997 C-SPAN keynote, a 1990 *Time* profile "The Wizard Bows Out") were located but their URLs did not return HTTP 200 to `curl` (403/406/blocked), so they were omitted per the verify-or-omit rule. There is likely more material (CNBC, Fortune, Money, NYT, Fidelity materials) not yet verified here.
- **Personal letters:** none found publicly. The anecdotes folder points to stories Lynch tells in the indexed interviews and columns.
- **Recommended books:** none listed, because no recommendation could be traced to a verifiable primary source. Aggregator "reading list" pages exist but were not treated as evidence.
- **Dates:** Worth entries use the month printed in the library listing; the Frontline entry uses the program's air date (Jan 14, 1997) although the interview was recorded earlier; the National Press Club date is as given by the transcript's title.

## Licensing

Repository structure, summaries and index notes are original. Short quotes are fair-use excerpts attributed to their sources. `07-profiles/2026-12-04-peter-lynch-wikipedia-article-full-text.md` is under CC BY-SA 4.0 (see its header for attribution). Corrections and additions with verified URLs are welcome.
