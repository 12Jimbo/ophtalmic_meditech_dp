# Context Edge Manager
For each vertex field in the context node master, this file defines protocol for managing edge creation, deletion, and updating.

# General Management Rules
The following applies to all context node tables, unless overridden by specific table management:
- The node manager applies the master's record existence rules. Grow and retain edges for declared streams even when the input or output file is absent.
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
    - Delete record_y and cut its outgoing edges according to the general deletion rule. Preserve other streams of the same resource.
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
- For each declared import, check the imported file before looking up its CNT record:
    - If the file exists, grow the edge according to the general rules, replacing any literal for that path. Verify both pointers.
    - If the file is missing, cut any previous edge and retain the literal path in `imports_from`. Do not create a target record.
- To cut an import edge, remove both pointers without deleting either CNT record
- List each path once. Set an empty list to 'none' and remove 'none' when adding a value.

MANAGEMENT
- On creation, edit or validation of the importer, reconcile `imports_from` with its current declarations. Cut edges and remove literals for imports no longer declared.
- Before deleting or changing the path of a CNT record, review each surviving importer listed in `imported_by`:
    - Cut the old edge. If the code still imports the missing path, retain that path as a literal.
    - After processing the change, resolve any replacement import from the code. A move or rename alone does not redirect an import.
- When a file appears at a previously unresolved path, find matching literals in CNT.`imports_from` across nodes. Remove obsolete literals. For each import still declared, resolve the target by path and grow the edge using its current `row_id`.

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
- When a URL source is removed or replaced, reassess its DNT after updating the affected streams. Check for remaining code declarations and data provenance under the master's record existence rules before removing the DNT.

MANAGEMENT: follow management_protocol_1 using NT = DNTup
