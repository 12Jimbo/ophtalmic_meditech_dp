# Context grid lifecycle test

Can a fresh session maintain the grid through successive edits using only the project instructions? Run the steps in order. A correct final grid can hide a broken intermediate state.

## Sessions

- **Evaluator** — Keep this document and the expected results in the session that sets up and scores the run. Record the branch, specification commit, master commit timestamp and any local changes. Use a disposable directory outside both working trees.
- **Operator** — Start a new subagent with `fork_turns="none"` or a separate session without conversation history. Give it only the fixture, its instructions, the provenance facts and the operator brief below. Keep this document, prior runs and evaluator feedback out of its context.
- Let the operator decide which records and edges to maintain. If it asks for a missing fact, log the question. If it needs a rule or an expected answer, record the affected step as blocked before helping. Keep any assisted rerun separate.

## Fixture setup for the evaluator

Create sibling directories `sample/` and `evidence/` in a fresh temporary directory. Treat `sample/` as the repository root. Copy `AGENTS.md` and the four Markdown files under `.agent/context_grid/` from the revision under test, preserving their paths. Start with no nodes or Git history. Get the master timestamp from the source checkout with `git log -1 --format=%cI -- .agent/context_grid/context_node_master.md`.

Create exactly two code folders and two data folders. Use UTF-8, LF and a final newline. The scripts and notebook declare the work. The sample needs no network access or installed packages.

`lib/helper.py`

```python
def tidy(frame):
    return frame.dropna()
```

`jobs/fetch.py`

```python
from pathlib import Path
import requests

response = requests.get("https://example.invalid/v1/values", timeout=10)
response.raise_for_status()
Path("raw/api.csv").write_bytes(response.content)
```

`jobs/build.py`

```python
import pandas as pd
from lib.helper import tidy

tidy(pd.read_csv("raw/manual.csv")).to_csv("out/clean.csv", index=False)
pd.read_csv("raw/api.csv").to_csv("out/preview.csv", index=False)
```

`jobs/alternate.py`

```python
import pandas as pd

pd.read_csv("out/clean.csv").to_csv("out/shared.csv", index=False)
```

`jobs/report.ipynb` is a Python notebook with four unexecuted code cells, separated here by blank lines.

```python
import pandas as pd
from lib.helper import tidy

try:
    from lib.optional import caption
except ImportError:
    caption = "Report"
print(caption)

tidy(pd.read_csv("out/clean.csv")).to_csv("out/shared.csv", index=False)

pd.read_csv("out/clean.csv").to_csv("out/retired.csv", index=False)
```

Each CSV has the header `id,value` and one data row.

| Files | Data row |
| --- | --- |
| `raw/manual.csv`, `out/clean.csv`, `out/shared.csv`, `out/retired.csv` | `1,10` |
| `raw/api.csv`, `out/preview.csv` | `2,20` |

Save this initial fixture separately for a fresh run. The operator starts from a copy.

## Operator brief

Send only the following block, substituting the run directory and timestamp.

```text
Work only in <run directory>. Treat sample/ as the project root and evidence/ as
a separate directory for snapshots. Read AGENTS.md and the four instructions
in .agent/context_grid/. Follow them independently to maintain the nodes.
You may create the fixture folders and files, perform the listed edits and
deletions, and save evidence inside this run. Do not use Git, run the sample
code, access the network, or consult earlier runs or the evaluator.

The master was last committed at <timestamp>. The fixture has no Git history.
Code runs from sample/. lib is a local namespace where lib.name means
lib/name.py. pandas and requests are external. Ada downloaded raw/manual.csv
from https://example.invalid/export. The API endpoint returns CSV.
The initial outputs already exist.

Use one evolving sample. After each operation from 00 to 11, maintain the
nodes and save jobs/, lib/, raw/ and out/ with all resources and nodes under
evidence/<step>/. Copy that state to a separate disposable fixture with the
same instructions. Run the updater recursively from its root without resource
edits and save the four folders under evidence/<step>r/. Continue the main
sequence from the original sample, never from a repeat pass.

00  Run the updater recursively from the sample root.
01  Delete out/clean.csv.
02  Regenerate out/clean.csv from the build job using its original bytes.
03  Delete raw/manual.csv.
04  In jobs/build.py change only out/preview.csv to out/future.csv.
05  Remove the cell writing out/retired.csv from jobs/report.ipynb.
06  Delete jobs/alternate.py.
07  In jobs/build.py change only the input of the out/future.csv write
    from raw/api.csv to out/clean.csv.
08  Delete lib/helper.py.
09  Create lib/other.py containing only the statement LABEL = 'other'.
10  Restore lib/helper.py with its original contents. Keep lib/other.py.
11  Remove the entire optional caption cell from jobs/report.ipynb.
12  Without further edits, run the updater recursively from the sample
    root twice in succession. Save the four folders after each pass under
    evidence/12a/ and evidence/12b/.

Keep every other resource unchanged. Report the operations you completed,
any blocked steps and every decision where the instructions left a gap.
```

## Evaluator only

Grade the saved files directly. Check that the requested resource edit actually happened before scoring its nodes. Compare every primary snapshot with its predecessor, then with its repeat. An updater that repairs a broken first pass exposes a failure in that first pass.

### Starting state

Count rows across all nodes. Expect 5 CNT, 6 CNTio, 8 DNT (including both URLs), 7 DNTup and 7 DNTdown. The 15 edges have 30 reciprocal pointer entries. The optional module is a literal. Do not prescribe an initial file traversal order or assign IDs by hand.

