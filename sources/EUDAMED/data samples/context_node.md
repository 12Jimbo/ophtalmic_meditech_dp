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
| 1 | `sources/EUDAMED/data samples/eudamed api actors.csv` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`] | Sample EUDAMED actor export with identifiers, roles, status and country fields. High confidence from CSV and Public API guide. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 2 | `sources/EUDAMED/data samples/eudamed api reference.csv` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`] | Sample EUDAMED reference export with IDs, categories, languages and localized labels. High confidence from CSV and Public API guide. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 3 | `sources/EUDAMED/data samples/eudamed api udi.csv` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`] | Sample EUDAMED device export with UDI, trade names, manufacturer references and device attributes. High confidence from CSV and Public API guide. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 4 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/actors` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`, `sources/EUDAMED/semantic base/user guides/data exchange/swagger.yaml`] | EUDAMED Public API endpoint for actors CSV responses. High confidence from notebook declarations and Swagger. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 5 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/reference` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`, `sources/EUDAMED/semantic base/user guides/data exchange/swagger.yaml`] | EUDAMED Public API endpoint for reference CSV responses. High confidence from notebook declarations and Swagger. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |
| 6 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/udi` | [`sources/EUDAMED/semantic base/user guides/data exchange/Public API - user guide.pdf`, `sources/EUDAMED/semantic base/user guides/data exchange/swagger.yaml`] | EUDAMED Public API endpoint for UDI CSV responses. High confidence from notebook declarations and Swagger. | 2026-12-20T18:21:12+01:00 | 2026-12-20T18:21:12+01:00 |

## DNTup

| row_id | data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/data samples/eudamed api actors.csv` | unknown | unknown | `https://api.datalake.sante.service.ec.europa.eu/eudamed/actors` DNTdown[7] | api_endpoint |
| 2 | `sources/EUDAMED/data samples/eudamed api reference.csv` | unknown | unknown | `https://api.datalake.sante.service.ec.europa.eu/eudamed/reference` DNTdown[8] | api_endpoint |
| 3 | `sources/EUDAMED/data samples/eudamed api udi.csv` | unknown | unknown | `https://api.datalake.sante.service.ec.europa.eu/eudamed/udi` DNTdown[9] | api_endpoint |

## DNTdown

| row_id | data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- | --- |
| 1 | `sources/EUDAMED/data samples/eudamed api actors.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[1] |
| 2 | `sources/EUDAMED/data samples/eudamed api reference.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[2] |
| 3 | `sources/EUDAMED/data samples/eudamed api udi.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/semantic_base.csv` DNTup[3] |
| 4 | `sources/EUDAMED/data samples/eudamed api actors.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/field_values.csv` DNTup[10] |
| 5 | `sources/EUDAMED/data samples/eudamed api reference.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/field_values.csv` DNTup[11] |
| 6 | `sources/EUDAMED/data samples/eudamed api udi.csv` | `sources/EUDAMED/semantic base/semantic_base_builder.py` | code file (Python script) | `sources/EUDAMED/semantic base/field_values.csv` DNTup[12] |
| 7 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/actors` | unknown | unknown | `sources/EUDAMED/data samples/eudamed api actors.csv` DNTup[1] |
| 8 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/reference` | unknown | unknown | `sources/EUDAMED/data samples/eudamed api reference.csv` DNTup[2] |
| 9 | `https://api.datalake.sante.service.ec.europa.eu/eudamed/udi` | unknown | unknown | `sources/EUDAMED/data samples/eudamed api udi.csv` DNTup[3] |
