---
name: context_edge_manager
description: creates or updates connections between context_node.md files in the project
---

The context edge manager expects to work on the context provided by the context node manager `.claude\context_grid\context_node_manager.md` upon its call. The callm from the context node manager will include several resource lists.

Semantics
- Compact vertexes
    - An edge from file_x to file_y on male vertex mv exists if:
        - mv is coupled with fv
        - file_x.mv lists file_y path
        - file_y.fv lists file_x path
    - A resource listed in a female vertex of file_y is a pending edge if, considering the male vertex coupled with the female, the resource does not list file_y in its male vertex. 
- Prolific vertexes
    - An edge from file_x to file_y on male vertex mv exists if:
        - mv is coupled with fv
        - file_x.mv records file_y path in at least one row
        - file_y.fv records file_x path in at least one row
    - A resource recorded in a female vertex of file_y is a pending edge if, considering the male vertex coupled with the female, the resource does not record file_y in any row of its male vertex. 


Assumptions
- For the scope of an instruction:
    - the couple's male vertex in file_x node record is referred to just as male
    - the couple's female vertex in file_y node record is referred to just as female
- If an instruction applies to an edge from file_x to file_y on field_z, then:
    - The instruction assumes that field_z is a male vertex coupled with a female vertex
    - The instruction assumes that file_y path is listed in the male (the edge growth stops otherwise)
- If a vertex evaluates to empty string or "none", then it can be assumed to include no resource:
    - empty string: is produced by field initialization
    - none: is the result of processing


Callable Commands
- Grow an edge from file_x to file_y on field_z:
    - If file_y does not have a context node, create it
    - If file_y does not have a node record, create it. Override the record creation process described in the context node manager: initialize to empty string all fields except for key components. Then move to the step below after initialization.
    - If assumptions are met:
        - if the female is compact: file_x path is added to the female, unless already present
        - if the female is prolific: file_x path is recorded to the female in one row for each generated key
            - the female vertex definition should specify how to generate keys
            - do not duplicate pre-existing records
- Cut the edge from file_x to file_y on field_z:
    - If assumptions are met:  
        - if the female is compact: file_x path is removed from the female, if present
        - if the female is prolific: all rows recording of file_x path in the female are removed
- Regrow the edge from file_x to file_y on field_z:
    - The instruction assumes that file_x old path is listed in the female, but file_x new path is not
    - If assumptions are met:
        - cut the edge from file_x to file_y on field_z using the old file_x path
        - grow the edge from file_x to file_y on field_z using the new filec_x path
- Cut the pending edge in field_z of file_y left by file_x:
    - Assumes field_z is a female vertex that includes file_x path
    - Assumes there is no edge from file_x to file_y on the male
    - If assumptions are met:
        - if the female is compact, remove file_x from the female
        - if the female is prolific, remove all rows recording file_x in the female




EGE PROCESSING  
-----------------------------------------------------------------------------
- Whenever an edge operation results in a vertex being either an empty string or an empty list, assign "none" as vertex value

- Whenever you add a first resource to a vertex, if the vertex evaluates to none:
    - if the vertex is compact: replace none with a list that includes resource as only element
    - if the vertex is prolific, it can be assumed it won't take none as value; if it does, notify the user and ask how to behave.

- For each resource in created_records_list:
    - For each male vertex, for each file_y path in it, grow the edge from file_x to file_y on the male vertex

- For each resource in updated_ids_list:
    - For each male vertex, for each file_y path in it, regrow the edge from file_x to file_y on the male vertex
    - For each female vertex and its coupled male vertex, for each file_y path in the female vertex:
        - Take note of the list of resources in the female vertex
        - If the female is compact, assign the value "none" to the female vertex
        - If the female is prolific, remove all records of resource
        - For each file_y path in the noted resources, grow the edge from file_y to file_x on the male vertex
    - For each male vertex and its coupled female, for each file_y path removed from a male vertex, cut the pending edge in female of file_y left by the resource's old id

- For each resource in the updated_males_list:
    - For each male vertex, for each file_y path added to the male vertex, grow the edge from file_x to file_y on the male vertex
    - For each male vertex and its coupled female, for each file_y path removed from a male vertex, cut the pending edge in female of file_y left by the resource


-----------------------------------------------------------------------------


