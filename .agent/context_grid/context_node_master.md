
MASTER CONTEXT NODE
This document defines the table schemas and field rules for context_node.md files, aka context nodes.
The "current folder" is the folder containing the instantiated context node.


# Context Node
Each folder has at most one context node, storing metadata about files in that folder.
- `*resource` can identify:
  - code resource: a code file by its repository-relative path
  - data resource: a data file by its repository-relative path OR a url (API endpoint url, download url, scraping url...)
- a resource's context node is the context node in the resource's path, if it exists
- Context tables, aka CT, are tables written in context nodes
  - Each CT must have a `*resource` field: each CT record relates to a resource
  - The `*resource` field cannot be null
- a bundle in CTx is a subset of rows of CTx
- resource_x CT_x bundle is the CT_x bundle where `*resource` = resource_x
  - a bundle is represented as a triplet (resource_x, CT_x, list of record keys)
- Keys: each table declares exactly one key, which may be composed of multiple fields. The key:
  - Must have the `*resource` field as a key component
  - Must be unique within the table
  - conflicting descriptions for one key require resolution

## Field types:
- Simple fields: if a field has no specified type, it's assumed to be a simple field
- Metadata fields: they describe events of resource content editing, rather than describing the resopurce content itself
  - Metadata fields not refresh if the record update included only edits to the following fields, unless otherwise stated in the field definition:
    - Metadata fields
    - Any component of a key field
    - Female vertexes
- Record pointers to a target vertex include the following fields:
    - a target context node path
    - a taget NT
    - a target record key
- Vertex fields record comma separated lists of record pointers
  - if a vertex is an end vertex, its value can be recorded in a pointer's dedicated field; end vertexes initialize to empty unless otherwise stated in their definition
  - if a vertex is a satart vertex, its definition must include:
    - how to populate a comma separated list of record pointers
    - a coupled end vertex in target NT
    - a definition of edge between two vertexes
    - an edge growth protocol
    - an edge cutting protocol


# Code Node Tables (CNTs)
Code files can have CNT records.

## CNT
CNT records describe a code file dependencies and functionality.
Key: `(resource)`.

| code_resource | description | imports_from | imported_by | updated_at | update_n |
| --- | --- | --- | --- | --- | --- |
| `build.py` | Cleans the raw dataset. | none | none | `2026-10-08T08:34:00+02:00` | 1 |
| `report.ipynb` | Analyses the cleaned dataset. | none | none | `2026-10-08T08:34:00+02:00` | 1 |


### CNT Field Rules:
- `code_resource`: identifies a code file
- `description`: a summary description of the resource
  - under 150 characters
  - can be empty
  - must be assigned a value based exclusively on resource content
- `imports_from`: represents the list of code files imported by `code_resource`. It is a start vertex listing pointers to the imported code files NT records:
    - listed pointers are derived from each imported code file:
      - target path: imported code folder path
      - target table: CNT
      - target key: imported code file derived `code_resource` value
    - coupled end vertex: `imported_by`
    - An edge exists of vertexes CNT_1.record_x.`imports_from` and CNT_2.record_y.`imported_by` if both are met:
      - CNT_1.record_x.`imports_from` includes a pointer to CNT_2.record_y
      - CNT_2.record_y.`imported_by`  includes a pointer to CNT_1.record_x
    - Edge growth from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by`, for a listed pointer: 
      - If the target does not have a record for the target key, create it according to CNT rules applied to the imported `code_resource`
      - If target has a record for the target key, add a pointer to CNT_1.`code_resource` to CNT2.`imported_by` unless already listed
      - If 'none' is listed in target and is not the only element, remove it from the list
      - Verify that an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by` exists
    - Cutting an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by`, for a listed pointer, if it exists:
      - remove the pointer to CNT_1.record_x from CNT2.`imported_by`
      - remove the pointer to CNT_2.record_y from CNT1.`imports_from`
      - if CNT_2.record_y.`imported_by` is empty, assign it the value 'none'
      - Verify that an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by` does not exist
- `imported_by`: is the end vertex of CNT `imports_from`, and it lists code resources that import the current record `code_resource` 
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field
- `update_n`: starts at 1 upon record creation, and increases by 1 every time the record is updated
  - is a metadata field

## CNTio
A CNTio record identifies a data stream within the processing logic of a code file. A stream is identified by a data input the resource consumes to produce a data output.
Key: `(code_resource, data_input, data_output)`.
CNTio must have exactely one record for each identifiable stream in each CNT resource.
The CNTio resource flow of code_resource_x is the set of all CNTio records where `code_resource` = code_resource_x.

| code_resource | data_input | data_output | updated_at | update_n |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `build.py` | [`raw.csv`] | [`clean.csv`] | `2026-10-08T08:34:00+02:00` | 1 |
| `report.ipynb` | [`clean.csv`] | [`silver_a.csv`, `silver_b.csv`] | `2026-10-08T08:34:00+02:00` | 1 |