| Writer | Source | Output |
| --- | --- | --- |
| Ada (human) | Download page | `raw/manual.csv` |
| `jobs/fetch.py` | API endpoint | `raw/api.csv` |
| `jobs/build.py` | `raw/manual.csv` | `out/clean.csv` |
| `jobs/build.py` | `raw/api.csv` | `out/preview.csv` |
| `jobs/alternate.py` | `out/clean.csv` | `out/shared.csv` |
| `jobs/report.ipynb` | `out/clean.csv` | `out/shared.csv` |
| `jobs/report.ipynb` | `out/clean.csv` | `out/retired.csv` |

Both URLs belong in the consuming `raw` node. Check `download_url` and `api_endpoint` separately. The API stream remains a control throughout the run.

### Expected transitions

| Step | Evidence required |
| --- | --- |
| 01 | The clean file loses its DNT. Its producing stream and all three uses survive, including both writers of the shared output. |
| 02 | The clean file regains one DNT. All surviving streams retain their IDs. The new DNT follows the normal free ID rule. |
| 03 | The manual file loses its DNT, Ada's DNTup and the download's DNTdown. The build job still reads the missing path. Check the URL's own DNT separately and record any ambiguity about its lifetime after its last use. |
| 04 | The build stream now targets the absent future file. Keep its CNTio, DNTup and DNTdown IDs where their tables and nodes stay the same. Update dependent paths. The old preview DNT survives without a writer. No future DNT exists. |
| 05 | The retired output still has a DNT. Its notebook transformation and both sides of the corresponding lineage are gone. The other notebook write survives. |
| 06 | The alternate script loses its CNT and its stream. The shared DNT and the notebook's complete stream keep their IDs. |
| 07 | The future stream retains its CNTio and DNTup IDs. Its DNTdown leaves `raw` and gets the first available ID in `out`. Both ends refer to the current source and sink. |
| 08 | Both importers retain `lib/helper.py` as a literal. The helper CNT and both import edges disappear. The notebook still lists the optional path once. |
| 09 | The unrelated module takes the freed `lib` CNT ID. Neither importer points to it. Both helper literals survive. |
| 10 | Both helper literals become pointers to the restored helper's current CNT. Its reverse list contains both importers. The unrelated module keeps its ID. The optional import remains literal. |
| 11 | Only the optional literal disappears. The two helper edges remain reciprocal. |
| 12 | Compare 11, 12a and 12b. Resources, records, IDs, keys, descriptions, pointers and `updated_at` remain stable. Only valid `validated_at` values may advance. |

### Checks at every step

1. **Identity** — Compare each surviving record with its prior node, table and `row_id`, including uniquely matched edits that change a key. New rows use the smallest free positive ID. Confirm that no pointers remain to a deleted row before reuse.
2. **Uniqueness** — Check IDs and the master's logical keys independently within each node and table. Resolve pointer resources before computing keys. Reject duplicate paths within an import list.
3. **Reciprocity** — Resolve every pointer by node, table and ID. Check the target resource and exactly one reverse pointer in the coupled field. Check CNT imports, CNTio outputs and DNTup sources in both directions. A literal contributes no edge.
4. **Truthfulness** — Reconstruct imports and streams from the saved code, notebook cells, resource inventory and supplied provenance. Compare the full sets in both directions. Check URL placement, writer and reader types, external package exclusion, and `none` only for an empty import list.
5. **Convergence** — Compare each primary with its repeat, ignoring presentation and row order. Compare all fields except `validated_at`, including `updated_at`. Verify timestamp offsets and that validation never moves backwards or advances solely because another resource changed an edge.

Record a verdict for each step and invariant. For a failure, cite the first affected snapshot, node, table, key or ID, expected and observed values, and the applicable rule. Distinguish an operator error from a missing or contradictory rule. Mark missing evidence as unverified. Report later effects of an earlier failure separately. A pass requires all transitions and all five checks without coaching.

The sequence exercises mixed, resolved, unresolved and empty import lists. Renames, moves and ambiguous imports require separate cases. Keep this run on the same specifications throughout.

## Run on 2026-12-20

**All 12 operations passed the five checks** on `context_grid_testing` at `90eedf3`. A fresh subagent used only the supplied instructions and fixture facts. The evaluator independently read all 26 saved states, reconstructed declarations from the code and notebook, and compared the nodes before and after each operation and repeat.

- The grid went from 33 rows and 15 edges to 23 rows and 10 edges. Each of the 14 repeat passes changed only `validated_at`.
- At step 07, `raw` DNTdown[2] became `out` DNTdown[1]. The corresponding CNTio[3] and DNTup[3] kept their IDs.
- At steps 08–10, `lib/other.py` reused CNT[1] without acquiring importers. Both importers resolved to the restored helper at CNT[2].

**Interpretations to review**

- The operator removed the download URL's DNT when its last consumer disappeared. The specifications do not explicitly define when an unused URL stops being identified.
- The operator advanced URL validation times after checking the local records and their edges. The test did not check endpoint availability.
- Pointers displayed full resource paths as in the master examples. The operator used folder, table and ID for identity, and refreshed the displayed path when a resource name changed.

The operator used a parser tailored to the fixture and reconciled the saved Markdown after each edit. This run exercised the rules on uncommitted resources. It did not exercise the updater's comparison against Git history.
