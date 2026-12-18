
# MASTER CONTEXT NODE
This document defines the table schemas and field rules for context_node.md files, aka context nodes.
The "current folder" is the folder containing the instantiated context node. 

# Nodes and Edges
Context nodes can contain references to each others, thus forming edges between nodes. Edges are meant to ease navigation from node to node, thus forming a context node grid.
Detailed rules for edge generation and managment are in the edge manager: `.agent\context_grid\context_edge_manager.md`.

# Context Node
Each folder has at most one context node, storing metadata about files in that folder.
- `*resource` can identify:
  - code resource: a code file by its repository-relative path
  - data resource: a data file by its repository-relative path OR a url (API endpoint url, download url, scraping url...)
- a resource's context node is the context node in the resource's path, if it exists
- resource attributes:
  - resource.name:
    - the file name with extension for file resources
    - fallback on the resource value for non file resources
  - resource.path:
    - the folder path for file resources
    - fallback on the resource value for non file resources
- Context tables, aka CT, are tables written in context nodes
  - Each CT must have a `*resource` field: each CT record relates to a resource
  - The `*resource` field cannot be null
- Keys: each table declares exactly one key, which may be composed of multiple fields. The key:
  - Must have the `*resource.name` field as a key component
  - Must be unique within the table
  - conflicting descriptions for one key require resolution

## Field types:
- Simple fields: if a field has no specified type, it's assumed to be a simple field
- Metadata fields: they describe events of resource content editing, rather than describing the resopurce content itself
  - Metadata fields not refresh if the record update included only edits to the following fields, unless otherwise stated in the field definition:
    - Metadata fields
    - Any component of a key field
    - end vertexes
- Record pointers to a target end vertex include path, NT, and key fields organized in the following format:
    - line 1: 'taget node folder path' + 'NT name' + ':'
    - line 2: 'target record key'
- Pointer attributes:
  - `pointer.resource` is the resource name in target record key, concatenated with its target node folder path for file resources
- Vertex fields record comma separated lists of record pointers
  - end vertexes
    - end vertexes initialize to empty unless otherwise stated in their definition
    - an end vertex must be defined as coupled to a start vertex
  - satart vertexes
    its definition must include:
    - how to populate a comma separated list of record pointers
    - a coupled end vertex in target NT
    - a definition of edge between two vertexes
    - protocols in the edge manager for:
      - edge growth
      - edge cutting
      - record creation
      - adding, removing, or editing a pointer in the vertex
      - record deletion


# Code Node Tables (CNTs)
Code files can have CNT records.

## CNT
CNT records describe a code file dependencies and functionality.

Key: `code_resource.name`.

| code_resource | description | imports_from | imported_by | updated_at | update_n |
| --- | --- | --- | --- | --- | --- |
| `src/build.py` | Cleans the raw dataset. | none | `src CNT:`<br>`report.ipynb` | `2026-10-08T08:34:00+02:00` | 1 |
| `src/report.ipynb` | Uses src/build.py to prepare two outputs from the cleaned dataset. | `src CNT:`<br>`build.py` | none | `2026-10-08T08:34:00+02:00` | 1 |


### CNT Field Rules:
- `code_resource`: identifies a code file
- `description`: a summary description of the resource
  - under 150 characters
  - can be empty
  - must be assigned a value based exclusively on resource content
- `imports_from`: represents the list of code files imported by `code_resource`. It is a start vertex listing pointers to the imported code files NT records:
    - listed pointers are derived from each imported code file:
      - target table: CNT
      - target key: imported code file derived `code_resource` value
    - coupled end vertex: `imported_by`
    - An edge exists of vertexes CNT_1.record_x.`imports_from` and CNT_2.record_y.`imported_by` if both are met:
      - CNT_1.record_x.`imports_from` includes a pointer to CNT_2.record_y
      - CNT_2.record_y.`imported_by`  includes a pointer to CNT_1.record_x
- `imported_by`: is the end vertex of CNT `imports_from`, and it lists code resources that import the current record `code_resource` 
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field
- `update_n`: starts at 1 upon record creation, and increases by 1 every time the record is updated
  - is a metadata field

