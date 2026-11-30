# MoS₂ Growth Loop — board

The [board](index.html) shows the optical morphology of 17 independent growth runs confirmed to follow the current SOP as of November 30, 2026. Twelve runs have a complete four-component score. The other five lack reliable foreground for object measurements. The [run data](data.csv) describe the measurement object for every run.

## Adding a run

Use one row per confirmed run, with its growth date, published run label, `sop_id=salt_assisted_current_v1` and `metric_version=sop-morphology-v4`. Set `design_origin=ai` for a confirmed AI-designed temperature program. The web page reads the adjacent CSV over HTTP. Update the embedded snapshot from the same rows for offline use.

Set `measurement_object` to **Reviewed optical objects** for optical objects measured within a reviewed image domain, **Connected optical spots** when a measurable outline may join adjacent spots or include a halo, or **No reliable foreground** when a comparable object outline could not be established. The three groups contain 9, 3 and 5 runs, respectively. Connected spots are measured as single optical objects.

Record the four component scores and their eight geometry inputs. Keep missing measurements empty. A measured zero is valid. The board reports coverage against the original five components, whose weights sum to 0.98. With all four morphology components measured, `status=partial` and `measured_weight_fraction` is 0.76/0.98. The card reads **4/5 components · 77.55% measured weight**. With no reliable foreground the total is unavailable and measured weight is zero.

Record `optical_monolayer_dominance` separately as basal-like area divided by classified foreground area. Report it when classified area is positive and `unknown_foreground_fraction` is at most 0.50. Both columns use fractions of 0–1. Five runs have an eligible optical estimate. The original fifth component (weight 0.22) remains outside the current morphology score and the count of measured scoring components.

## Changing the metric

The morphology score combines size (0.40), sparsity (0.18), coverage (0.08) and regularity (0.10). For measured component scores $s_i$ with weights $w_i$, the total is

$$
W=\sum_i w_i,\qquad T=\frac{W}{0.76}\prod_i\max(s_i,0.001)^{w_i/W}.
$$

A total requires applicable object measurements and $W\geq 0.38$. All twelve scored runs have $W=0.76$. Optical monolayer dominance is an independent observation with zero weight in the total. The [score formulas](index.html#formulas) give the four component calculations. Version changes to the scoring rules and recalculate applicable runs.
