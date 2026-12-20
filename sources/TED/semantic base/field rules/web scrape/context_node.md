Master: `.agent/context_grid/context_node_master.md` (last master commit: 2026-12-20T17:42:11+01:00).

## CNT

| row_id | code_resource | description | imports_from | imported_by | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` | Scrapes universal TED business rules and optionally exports rules for requested notice subtypes. | none | none | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## CNTio

| row_id | code_resource | data_input | data_output |
| --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/index.html` | `sources/TED/semantic base/field rules/web scrape/business_rules_universal.csv` DNTup[1] |
| 2 | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/` | `sources/TED/semantic base/field rules/web scrape/business_rules_specific.csv` DNTup[2] |

## DNT

| row_id | data_resource | metadata | description | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field rules/web scrape/business_rules_universal.csv` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | Universal TED eForms validation rules with rule type, business-rule ID, field, details and severity. High confidence from CSV and scraper. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/index.html` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms Business Rules index used to scrape universal rules and discover subtype pages. High confidence from scraper and eForms reference. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 3 | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms Business Rules index and linked subtype pages used for optional subtype-specific exports. High confidence from scraper declarations. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/field rules/web scrape/business_rules_universal.csv` | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` CNTio[1] | code file (Python script) | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/index.html` DNTdown[1] | scraped_pages_group |
| 2 | `sources/TED/semantic base/field rules/web scrape/business_rules_specific.csv` | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` CNTio[2] | code file (Python script) | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/` DNTdown[2] | scraped_pages_group |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/index.html` | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` | code file (Python script) | `sources/TED/semantic base/field rules/web scrape/business_rules_universal.csv` DNTup[1] |
| 2 | `https://docs.ted.europa.eu/eforms/latest/reference/business-rules/` | `sources/TED/semantic base/field rules/web scrape/scrape_business_rules.py` | code file (Python script) | `sources/TED/semantic base/field rules/web scrape/business_rules_specific.csv` DNTup[2] |
