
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
  - URLs are allowed as `data_resource` values only in DNT and DNTdown
  - CNT and CNTio require code file resources; DNTup requires repository data file resources
- a file resource's context node is the context node in the resource's path, if it exists
- for a URL source, store its DNT and DNTdown records in the consuming DNTup record's context node; the URL itself is not a node folder path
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
  - Each CT must have a technical field `row_id`:
    - must be a non-null integer, unique within that table in that context node
    - upon record creation, assign the smallest positive integer not used by an existing record in that table, starting at 1
    - remains unchanged throughout the record lifetime, including when its key changes
    - deleting a record releases its `row_id` only after all pointers to that record have been removed; do not renumber surviving records
- Logical keys: each table declares exactly one logical key, which may be composed of multiple fields. The key:
  - Must have the `*resource.name` field as a key component
  - Must be unique within the table
  - conflicting descriptions for one key require resolution
  - is used to find matching records and prevent duplicates; pointers identify records by `row_id`

## Field types:
- Simple fields: if a field has no specified type, it's assumed to be a simple field
- Metadata fields: they describe events of resource content editing, rather than describing the resopurce content itself
  - Metadata fields not refresh if the record update included only edits to the following fields, unless otherwise stated in the field definition:
    - Metadata fields
    - Any component of a key field
    - end vertexes
- Record pointers identify a target record using its repository-relative node folder path, NT name, and `row_id`:
    - format: '`target *_resource` NT name[row_id]', for example '`data/clean.csv` DNTup[2]'
    - use `.` for the repository root folder
    - a logical key change does not change the pointer while the node folder, table, and `row_id` remain the same
- Pointer attributes:
  - `pointer.resource` is the value of the target record's `*resource` field, obtained by resolving the pointer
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

| row_id | code_resource | description | imports_from | imported_by | created_at | updated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `src/build.py` | Cleans the raw dataset. | none | `src/report.ipynb` CNT[2] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 2 | `src/report.ipynb` | Uses src/build.py to prepare two outputs from the cleaned dataset. | `src/build.py` CNT[1] | none | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |


### CNT Field Rules:
- `row_id`: technical field assigned and preserved according to the shared context table rules
- `code_resource`: identifies a code file
- `description`: a summary description of the resource
  - under 150 characters
  - can be empty
  - must be assigned a value based exclusively on resource content
- `imports_from`: represents the list of code files imported by `code_resource`. It is a start vertex listing pointers to the imported code files NT records:
    - listed pointers are derived from each imported code file:
      - target table: CNT
      - target logical key: imported code file derived `code_resource` value
      - pointer: target node folder path, CNT, and the matched or created record's `row_id`
    - coupled end vertex: `imported_by`
    - An edge exists of vertexes CNT_1.record_x.`imports_from` and CNT_2.record_y.`imported_by` if both are met:
      - CNT_1.record_x.`imports_from` includes a pointer to CNT_2.record_y
      - CNT_2.record_y.`imported_by`  includes a pointer to CNT_1.record_x
- `imported_by`: is the end vertex of CNT `imports_from`, and it lists pointers to CNT records that import the current record `code_resource`
- `created_at`: is the current timestamp at the time of record creation; remains unchanged on record updates
  - is a metadata field
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field

## CNTio
A CNTio record identifies a data stream within the processing logic of a code file. A stream is identified by a data input the resource consumes to produce a data output.

Key: `data_input --|code_resource.name|--> data_output.resource`.

CNTio must have exactely one record for each identifiable stream in each CNT resource.
The CNTio resource flow of code_resource_x is the set of all CNTio records where `code_resource` = code_resource_x.

| row_id | code_resource | data_input | data_output | created_at | updated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `src/build.py` | `data/raw.csv` | `data/clean.csv` DNTup[2] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 2 | `src/report.ipynb` | `data/clean.csv` | `data/silver_a.csv` DNTup[3] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 3 | `src/report.ipynb` | `data/clean.csv` | `data/silver_b.csv` DNTup[4] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |


### CNTio Field Rules:
- `row_id`: technical field assigned and preserved according to the shared context table rules
- `code_resource`: identifies a code file
- `data_input`: a data resource that `code_resource` consumes to write to `data_output`
- `data_output`: represents a data resource that `code_resource` writes to, by consuming the `data_input` in the current record. It is a start vertex listing a single pointer to a data resource record:
  - pointers list:
    - only one value per record can be listed
    - target table: DNTup
    - target node path: data output node path
    - target logical key, derived from the identified stream before resolving its output pointer:
      
      DNTup.data_resource = identified data output resource
      
      DNTup.writer: pointer to the current record using its node folder path, CNTio, and `row_id`
      
      DNTup.data_source: derive from CNTio.data_input using the DNTup data_source field rules
    - pointer: target node folder path, DNTup, and the matched or created record's `row_id`
  - coupled end vertex: `writer`
  - An edge exists of vertexes CNTio.record_x.`data_output` and DNTup.record_y.`writer` if both ends are met:
    - CNTio.record_x.`data_output` includes a pointer to DNTup.record_y
    - DNTup.record_y.`writer`      includes a pointer to CNTio.record_x
- `created_at`: is the current timestamp at the time of record creation; remains unchanged on record updates
  - is a metadata field
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field

# Data Node Tables (DNTs)
Data files can have DNT, DNTup, and DNTdown records. URL resources can have DNT and DNTdown records only.

## DNT
A DNT record describes a single data resource content.

Key: `data_resource.name`.

