# Context grid testing

The `context_grid_testing` branch tests the specifications maintained on `context_grid`. This folder and its deliverables belong only on the testing branch.

## Branch workflow

**`context_grid` → `context_grid_testing`**

With `context_grid_testing` checked out, pull changes from `context_grid` before testing a new revision. Do not pull or merge `context_grid_testing` back into `context_grid`.

If a test reveals a gap in the specifications, make the correction on `context_grid`, then bring it into `context_grid_testing` and rerun the affected tests.

## Lifecycle test runs

Keep this README directly under `testing/`. Store each run in a separate `YYYY-MM-DD/` folder using the test date. For additional runs on the same day, append `-02`, `-03`, and so on.

Each run folder contains three files.

- `context_grid_lifecycle_test.md` records the fixture setup, operator brief and expected results used for that run.
- `context-grid-lifecycle-<commit>.zip` preserves the starting fixture, snapshots, test plan and evaluation.
- `evaluation.md` records the results and assumptions for the tested revision.

| Run date | Revision | Test plan | Evidence | Results |
| --- | --- | --- | --- | --- |
| 2026-12-20 | `90eedf3` | [Lifecycle test](2026-12-20/context_grid_lifecycle_test.md) | [26 snapshots](2026-12-20/context-grid-lifecycle-90eedf3.zip) | [Evaluation](2026-12-20/evaluation.md) |

For an independent run, give a fresh subagent only the [operator brief](2026-12-20/context_grid_lifecycle_test.md#operator-brief) and a clean fixture with the specifications under test. Keep the expected results and previous snapshots with the evaluator.
