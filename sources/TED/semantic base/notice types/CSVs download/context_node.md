Master: `.agent/context_grid/context_node_master.md` (last master commit: 2026-12-20T17:42:11+01:00).

## CNT

| row_id | code_resource | description | imports_from | imported_by | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- | --- |

## CNTio

| row_id | code_resource | data_input | data_output |
| --- | --- | --- | --- |

## DNT

| row_id | data_resource | metadata | description | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/notice types/CSVs download/notices.csv` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | eForms notice subtypes with legal basis, form and notice types, document type, and description. High confidence from CSV and eForms reference. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `https://docs.ted.europa.eu/eforms/latest/reference/index.html` | [`sources/TED/semantic base/eForm Metadata Reference.md`] | TED eForms reference page linking downloadable field, notice subtype and business rule tables. High confidence from eForms reference notes. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/notice types/CSVs download/notices.csv` | unknown | unknown | `https://docs.ted.europa.eu/eforms/latest/reference/index.html` DNTdown[1] | download_url |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `https://docs.ted.europa.eu/eforms/latest/reference/index.html` | unknown | unknown | `sources/TED/semantic base/notice types/CSVs download/notices.csv` DNTup[1] |