| row_id | data_resource | metadata | description | created_at | updated_at |
| --- | --- | --- | --- | --- | --- |
| 1 | `data/seed.csv` | [] | Source customer records. Source: User; confidence: high. | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 2 | `data/raw.csv` | [] | Customer records prepared from data/seed.csv by Aldo Mulone. Source: User; confidence: high. | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 3 | `data/clean.csv` | [] | Cleaned customer records. Source: src/build.py; confidence: high. | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 4 | `data/silver_a.csv` | [] | First output derived from data/clean.csv. Source: src/report.ipynb; confidence: high. | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 5 | `data/silver_b.csv` | [] | Second output derived from data/clean.csv. Source: src/report.ipynb; confidence: high. | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |

### DNT Field Rules
- `row_id`: technical field assigned and preserved according to the shared context table rules
- `data_resource`: identifies a repository data file or a URL resource
- `metadata`: the list of known metadata files relative to the resource
- `description`: a summary description of the resource
  - includes confidence and source of the description
  - the resource content can be read to assign value to the description, up to 100 rows
  - resource related known documentation or metadata files (can call for user confirmation)
  - under 250 characters
- `created_at`: is the current timestamp at the time of record creation; remains unchanged on record updates
  - is a metadata field
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field

## DNTup
A DNTup record identifies for a given data resource its data upstream. A stream is identified by a writer processing a data source to write to the data resource.
writer_key: writer.resource IF writer_type = 'code file' ELSE writer;

Key: `data_source.resource --|writer_key|--> data_resource.name`.

The DNTup data resource flow of data_resource_x is the set of all DNTup records where `data_resource` = data_resource_x.


| row_id | data_resource | writer | writer_type | data_source | source_type | created_at | updated_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `data/raw.csv` | Aldo Mulone | human | `data/seed.csv` DNTdown[1] | repository_file | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 2 | `data/clean.csv` | `src/build.py` CNTio[1] | code file | `data/raw.csv` DNTdown[2] | repository_file | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 3 | `data/silver_a.csv` | `src/report.ipynb` CNTio[2] | code file | `data/clean.csv` DNTdown[3] | repository_file | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 4 | `data/silver_b.csv` | `src/report.ipynb` CNTio[3] | code file | `data/clean.csv` DNTdown[4] | repository_file | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |

### DNTup Field Rules:
- `row_id`: technical field assigned and preserved according to the shared context table rules
- `data_resource`: identifies a repository data file; URLs are not allowed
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
    - data file in repository -> pointer to its DNTdown stream record, as defined below
    - API call -> pointer to a DNTdown record whose data_resource is the endpoint URL
    - Download -> pointer to a DNTdown record whose data_resource is the download page URL
    - Scrape -> pointer to a DNTdown record whose data_resource is the longest common starting string of all scraped page URLs; it must contain at least the domain; groups with distinct domains constitute different DNTup records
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
      - repository file sources and URL sources use record pointers; 'none' and 'unknown' remain literal values and do not grow an edge
      - only one value per record can be listed
      - target node path: data source node path for file sources; current DNTup node folder path for URL sources
      - target table: DNTdown
      - target logical key, derived from the identified source before resolving its pointer:
        
        DNTdown.data_resource = identified data source resource
        
        DNTdown.reader = DNTup.writer_key
        
        DNTdown.data_sink: pointer to the current record using its node folder path, DNTup, and `row_id`
      - pointer: target node folder path, DNTdown, and the matched or created record's `row_id`
    - coupled end vertex: `data_sink`
      - is assgned empty upon initialization
    - An edge exists of vertexes DNTup.record_x.`data_source` and DNTdown.record_y.`data_sink` if both ends are met:
      - DNTup.record_x.`data_source` includes a pointer to DNTdown.record_y
      - DNTdown.record_y.`data_sink` includes a pointer to DNTup.record_x
- `source_type` = 'repository_file' | 'download_url' | 'api_endpoint' | 'scraped_pages_group' | 'synthetic'. If another kind is needed, state it explicitly rather than misclassifying it.
- `created_at`: is the current timestamp at the time of record creation; remains unchanged on record updates
  - is a metadata field
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field

## DNTdown
A DNTdown record identifies for a given data resource its data downstream. A stream is identified by a writer processing the data resource to write to a data sink.

Key: `data_resource.name --|reader|--> data_sink.resource`.

The CNTdown data resource flow of data_resource_x is the set of all CNTdown records where `data_resource` = data_resource_x.

| row_id | data_resource | reader | reader_type | data_sink | created_at | updated_at |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `data/seed.csv` | Aldo Mulone | human | `data/raw.csv` DNTup[1] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 2 | `data/raw.csv` | `src/build.py` | code file | `data/clean.csv` DNTup[2] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 3 | `data/clean.csv` | `src/report.ipynb` | code file | `data/silver_a.csv` DNTup[3] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |
| 4 | `data/clean.csv` | `src/report.ipynb` | code file | `data/silver_b.csv` DNTup[4] | 2026-10-08T08:34:00+02:00 | 2026-10-08T08:34:00+02:00 |

### DNTdown Field Rules:
- `row_id`: technical field assigned and preserved according to the shared context table rules
- `data_resource`: identifies a repository data file or a URL resource
- `reader`: the agent, code file, or person directly reading from data_resource to write to the data sink
- `data_sink`: the data resource reader writes to in the current record's data stream
  - is an end vertex coupled with DNTup `data_source`
  - is assgned empty upon initialization
- `reader_type`: 'code file' | 'agent' | 'agent skill' | 'human'. If another kind is needed, state it explicitly rather than misclassifying it. 
- `created_at`: is the current timestamp at the time of record creation; remains unchanged on record updates
  - is a metadata field
- `updated_at`: is the current timestamp at the time of record creation or update
  - is a metadata field
