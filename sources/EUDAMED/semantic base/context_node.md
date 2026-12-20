Master: `.agent/context_grid/context_node_master.md` (last master commit: 2026-12-20T17:42:11+01:00).

## CNT

| row_id | code_resource | description | imports_from | imported_by | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | Reads EUDAMED Swagger, sample CSVs and dictionaries, then exports a reviewed field map, value catalogue and column definitions. | none | none | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## CNTio

| row_id | code_resource | data_input | data_output |
| --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api actors.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[1] |
| 2 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api reference.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[2] |
| 3 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api udi.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[3] |
| 4 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/ACT/ACT - data dictionary-Actor.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[4] |
| 5 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[5] |
| 6 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD BASIC UDI.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[6] |
| 7 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD UDI-DI.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[7] |
| 8 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD BASIC UDI_SPP.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[8] |
| 9 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD Legacy Devices.csv` | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[9] |
| 10 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api actors.csv` | `sources/EUDAMED/semantic base/field_values.csv` DNTup[10] |
| 11 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api reference.csv` | `sources/EUDAMED/semantic base/field_values.csv` DNTup[11] |
| 12 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/data samples/eudamed api udi.csv` | `sources/EUDAMED/semantic base/field_values.csv` DNTup[12] |
| 13 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` | `sources/EUDAMED/semantic base/field_values.csv` DNTup[13] |
| 14 | `sources/EUDAMED/semantic base/semantic_base_builder.py` | none | `sources/EUDAMED/semantic base/semantic_base_metadata.csv` DNTup[14] |

## DNT

| row_id | data_resource | metadata | description | updated_at | validated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/semantic_base.csv` | [`sources/EUDAMED/semantic base/semantic_base_metadata.csv`, `sources/EUDAMED/semantic base/README.md`, `sources/EUDAMED/semantic base/user guides/data exchange/swagger.yaml`, `sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`, `sources/EUDAMED/semantic base/user guides/modules/Legacy Devices - user guide.pdf`, `sources/EUDAMED/semantic base/user guides/modules/UDI Devices - user guide.pdf`, `sources/EUDAMED/semantic base/device registration guides/md_eudamed-udi-concept_en.pdf`, `sources/EUDAMED/semantic base/device registration guides/md_eudamed-devices_en.pdf`, `sources/EUDAMED/semantic base/technical documentation/Business rules and enumerations/EUD - enumerations.pdf`] | Reviewed EUDAMED request parameters and response fields with definitions, dictionary candidates and mapping evidence. High confidence from CSV and builder. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/EUDAMED/semantic base/field_values.csv` | [`sources/EUDAMED/semantic base/semantic_base_metadata.csv`, `sources/EUDAMED/semantic base/README.md`, `sources/EUDAMED/semantic base/user guides/data exchange/swagger.yaml`, `sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`, `sources/EUDAMED/semantic base/technical documentation/Business rules and enumerations/ACT - enumerations.pdf`, `sources/EUDAMED/semantic base/technical documentation/Business rules and enumerations/UDI Devices - enumerations.pdf`] | Observed, reference-listed and allowed EUDAMED field values with labels, scope and source locators. High confidence from CSV and builder. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 3 | `sources/EUDAMED/semantic base/semantic_base_metadata.csv` | [`sources/EUDAMED/semantic base/README.md`] | Column definitions, nullability, derivations and key roles for the EUDAMED field map and values catalogue. High confidence from CSV and builder. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[1] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api actors.csv` DNTdown[1] | repository_file |
| 2 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[2] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api reference.csv` DNTdown[2] | repository_file |
| 3 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[3] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api udi.csv` DNTdown[3] | repository_file |
| 4 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[4] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/ACT/ACT - data dictionary-Actor.csv` DNTdown[1] | repository_file |
| 5 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[5] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EUD Common/EUD - data dictionary-Common Entities.csv` DNTdown[1] | repository_file |
| 6 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[6] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD BASIC UDI.csv` DNTdown[1] | repository_file |
| 7 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[7] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD UDI-DI.csv` DNTdown[2] | repository_file |
| 8 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[8] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD BASIC UDI_SPP.csv` DNTdown[3] | repository_file |
| 9 | `sources/EUDAMED/semantic base/semantic_base.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[9] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/UID Devices/UDI Devices - data dictionary-DD Legacy Devices.csv` DNTdown[4] | repository_file |
| 10 | `sources/EUDAMED/semantic base/field_values.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[10] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api actors.csv` DNTdown[4] | repository_file |
| 11 | `sources/EUDAMED/semantic base/field_values.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[11] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api reference.csv` DNTdown[5] | repository_file |
| 12 | `sources/EUDAMED/semantic base/field_values.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[12] | code file (Python script) | `sources/EUDAMED/data samples/eudamed api udi.csv` DNTdown[6] | repository_file |
| 13 | `sources/EUDAMED/semantic base/field_values.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[13] | code file (Python script) | `sources/EUDAMED/semantic base/technical documentation/data dictionaries/EMDN/EMDN v2026_EN.csv` DNTdown[1] | repository_file |
| 14 | `sources/EUDAMED/semantic base/semantic_base_metadata.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` CNTio[14] | code file (Python script) | none | synthetic |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
