---
name: context_node_manager
description: creates or updates context_node.md files in the project
---

Read the context node master `.agent/context_grid/context_node_master.md`.
Read the context edge manager `.agent\context_grid\context_edge_manager.md`.

The process described in this document is meant to have as object a file_x in folder_x, for x in [1, ... n].

Target NTs:
each file type can have records in more than one NT:
- Code files target NTs = [CNT, CNTio]
- Data files target NTs = [DNT, DNTup, DNTdown]

FOR EACH FILE_X, FOR EACH TARGET NT, FOLLOW THE NODE UPDATE PROCESS
------------------------------------------------------------------------------------------------------
It is assumed that:
- file_x is either a code file or a data file
- file_x has changes or has been submitted for validation. A comparison commit, if provided, helps identify changes; an empty diff does not preclude validation.
If the assumptions are not met, halt the process and signal the discrepancy. Otherwise:
- Consider file_x content, and its unstaged working-tree diff if it exists
    - For a deleted, moved or renamed code file, apply the edge manager's `imports_from` rules before removing or changing its CNT record
    - If file_x has been deleted, apply the deletion rules below and stop processing file_x in the current NT
    - If file_x has been moved to another folder, apply the deletion rules at its former path before processing the new one
        - For a confirmed data file move, retain its non-code provenance for the new path. Code declarations follow the paths in the code.
    - If no context_node.md file exists in folder_x, create it
    - Read the context_node_master.md field rules to inform how you assign values each field in the following process
    - Update the NT schema, if it does not match the fields described in the context node master:
        - Add all new master fields to the NT, initializing according to their field rules
        - When introducing `row_id`, assign each existing record the first available integer according to the master, preserving any existing valid IDs
        - Convert legacy key-based pointers to row ID pointers after assigning IDs in the referenced tables; match each target by its old logical key before changing or removing fields used by that key
        - If a legacy pointer has no unique target, halt and report it rather than assigning a guessed ID
        - Remove all master fields in NT that are not in the context node master
        - Refresh the timestamp of last master commit in context_node.md
      If there is no NT, just create an empty schema according to the context node master.
    - For CNT and DNT, create or update the record for file_x. When adding `validated_at` to existing records, leave it empty; do not copy `updated_at`.
    - For CNTio, DNTup and DNTdown, reconcile the resource flow of file_x as follows:
        - If a data file reappears, reuse surviving streams. Its path alone does not establish a former writer.
        - Identify streams according to the master. Derive code-written DNTup records from CNTio edges and DNTdown records from DNTup edges.
        - Match streams to existing records by logical key first. Among the remainder, match a changed stream only if the edit establishes a unique correspondence.
        - Delete obsolete records through the edge manager, even if no streams remain. A data file edit alone does not invalidate existing sources or writers.
        - Update matched records as needed, preserving each `row_id`, and create missing records

- Whenever a file is deleted, apply the master's record existence rules in the current NT. Delete records through the edge manager.
    - Code file: delete its records in the current NT. Cutting each CNTio edge removes the corresponding DNTup and DNTdown records, if any, even if the output file remains.
    - Data file:
        - DNT: delete its record
        - DNTup: preserve each stream declared by code. Delete the remaining records, including those attributed to a human, agent, skill or unknown writer.
        - DNTdown: delete only records no longer referenced by a DNTup stream. Deleting a source file does not delete its uses.

- Whenever you create a context_node.md file in folder_x, use context_node_master as template:
    - Copy from template only table schemas and table titles
    - Add in the first line a reference to the master filepath, indicating the timestamp of master last commit

- Whenever you create the NT record of file_x in a context_node.md:
    - Read file_x and it's context node NT
    - Assign a value to each field in the file_x record, as prescribed by the field rules

- Whenever you update the NT record of file_x in the NT of a context_node.md:
    - Keep in memory the old version of the NT record for the duration of the session
    - Following the field rules, update, in this order:
        - The `*resource` field in NT
        - simple fields
        - start vertexes

After processing all target NTs and their edges for an existing file_x:
- For a new, restored, moved or renamed code file, reconcile unresolved imports of its current path according to the edge manager
- If reconciliation succeeded, refresh `validated_at` in its CNT or DNT record, even if no changes were needed
- Do not advance `validated_at` on a partial or failed reconciliation, a schema migration alone or an edge update originating from another resource

------------------------------------------------------------------------------------------------------
