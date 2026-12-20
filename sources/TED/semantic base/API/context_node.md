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
| 1 | `sources/TED/semantic base/API/List_of_search_fields.csv` | [`sources/TED/semantic base/API/data_asset_TED_API.md`] | TED search-field names, aliases and cited eForms SDK references. High confidence from CSV and API notes. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `https://docs.ted.europa.eu/ODS/latest/reuse/field-list.html` | [`sources/TED/semantic base/API/data_asset_TED_API.md`] | TED search-field and alias catalogue with eForms SDK references. High confidence from repository API notes. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/API/List_of_search_fields.csv` | unknown | unknown | `https://docs.ted.europa.eu/ODS/latest/reuse/field-list.html` DNTdown[2] | download_url |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/API/List_of_search_fields.csv` | `sources/TED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/TED/semantic base/semantic_base.csv` DNTup[1] |
| 2 | `https://docs.ted.europa.eu/ODS/latest/reuse/field-list.html` | unknown | unknown | `sources/TED/semantic base/API/List_of_search_fields.csv` DNTup[1] |