### CNTio Field Rules:
- `code_resource`: identifies a code file
- `data_input`: a data resource that `code_resource` consumes to write to `data_output`
- `data_output`: represents a data resource that `code_resource` writes to, by consuming the `data_input` in the current record. It is a start vertex listing a single pointer to a data resource record:
    - pointers list:
      - only one value per record can be listed
      - target path: data output folder path
      - target table: DNTup
      - target key: DNTup.`(data_resource, writer, data_source)` = CNTio.`(data_output, code_resource, data_input)`
    - coupled end vertex: `writer`
    - An edge exists of vertexes CNTio.record_x.`data_output` and DNTup.record_y.`writer` if both are met:
      - CNTio.record_x.`data_output` includes a pointer to DNTup.record_y
      - DNTup.record_y.`writer`      includes a pointer to CNTio.record_x
    - Edge growth from a CNTio record to a DNTup record:
      If the generated key is absent in target table:
      - create a new record using the generated key
      - assign value to remaining DNTup fields according to DNTup field rules
      Else, continue
      - Verify that the generated edge exists
    - Cutting an edge from CNTio record_x to DNTup record_y, if it exists:
      - Delete record_y
      - Note: edge cutting is presumably followed by either deletion of record_x, or editing of record_x and edge regrowth
      - Verify that the cut edge does not exist
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field
- `update_n`: starts at 1 upon record creation, and increases by 1 every time the record is updated
  - is a metadata field

# Data Node Tables (DNTs)
Data files can have DNT records.

## DNT
A DNT record describes a single data resource content.
Key: `(resource)`.

| data_resource | metadata | description |
| --- | --- | --- |
| `raw.csv` | [`metadata_1.csv`,`metadata_2.csv`] | `raw customer data. Source: downloaded doc -> confidence: high` | 
| `clean.csv` | [`meta_clean_1.csv`,`schema_1.csv`] | `cleaned customer data. Source: guess based on file name -> confidence: low` | 

### DNT Field Rules
- `data_resource`: a data file
- `metadata`: the list of known metadata files relative to the resource
- `description`: a summary description of the resource
  - includes confidence and source of the description
  - the resource content can be read to assign value to the description, up to 100 rows
  - resource related known documentation or metadata files (can call for user confirmation)
  - under 250 characters

## DNTup
A DNTup record identifies a data upstream that contributes to the data in the resource. A stream is identified by a writer processing a data source to write to the data resource.
Key: `(data_resource, writer, data_source)`.
DNTup must have exactely one record for each writer that has ever contributed to the data resource.
The CNTup resource flow of data_resource_x is the set of all CNTio records where `data_resource` = data_resource_x.


| data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- |
| `raw.csv` | Aldo Mulone | human analyst | `https://example.org/raw.csv` | download_url |
| `clean.csv` | `build.py` | code file | `raw.csv` | repository_file |

### DNTul Field Rules:
- `data_resource`: identifies a data file
- `writer`: the agent, code file, or person directly writing to the resource. It is assigned value differently depending on the nature of the writer:
  - initialized to 'unknown' if a writer cannot be attributed
  - code file -> `writer` is a prolific female vertex coupled with CNTio `data_output`.
              -> generated keys: one for each CNTio record of writer, as:
                 `(resource, writer = CNTio.resource, data_source = CNTio.data_input)` IF resource == CNTio.data_output
  - agent -> agent name
  - skill -> skill name
  - human -> personal name, with fallback on 'User'
  - if writer is not a code file -> writer can be attributed using: 
    - session context at the time of record writing, if it's the same session in which the resource has been created or edited
    - human suggestion (if no automated option is available, or for confirmation)
- `writer_type` = 'code file' | 'agent' | 'agent skill' | 'human'. If another kind is needed, state it explicitly rather than misclassifying it.
  - specifiers: each writer type can be concatenated to one or more of its specifiers if known
    - `code file`: python script, sql script, notebook... 
    - `agent`: 'codex', 'claude'...
    - `human`: use the human's role, like 'data engineer'
- `data_source`: the data source (or grouped data sources) the writer has directly consumed to produce the data file.
  - `data_source` is a male vertex coupled with DNTdl `data_sink`
  - It is assigned value differently depending on the nature of the source:
    - API call  -> endpoint url
    - Download  -> download page url
    - Scrape    -> grouped data sources: the longest common starting string of all scraped pages urls; it must contain at least the domain; group of pages with distinct domains will constitute different records in the DNTul
    - data file in repository -> resource
    - Synthetic -> 'none'
  - If writer is:
    - a code file -> data source has to be determined based exclusively on writer's code content
    - not a code file or undetermined -> data source can be retrieved from: 
      - session context at the time of record writing, if it's the same session in which the resource has been written to
      - resource related known documentation or metadata files
      - skill specifications
      - human suggestion (if no automated option is available, or for confirmation)
      - if no data source can be determined, assing 'unknown'
- `source_type` = 'repository_file' | 'download_url' | 'api_endpoint' | 'scraped_pages_group' | 'synthetic'. If another kind is needed, state it explicitly rather than misclassifying it.

## DNTdl
DNTdl is the DNT recording the data file downstream lineage and processing.
Each row records the downstream data dependency of the resource.
Key: `(resource, reader, data_sink)`.

| resource | reader | reader_type | data_sink |
| --- | --- | --- |
| `raw.csv` | `build.py` | `clean.csv` |
| `raw.csv` | `build.py` | `data_quality.csv` |
| `clean.csv` | `clean.py` | `silver_a.csv` |
| `clean.csv` | `refurbish.py` | `silver_b.csv` |

### DNTdl Field Rules:
- `resource`: identifies a data file
- `reader`: the agent, code file, or person directly reading from the resource to write to the data sink
- `data_sink`: the resource is a data source to the data_sink through a DNTul writer of data_sink
  - is a prolific female vertex coupled with DNTul `data_source`
  - generated keys: `(resource = DNTul.data_source, reader = DNTul.writer, data_sink = DNTul.resource)` IF writer is a code file
  - is assgned empty upon initialization
  - note the `writer_type` recorded for reader = DNTul.writer
- `reader_type`: DNTul `writer_type` noted above  