## CNTio
A CNTio record identifies a data stream within the processing logic of a code file. A stream is identified by a data input the resource consumes to produce a data output.

Key: `data_input --|code_resource.name|--> data_output.resource`.

CNTio must have exactely one record for each identifiable stream in each CNT resource.
The CNTio resource flow of code_resource_x is the set of all CNTio records where `code_resource` = code_resource_x.

| code_resource | data_input | data_output | updated_at | update_n |
| --- | --- | --- | --- | --- |
| `src/build.py` | `data/raw.csv` | `data DNTup:`<br>`data/raw.csv --\|src/build.py\|--> clean.csv` | `2026-10-08T08:34:00+02:00` | 1 |
| `src/report.ipynb` | `data/clean.csv` | `data DNTup:`<br>`data/clean.csv --\|src/report.ipynb\|--> silver_a.csv` | `2026-10-08T08:34:00+02:00` | 1 |
| `src/report.ipynb` | `data/clean.csv` | `data DNTup:`<br>`data/clean.csv --\|src/report.ipynb\|--> silver_b.csv` | `2026-10-08T08:34:00+02:00` | 1 |


### CNTio Field Rules:
- `code_resource`: identifies a code file
- `data_input`: a data resource that `code_resource` consumes to write to `data_output`
- `data_output`: represents a data resource that `code_resource` writes to, by consuming the `data_input` in the current record. It is a start vertex listing a single pointer to a data resource record:
  - pointers list:
    - only one value per record can be listed
    - target table: DNTup
    - target node path: data output node path
    - target key:
      
      DNTup.data_resource = CNTio.data_output.resource
      
      DNTup.writer: derive from current record path, current table, current record key
      
      DNTup.data_source = CNTio.data_input
  - coupled end vertex: `writer`
  - An edge exists of vertexes CNTio.record_x.`data_output` and DNTup.record_y.`writer` if both ends are met:
    - CNTio.record_x.`data_output` includes a pointer to DNTup.record_y
    - DNTup.record_y.`writer`      includes a pointer to CNTio.record_x
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field
- `update_n`: starts at 1 upon record creation, and increases by 1 every time the record is updated
  - is a metadata field

# Data Node Tables (DNTs)
Data files can have DNT records.

## DNT
A DNT record describes a single data resource content.

Key: `data_resource.name`.

| data_resource | metadata | description |
| --- | --- | --- |
| `data/seed.csv` | [] | Source customer records. Source: User; confidence: high. |
| `data/raw.csv` | [] | Customer records prepared from data/seed.csv by Aldo Mulone. Source: User; confidence: high. |
| `data/clean.csv` | [] | Cleaned customer records. Source: src/build.py; confidence: high. |
| `data/silver_a.csv` | [] | First output derived from data/clean.csv. Source: src/report.ipynb; confidence: high. |
| `data/silver_b.csv` | [] | Second output derived from data/clean.csv. Source: src/report.ipynb; confidence: high. |

### DNT Field Rules
- `data_resource`: identifies a data file
- `metadata`: the list of known metadata files relative to the resource
- `description`: a summary description of the resource
  - includes confidence and source of the description
  - the resource content can be read to assign value to the description, up to 100 rows
  - resource related known documentation or metadata files (can call for user confirmation)
  - under 250 characters

## DNTup
A DNTup record identifies for a given data resource its data upstream. A stream is identified by a writer processing a data source to write to the data resource.
writer_key: writer.resource IF writer_type = 'code file' ELSE writer;

Key: `data_source.resource --|writer_key|--> data_resource.name`.

The DNTup data resource flow of data_resource_x is the set of all DNTup records where `data_resource` = data_resource_x.


| data_resource | writer | writer_type | data_source | source_type |
| --- | --- | --- | --- | --- |
| `data/raw.csv` | Aldo Mulone | human | `data DNTdown:`<br>`seed.csv --\|Aldo Mulone\|--> data/raw.csv` | repository_file |
| `data/clean.csv` | `src CNTio:`<br>`data/raw.csv --\|build.py\|--> data/clean.csv` | code file | `data DNTdown:`<br>`raw.csv --\|src/build.py\|--> data/clean.csv` | repository_file |
| `data/silver_a.csv` | `src CNTio:`<br>`data/clean.csv --\|report.ipynb\|--> data/silver_a.csv` | code file | `data DNTdown:`<br>`clean.csv --\|src/report.ipynb\|--> data/silver_a.csv` | repository_file |
| `data/silver_b.csv` | `src CNTio:`<br>`data/clean.csv --\|report.ipynb\|--> data/silver_b.csv` | code file | `data DNTdown:`<br>`clean.csv --\|src/report.ipynb\|--> data/silver_b.csv` | repository_file |

