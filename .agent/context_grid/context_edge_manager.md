# Context Edge Manager
For each vertex field in the context node master, this file defines protocol for managing edge creation, deletion, and updating.

# General Management Rules
The following applies to all context node tables, unless overridden by specific table management:
- Whenever an edge is grown:
    - find or create the target record using its logical key, according to the context node master
    - assign pointers on both ends using node folder path, NT name, and `row_id`
- Whenever a record key is being updated for record_x in a node table NTx:
    - preserve pointers to it
    - refresh dependent field values and generated record keys according to the context node master
- Whenever a record is deleted, cut its outgoing edges and remove all incoming pointers before deleting it or reusing its `row_id`

# Model Protocols
- cutting_protocol_1:
  Cutting an edge from NT1 record_x to NT2 record_y, if it exists:
    - Delete record_y
    - Verify that the cut edge does not exist

- management_protocol_1 using NT:
    - Whenever an NT record is created, grow its edge
    - Whenever a stream changes, follow the master to determine whether its edge still belongs in the same node and table.
      For example, changing CNTio.`data_input` from `raw/a.csv` to `archive/b.csv` changes the folder of the DNTdown record, even if the output stays the same.
        - Same node and table: update the target record, preserving its `row_id`. If another record has the new key, halt and report the conflict.
        - Different node or table: cut the old edge, then grow the new one. A `row_id` is local to its table and node.
        - From a pointer to 'none' or 'unknown': cut the old edge and retain the literal value
        - From 'none' or 'unknown' to a pointer: grow the new edge
        - Between 'none' and 'unknown': no edge to manage

# CNT.`imports_from`
OPERATIONS
- Edge growth from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by`, for an imported `code_resource`:
    - If the target does not have a record for the target key, create it according to CNT rules applied to the imported `code_resource`
    - If target has a record for the target key, add a pointer to CNT_1.record_x to CNT2.`imported_by` unless already listed
    - Add the target record pointer to CNT_1.record_x.`imports_from` unless already listed
    - If 'none' is listed in target and is not the only element, remove it from the list
    - Verify that an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by` exists
- Cutting an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by`, for a listed pointer, if it exists:
    - remove the pointer to CNT_1.record_x from CNT2.`imported_by`
    - if CNT_2.record_y.`imported_by` is empty, assign it the value 'none'
    - Verify that an edge from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by` does not exist

MANAGEMENT
- Whenever a pointer is added to `imports_from`, grow the edge for that pointer
- Whenever a pointer is removed from `imports_from`, cut the edge for that pointer
- Whenever a pointer in `imports_from` is edited: grow the new pointer's edge, then cut the old pointer's edge
- Whenever a CNT record is created, grow the edge of each pointer in `imports_from`

# CNTio.`data_output`
OPERATIONS
- Edge growth from a CNTio record to a DNTup record:
    If the generated key is absent in target table:
    - create a new record using the generated key
    - DNTup.`writer_type` = 'code file'
    - assign value to remaining DNTup fields according to DNTup field rules
    Else, continue
    - Verify that the generated edge exists on both ends
- Cutting an edge from CNTio record_x to DNTup record_y: follows cutting_protocol_1

MANAGEMENT: follow management_protocol_1 using NT = CNTio

# DNTup.`data_source`
OPERATIONS
- Edge growth from a DNTup record to a DNTdown record:
    If the data source is 'none' or 'unknown', stop; there is no edge to grow.
    If the generated key is absent in target table:
    - create a new record using the generated key
    - DNTdown.`reader_type` = DNTup.`writer_type`
    - assign value to remaining DNTdown fields according to DNTdown field rules
    Else, continue
    - Verify that the generated edge exists
- Cutting an edge from DNTup record_x to DNTdown record_y: follows cutting_protocol_1

MANAGEMENT: follow management_protocol_1 using NT = DNTup
