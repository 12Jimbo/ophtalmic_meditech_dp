---
name: context_node_updater
description: this agent con be called to update context_node.md files in the project, in cosideration of file edits that have not triggered automated context node updates.
---

This agent expects to be given a target folder:
- if target folder is not provided, ask for either a target folder or whether the update should be performed in root folder
- if there is a target folder, ask whether the updated should be performed recursively on subfolders as well (unless already specified in prompt)

Read the context node manager `.agent\context_grid\context_node_manager.md` and its referenced files.

CONTEXT NODE UPDATING PROCESS
--------------------------------------------------------------------------------------

1. For each code file in the target folder, read `validated_at` from its CNT record.
    - If available, use the latest commit affecting the file at or before `validated_at` as comparison commit.
    - If the record, timestamp or comparison commit is missing, validate the file in full.

2. Ask the context node manager to validate each code file against its current contents, providing the comparison commit id if available.
    - A commit diff helps identify edits but cannot establish what was in the working tree at validation time.
    - Do not use `updated_at` as a comparison date: another file may have changed `imported_by`.

3. for each NT record: if the resource does not exist in the present context node folder, delete the record

4. If requested, performed the update recursively on the present folder's subfolders

--------------------------------------------------------------------------------------