### DNTup Field Rules:
- `data_resource`: identifies a data file
- `writer`: the agent, code file, or person directly writing to the data resource. It is assigned value differently depending on the nature of the writer:
  - initialized to 'unknown' if a writer cannot be attributed
  - code file -> `writer` is an end vertex coupled with CNTio `data_output`
              -> is assgned empty upon initialization
              -> it identifies a data stream writing to data resource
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
- `data_source`: the data source (or grouped data sources) the writer has directly consumed to produce the data file 
  - It is assigned value differently depending on the nature of the source:
    - Synthetic -> 'none'
    - data file in repository -> resource
    - API call  -> endpoint url
    - Download  -> download page url
    - Scrape    -> grouped data sources: the longest common starting string of all scraped pages urls; it must contain at least the domain; group of pages with distinct domains will constitute different records in the DNTup
  - If writer is:
    - a code file -> data source will be determined based on the writer start vertex protocol
    - not a code file or undetermined -> data source can be retrieved from: 
      - session context at the time of record writing, if it's the same session in which the resource has been written to
      - resource related known documentation or metadata files
      - skill specifications
      - human suggestion (if no automated option is available, or for confirmation)
      - if no data source can be determined, assing 'unknown'
  - `data_source` is a start vertex
    - pointers list:
      - only one value per record can be listed
      - target node path: data source node path
      - target table: DNTdown
      - target key:
        
        DNTdown.data_resource = DNTup.data_source.resource
        
        DNTdown.reader = DNTup.writer_key
        
        DNTdown.data_sink: derive from current record path, current table, current record key
    - coupled end vertex: `data_sink`
      - is assgned empty upon initialization
    - An edge exists of vertexes DNTup.record_x.`data_source` and DNTdown.record_y.`data_sink` if both ends are met:
      - DNTup.record_x.`data_source` includes a pointer to DNTdown.record_y
      - DNTdown.record_y.`data_sink` includes a pointer to DNTup.record_x
- `source_type` = 'repository_file' | 'download_url' | 'api_endpoint' | 'scraped_pages_group' | 'synthetic'. If another kind is needed, state it explicitly rather than misclassifying it.

## DNTdown
A DNTdown record identifies for a given data resource its data downstream. A stream is identified by a writer processing the data resource to write to a data sink.

Key: `data_resource.name --|reader|--> data_sink.resource`.

The CNTdown data resource flow of data_resource_x is the set of all CNTdown records where `data_resource` = data_resource_x.

| data_resource | reader | reader_type | data_sink |
| --- | --- | --- | --- |
| `data/seed.csv` | Aldo Mulone | human | `data DNTup:`<br>`data/seed.csv --\|Aldo Mulone\|--> raw.csv` |
| `data/raw.csv` | `src/build.py` | code file | `data DNTup:`<br>`data/raw.csv --\|src/build.py\|--> clean.csv` |
| `data/clean.csv` | `src/report.ipynb` | code file | `data DNTup:`<br>`data/clean.csv --\|src/report.ipynb\|--> silver_a.csv` |
| `data/clean.csv` | `src/report.ipynb` | code file | `data DNTup:`<br>`data/clean.csv --\|src/report.ipynb\|--> silver_b.csv` |

### DNTdown Field Rules:
- `data_resource`: identifies a data file
- `reader`: the agent, code file, or person directly reading from data_resource to write to the data sink
- `data_sink`: the data resource reader writes to in the current record's data stream
  - is an end vertex coupled with DNTup `data_source`
  - is assgned empty upon initialization
- `reader_type`: 'code file' | 'agent' | 'agent skill' | 'human'. If another kind is needed, state it explicitly rather than misclassifying it. 
