# MoS₂ Growth Loop — board

A few numbers per growth run, so everyone can see the trend.

## Adding a run

Edit `data.csv` (on GitHub, open the file, choose the pencil icon, add a line and commit). The page reads this file on load. Follow the existing column order.

- `date` — growth date in `YYYY-MM-DD` format. Leave unverified dates empty.
- `run` — the lab’s run number. The historical rows retain their original IDs, selected magnification and view counts.
- The ten panels follow the October 28, 2026 optical morphology report. **Metric definitions** gives the units and meaning of every displayed measurement. **All runs** includes the remaining measurable size, density and shape statistics, and the unknown layer area fraction.
- Store area and count fractions as values from 0 to 1. Write zero for a measured zero and leave unavailable values empty. To enter either layer fraction of classified growth, supply an optical layer map, its unknown-area fraction and a positive classified growth area.
- `metric_version` — use `v2` for the October 28 definitions and the measurement convention below.
- `note` — record magnification, number of views and any limitation needed to interpret the row.

The existing 53 rows use the original selection of views from `historical_20261016`. The archive provides v1 measurements. The original per-image masks were not supplied. v2 reconstructs them from the original images using the historical segmentation method. Recomputed coverage can differ from v1. Rho summaries pool eligible objects at the selected magnification, giving each object equal weight. Complete objects and contours with at most 5% boundary contact relative to their perimeter qualify for size statistics. Shape summaries use objects clear of the image boundary and masked-out pixels. Coverage uses the union of growth-mask pixels divided by valid image pixels. Coverage, count and density are averaged across views. Physical sizes and densities depend on the recorded pixel calibration. Compare at the same magnification. Merged regions can register as a single object. Historical records have no validated optical layer maps, so Monolayer Dominance, Multilayer Fraction of Growth and Unknown Layer Area are blank.

Only numbers and short run notes belong here. Images, temperature programs and discussion stay elsewhere.

## Changing the metric

After agreement at the weekly meeting, update the metric definitions and `VERSION` in `index.html` and recompute earlier runs with the same measurement convention. The graphs show rows for the current version and leave gaps at unavailable measurements.
