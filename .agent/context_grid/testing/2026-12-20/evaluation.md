# Context grid lifecycle results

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

## Evidence

- Source revision `90eedf33c1d2cd519eba3a80631f70ef9a3584c5`. The four specification files and AGENTS.md were copied unchanged. The master timestamp was `2026-12-20T17:13:00+01:00`.
- `seed/` contains the starting fixture. Use a fresh copy as `sample/` for another run. Keep the evaluator materials outside that copy.
- `evidence/00/` through `evidence/11/` contain the primary states. The corresponding directories with an `r` suffix contain independent repeats. `12a` and `12b` are consecutive updater passes on the primary sequence after 11.
- Each state contains `jobs/`, `lib/`, `raw/` and `out/` with the actual resources and four context nodes. Each row below includes both the primary state and the repeat. The final row compares 11 to 12a and 12a to 12b.

| Step | Rows | Edges | Identity | Uniqueness | Reciprocity | Truthfulness | Convergence | Observation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 00 | 33 | 15 | Pass | Pass | Pass | Pass | Pass | Both writers of `out/shared.csv` were distinct. The notebook listed the resolved helper and the optional literal. |
| 01 | 32 | 15 | Pass | Pass | Pass | Pass | Pass | `out/clean.csv` lost its DNT only. The producing stream and three consuming streams remained. |
| 02 | 33 | 15 | Pass | Pass | Pass | Pass | Pass | The clean CSV matched the seed. Its new DNT reused ID 1. No stream IDs changed. |
| 03 | 29 | 14 | Pass | Pass | Pass | Pass | Pass | Ada's stream and download URL rows disappeared. `raw/manual.csv` remained the input of `jobs/build.py`. |
| 04 | 29 | 14 | Pass | Pass | Pass | Pass | Pass | `jobs` CNTio[3] and `out` DNTup[3] now target `out/future.csv`. Only the old preview file has a DNT. |
| 05 | 26 | 12 | Pass | Pass | Pass | Pass | Pass | The retired write lost all three stream rows. `out/retired.csv` retained DNT[3]. |
| 06 | 22 | 10 | Pass | Pass | Pass | Pass | Pass | The alternate writer lost its CNT and three stream rows. The notebook retained CNTio[5] and the shared output retained DNTup[4] for that write. |
| 07 | 22 | 10 | Pass | Pass | Pass | Pass | Pass | The future write's DNTdown switched from `raw` ID 2 to `out` ID 1. CNTio[3] and DNTup[3] survived. |
| 08 | 21 | 8 | Pass | Pass | Pass | Pass | Pass | Both helper imports became literals. The two importers kept their previous validation times. |
| 09 | 22 | 8 | Pass | Pass | Pass | Pass | Pass | `lib/other.py` received CNT[1] and no importers. Both helper references stayed literal. |
| 10 | 23 | 10 | Pass | Pass | Pass | Pass | Pass | `lib/helper.py` received CNT[2]. Both importers pointed to it and both reverse pointers were present. |
| 11 | 23 | 10 | Pass | Pass | Pass | Pass | Pass | The optional literal disappeared from the notebook. The helper edges remained. |
| 12a, 12b | 23 | 10 | Pass | Pass | Pass | Pass | Pass | Both successive passes advanced 11 validation timestamps. All other fields and resources stayed the same. |
