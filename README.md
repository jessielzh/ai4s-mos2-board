# MoS₂ Growth Loop — board

The [board](index.html) shows a 0–1 optical morphology score for each independent growth run confirmed to follow the current SOP. On November 30, 2026, 14 of 17 runs have a partial score. E087 and E088 have film-like morphology. Individual flakes could not be resolved reliably in 261128.02. All three retain their missing-score reason in [data.csv](data.csv).

## Adding a run

Use one row per confirmed run, with its growth date, run label, `sop_id=salt_assisted_current_v1` and `metric_version=v2.4`. Set `design_origin=ai` for a confirmed AI-designed temperature program. On a web server, the page reads the adjacent CSV. Regenerate the embedded snapshot from the same reviewed rows for offline use.

For a scored run, retain the four component scores, their eight optical inputs and the measured weight fraction. A numeric zero is a measured value. For an unavailable total, record the reason and leave the score and its inputs empty.

## Changing the metric

For measured components with scores $s_i$ and weights $w_i$, the v2.4 total is

$$
W=\sum_i w_i,\qquad T=\frac{W}{0.98}\prod_i\max(s_i,0.001)^{w_i/W}.
$$

The total requires resolvable isolated flakes and $W\geq 0.49$. The [score formulas](index.html#formulas) give the four component calculations.

For the 14 partial scores, $W=0.40+0.18+0.08+0.10=0.76$ (size, sparsity, coverage, regularity). Monolayer weight 0.22 is unmeasured across these 17 runs. Include the formal monolayer measurement and its component when it contributes to a future total. Version changes to the scoring rules and recalculate applicable runs.
