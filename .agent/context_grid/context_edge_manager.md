# Context Edge Manager
For each vertex field in the context node master, this file defines protocol for managing edge creation, deletion, and updating.

# General Management Rules
The following applies to all context node tables, unless overridden by specific table management:
- Whenever a record key is beaing updated for record_x in a node table NTx. Before key update:
    - consider the old value and the new value of the record key
    - consider all vertexes in record_x, and check which are vertexes of an existing edge
    - consider all edges found in the previous step: for each edge, if either of its vertexes include pointers to record_x old value
        - update the vertex to the new value
        - if the vertex updated in the step above is an end vertex, and edge growth generates its record key, refresh the generated key using the new record key of record_x
  Only then update the record key in NTx to the new value

# Model Protocols
- cutting_protocol_1:
  Cutting an edge from NT1 record_x to NT2 record_y, if it exists:
    - Delete record_y
    - Verify that the cut edge does not exist

- management_protocol_1 using NT:
    - Whenever a NT record is created, grow its edge
    - Whenever a NT record is deleted, cut its edge 

# CNT.`imports_from`
OPERATIONS
- Edge growth from vertexes CNT_1.record_x.`imports_from` to CNT_2.record_y.`imported_by`, for a listed pointer: 
    - If the target does not have a record for the target key, create it according to CNT rules applied to the imported `code_resource`
    - If target has a record for the target key, add a pointer to CNT_1.`code_resource` to CNT2.`imported_by` unless already listed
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
- Whenever a CNT record is deleted, cut the edges of all pointers in `imports_from` first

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
    If the generated key is absent in target table:
    - create a new record using the generated key
    - DNTdown.`reader_type` = DNTup.`writer_type`
    - assign value to remaining DNTdown fields according to DNTdown field rules
    Else, continue
    - Verify that the generated edge exists
- Cutting an edge from DNTup record_x to DNTdown record_y: follows cutting_protocol_1

MANAGEMENT: follow management_protocol_1 using NT = DNTup
