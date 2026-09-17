# CMRxRecon 2026 Evaluation

## Using Val_Score2026_v3.py

```bash
python Val_Score2026_v3.py -i /path/to/submission.zip -t R1 -g /path/to/ground-truth -x /path/to/example-data -o /path/to/output
```

- `-i`: Submission file or directory to evaluate.
- `-t`: Task type: `R1`, `R2`, `S1`, or `S2`.
- `-g`: Ground-truth root directory.
- `-x`: Example-data directory used to validate the directory structure.
- `-o`: Output directory for evaluation results.

For task `R2`, also specify the FlowVN baseline directory with
`--flowvn_dir /path/to/flowvn`.

## Corrmap Data

`ChallengeData_GT_corrmap.zip` contains the precomputed `corrmap.npz` files
used during evaluation. Extract it into the ground-truth root directory while
preserving its directory structure.

```bash
unzip ChallengeData_GT_corrmap.zip -d /path/to/ground-truth
```
