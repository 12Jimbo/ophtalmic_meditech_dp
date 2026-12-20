Master: `.agent/context_grid/context_node_master.md` (last master commit: 2026-12-20T17:42:11+01:00).

## CNT

| row_id | code_resource | description | imports_from | imported_by | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field semantics/web scrape/scrape_business_terms.py` | Scrapes TED business terms and exports their identifiers, group paths and data types. | none | none | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` | Scrapes the TED codelist index and detail pages to export list metadata and English code labels. | none | none | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## CNTio

| row_id | code_resource | data_input | data_output |
| --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field semantics/web scrape/scrape_business_terms.py` | `https://docs.ted.europa.eu/eforms/latest/reference/business-terms/index.html` | `sources/TED/semantic base/field semantics/web scrape/business_terms.csv` DNTup[1] |
| 2 | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` | `sources/TED/semantic base/field semantics/web scrape/codelists.csv` DNTup[2] |
| 3 | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` | `sources/TED/semantic base/field semantics/web scrape/codelist_codes.csv` DNTup[3] |

## DNT

| row_id | data_resource | metadata | description | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field semantics/web scrape/business_terms.csv` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms business terms with identifiers, group ID and name paths, descriptions and data types. High confidence from CSV and scraper. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/TED/semantic base/field semantics/web scrape/codelists.csv` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms codelists with descriptions, versions, relationships, field usage and vocabulary links. High confidence from CSV and scraper. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 3 | `sources/TED/semantic base/field semantics/web scrape/codelist_codes.csv` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | Codes and English labels indexed by TED eForms codelist ID. High confidence from CSV and scraper. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 4 | `https://docs.ted.europa.eu/eforms/latest/reference/business-terms/index.html` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms Business Terms reference page used to export business terms. High confidence from scraper and eForms reference. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 5 | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms codelist index and detail pages used to export list metadata and code labels. High confidence from scraper and saved source URLs. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field semantics/web scrape/business_terms.csv` | `sources/TED/semantic base/field semantics/web scrape/scrape_business_terms.py` CNTio[1] | code file (Python script) | `https://docs.ted.europa.eu/eforms/latest/reference/business-terms/index.html` DNTdown[1] | scraped_pages_group |
| 2 | `sources/TED/semantic base/field semantics/web scrape/codelists.csv` | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` CNTio[2] | code file (Python script) | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` DNTdown[2] | scraped_pages_group |
| 3 | `sources/TED/semantic base/field semantics/web scrape/codelist_codes.csv` | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` CNTio[3] | code file (Python script) | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` DNTdown[3] | scraped_pages_group |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `https://docs.ted.europa.eu/eforms/latest/reference/business-terms/index.html` | `sources/TED/semantic base/field semantics/web scrape/scrape_business_terms.py` | code file (Python script) | `sources/TED/semantic base/field semantics/web scrape/business_terms.csv` DNTup[1] |
| 2 | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` | code file (Python script) | `sources/TED/semantic base/field semantics/web scrape/codelists.csv` DNTup[2] |
| 3 | `https://docs.ted.europa.eu/eforms/latest/reference/code-lists/` | `sources/TED/semantic base/field semantics/web scrape/scrape_codelists.py` | code file (Python script) | `sources/TED/semantic base/field semantics/web scrape/codelist_codes.csv` DNTup[3] |
