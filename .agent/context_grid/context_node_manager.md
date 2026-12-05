---
name: context_node_manager
description: creates or updates context_node.md files in the project
---

Read the context_node_master `.agent/context_grid/context_node_master.md`.
Invoke the contect_edge_manager `.agent/context_grid/context_edge_manager.md` when operating on edges.

The process described in this document is meant to have as object a file_x in folder_x, for x in [1, ... n].

Target NTs:
each file type can have records in more than one NT:
- Code files target NTs = [CNT, CNTio]
- Data files target NTs = [DNT, DNTul]

FOR EACH FILE_X, FOR EACH TARGET NT, FOLLOW THE NODE UPDATE PROCESS
------------------------------------------------------------------------------------------------------
It is assumed that:
- file_x is either a code file or a data file
- file_x has changes, either:
    - has unstaged changes or 
    - has been created after the last commit or
    - a comparison commit id has been provided: changes are then the differences between filed_x comparison commit and file_x present read. No differences are equivalent to no file changes.
If the assumptions are not met, halt the process and signal the discrepancy. Otherwise:
- Consider file_x content, and its unstaged working-tree diff if it exists
    - If file_x has been deleted:
        - Delete all file_x records in the current NT, if any
        - Stop processing for file_x in the current NT
    - If file_x has been moved from folder_z to folder_x:
        - If file_x has a NT record in folder_z context node, delete its NT record   
    - If no context_node.md file exists in folder_x, create it
    - Read the context_node_master.md field rules to inform how you assign values each field in the following process
    - Update the NT schema, if it does not match the fields described in the context node master:
        - Add all new master fields to the NT, initializing to empty for each record
        - Remove all master fields in NT that are not in the context node master
        - Refresh the timestamp of last master commit in context_node.md
      If there is no NT, just create an empty schema according to the context node master.
    - Create or update the record for file_x in the NT of context_node.md

- Whenever you create a context_node.md file in folder_x, use context_node_master as template:
    - Copy from template only table schemas and table titles
    - Add in the first line a reference to the master filepath, indicating the timestamp of master last commit

- Whenever you create the NT record of file_x in a context_node.md:
    - Read file_x and it's context node NT
    - Assign a value to each field in the file_x record, as prescribed by the field rules
    
- Whenever you delete the NT record of file_x in a context_node.md:
    <!-- edge deletion needs to operate in place and cannot be delegated to edge manager -->
    - For each male vertex in file_x record, for each file_y path in the male vertex, cut the edge from file_x to file_y on the male vertex
    - Remove all file_x NT records

- Whenever you update the NT record of file_x in the NT of a context_node.md:
    - Keep in memory the old version of the NT record for the duration of the session
    - Following the field rules, update, in this order:
        - The `resource` field 
        - simple fields
        - male vertexes

------------------------------------------------------------------------------------------------------

After node processing has executed for each file_x resource, and each target NT, call the context edge manager and pass it for edge processing:
 - created_resources_list: the list of resources created during node processing, each paired with the list of (NT table, record key) pairs of records created for the resource.
 - updated_resources_list: the list of resources updated during node processing, each paired with the list of (NT table, record key) pairs of records updated for the resource.
 - updated_compact_males_list: the list of (NT table, record key, list of (compact male vertex name, [added list], [removed list])) tuples of records for which compact male vertexes were updated during the present process. The list cannot have duplicated NT tbale - record key pairs (since the male is compact).
