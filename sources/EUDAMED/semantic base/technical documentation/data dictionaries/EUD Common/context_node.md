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
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` | [`sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Introduction.md`] | Reusable common entity fields and definitions in the EUDAMED EUD Common Entities data dictionary. High confidence from CSV and workbook introduction. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Data Dictionary Fields.csv` | [`sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Introduction.md`] | Legend for the field-definition columns and conventions in the EUDAMED EUD Common Entities data dictionary. High confidence from CSV and workbook introduction. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 3 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Entities.csv` | [`sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Introduction.md`] | Entity inventory and descriptions in the EUDAMED EUD Common Entities data dictionary. High confidence from CSV and workbook introduction. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 4 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Version history.csv` | [`sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Introduction.md`] | Workbook revision history in the EUDAMED EUD Common Entities data dictionary. High confidence from CSV and workbook introduction. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 5 | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` | [`sources/EUDAMED/semantic base/technical documentation/README.md`] | EUDAMED technical documentation page linking workbooks for the local data-dictionary sheet exports. High confidence from technical documentation inventory. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` | unknown | unknown | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` DNTdown[2] | download_url |
| 2 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Data Dictionary Fields.csv` | unknown | unknown | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` DNTdown[3] | download_url |
| 3 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Entities.csv` | unknown | unknown | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` DNTdown[4] | download_url |
| 4 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Version history.csv` | unknown | unknown | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` DNTdown[5] | download_url |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[5] |
| 2 | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` | unknown | unknown | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` DNTup[1] |
| 3 | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` | unknown | unknown | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Data Dictionary Fields.csv` DNTup[2] |
| 4 | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` | unknown | unknown | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Entities.csv` DNTup[3] |
| 5 | `https://webgate.ec.europa.eu/eudamed-help/en/documentation/technical-documentation.html` | unknown | unknown | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Version history.csv` DNTup[4] |
