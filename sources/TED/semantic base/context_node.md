Master: `.agent/context_grid/context_node_master.md` (last master commit: 2026-12-20T17:42:11+01:00).

## CNT

| row_id | code_resource | description | imports_from | imported_by | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/semantic_base_builder.py` | Joins TED search fields to eForms SDK metadata and exports the field map and its column definitions. | none | `sources/TED/semantic base/semantic_base_exploration.ipynb` CNT[2] | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/TED/semantic base/semantic_base_exploration.ipynb` | Explores TED field hierarchies and relationships among search fields, SDK fields, business terms and codelists with the shared builder. | `sources/TED/semantic base/semantic_base_builder.py` CNT[1] | none | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## CNTio

| row_id | code_resource | data_input | data_output |
| --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/semantic_base_builder.py` | `sources/TED/semantic base/API/List_of_search_fields.csv` | `sources/TED/semantic base/semantic_base.csv` DNTup[1] |
| 2 | `sources/TED/semantic base/semantic_base_builder.py` | `sources/TED/semantic base/field semantics/CSVs download/fields.csv` | `sources/TED/semantic base/semantic_base.csv` DNTup[2] |
| 3 | `sources/TED/semantic base/semantic_base_builder.py` | none | `sources/TED/semantic base/semantic_base_metadata.csv` DNTup[3] |

## DNT

| row_id | data_resource | metadata | description | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- |
| 3 | `sources/TED/semantic base/semantic_base.csv` | [`sources/TED/semantic base/semantic_base_metadata.csv`, `sources/TED/semantic base/API/data_asset_TED_API.md`] | TED search fields joined to individual normalized eForms SDK references and SDK field metadata, retaining unmatched references. High confidence from CSV and builder. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 4 | `sources/TED/semantic base/semantic_base_metadata.csv` | [`sources/TED/semantic base/API/data_asset_TED_API.md`] | Column definitions, source locators, derivations and nullability for the TED field map. High confidence from CSV and builder. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/TED/semantic base/semantic_base.csv` | `sources/TED/semantic base/semantic_base_builder.py` CNTio[1] | code file (Python script) | `sources/TED/semantic base/API/List_of_search_fields.csv` DNTdown[1] | repository_file |
| 2 | `sources/TED/semantic base/semantic_base.csv` | `sources/TED/semantic base/semantic_base_builder.py` CNTio[2] | code file (Python script) | `sources/TED/semantic base/field semantics/CSVs download/fields.csv` DNTdown[1] | repository_file |
| 3 | `sources/TED/semantic base/semantic_base_metadata.csv` | `sources/TED/semantic base/semantic_base_builder.py` CNTio[3] | code file (Python script) | none | synthetic |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
