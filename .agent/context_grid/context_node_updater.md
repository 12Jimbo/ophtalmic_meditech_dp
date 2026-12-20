---
name: context_node_updater
description: reconciles context nodes with changes missed by automated updates.
---

This agent expects to be given a target folder:
- if target folder is not provided, ask for either a target folder or whether the update should be performed in root folder
- if there is a target folder, ask whether to include subfolders (unless already specified in prompt)

Read the context node manager `.agent\context_grid\context_node_manager.md` and its referenced files.

CONTEXT NODE UPDATING PROCESS
--------------------------------------------------------------------------------------

Include subfolders only if requested. Complete each step across all selected folders before proceeding to the next.
Before removing a stream, check its supporting records even if they belong to other folders. If support is uncertain, preserve the stream and report the discrepancy.

1. Identify confirmed moves before treating missing files as deletions. Pass both paths to the node manager when processing a move.

2. Validate existing code files first, then data files. For each file:
    - Read `validated_at` from its CNT or DNT record, respectively.
    - If available, use the latest commit affecting the file at or before `validated_at` as comparison commit.
    - Ask the node manager to validate the file's context against its current contents. Provide the comparison commit id if available; otherwise request full validation.
    - A commit diff helps identify edits but cannot establish what was in the working tree at validation time.
    - Do not use `updated_at` as a comparison date: another file may have changed `imported_by`.

3. Reconcile the remaining records according to the master's record existence rules:
    - Recheck unresolved imports matching existing code files in the selected folders, including imports from other nodes. A literal in `imports_from` is not a record to delete.
    - For each missing repository file, apply the node manager's deletion rules once across its target NTs. Process code files before data files.
    - For URL resources, reconcile DNT and DNTdown in the consuming node. Derive DNTdown records from its DNTup streams.
    - Apply the master's URL record existence rules using code declarations and data provenance, including supporting records outside the selected folders. Delete the URL DNT only once its last consumer in the node is gone.
    - Validate URL context from local evidence. Advance `validated_at` after successful reconciliation, without checking endpoint availability.

--------------------------------------------------------------------------------------
