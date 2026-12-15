# MoS₂ Growth Loop — board

The [board](index.html) covers 21 independent growth runs confirmed to follow the current SOP through December 12, 2026. A complete four-component score is available for 16 runs. The other 5 lack reliable foreground for object measurements. Clear **Scored runs only** to show every run. The [run data](data.csv) contain all 21 rows regardless of the display settings.

The December 12 run has a frame density of 120.111 objects/mm², close to the point where the sparsity score reaches zero at 120 objects/mm². Small changes in the sampled region can change its ranking relative to December 9. The table retains the full valid image domain for both runs.

## Adding a run

Use one row per confirmed run, with its growth date, public run label, `sop_id=salt_assisted_current_v1` and `metric_version=sop-morphology-v4`. Set `design_origin=ai` for a confirmed AI-designed temperature program. A blank origin includes human designs and runs of unconfirmed design origin. The web page reads the adjacent CSV over HTTP. Update the embedded snapshot from the same rows for offline use.

Set `measurement_object` to **Reviewed optical objects** for objects measured within a reviewed image domain, **Connected optical spots** when an outline may join adjacent spots or include a halo, or **No reliable foreground** when a comparable outline could not be established. These groups contain 9, 7 and 5 runs, respectively. Count each connected spot once. Coverage describes the valid imaged area. Magnification, field selection and segmentation can affect comparisons between runs.

Record the four component scores and their eight geometry inputs. Keep missing measurements empty. A measured zero is valid. The board reports coverage against the original five components, whose weights sum to 0.98. With all four morphology components measured, `status=partial` and `measured_weight_fraction` is 0.76/0.98. The card reads **4/5 components · 77.55% measured weight**. With no reliable foreground the total is unavailable and measured weight is zero.

Record `optical_monolayer_dominance` separately as basal-like area divided by classified foreground area. Report it when classified area is positive and `unknown_foreground_fraction` is at most 0.50. Both columns use fractions of 0–1. An optical estimate is available for 5 runs. Physical layer counts require independent measurements at the same locations.

## Changing the metric

The morphology score combines size (0.40), sparsity (0.18), coverage (0.08) and regularity (0.10). For measured component scores $s_i$ with weights $w_i$, the total is

$$
W=\sum_i w_i,\qquad T=\frac{W}{0.76}\prod_i\max(s_i,0.001)^{w_i/W}.
$$

A total requires applicable object measurements and $W\geq 0.38$. All 16 scored runs have $W=0.76$. Optical monolayer dominance is an independent observation with zero weight in the total. The [score formulas](index.html#formulas) give the four component calculations. Version changes to the scoring rules and recalculate applicable runs.
