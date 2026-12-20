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
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` | [`sources/EUDAMED/semantic base/technical documentation/README.md`] | English EMDN 2026 nomenclature with device categories, classification codes and terms. High confidence from CSV and technical documentation inventory. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `https://webgate.ec.europa.eu/dyna2/emdn/M90#title` | [`sources/EUDAMED/semantic base/technical documentation/README.md`] | European Commission EMDN download browser linked from the project source inventory. High confidence from technical documentation inventory. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` | unknown | unknown | `https://webgate.ec.europa.eu/dyna2/emdn/M90#title` DNTdown[2] | download_url |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/field_values.csv` DNTup[13] |
| 2 | `https://webgate.ec.europa.eu/dyna2/emdn/M90#title` | unknown | unknown | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` DNTup[1] |
