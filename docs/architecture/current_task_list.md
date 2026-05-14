# Current Task List

* **Note:** Order is important

## Where ChaosMagPy fits

Yes, after interim EDA, the next major script should be a Swarm preprocess script for 1-minute aggregation and CHAOS-related preparation. But the order matters.

The correct place for ChaosMagPy is **before fusion**, not after. ChaosMagPy is used to compute model fields and derive residualized magnetic quantities from Swarm spacecraft observations, and the package is explicitly designed to synthesize internal and external magnetic field components from the CHAOS model. If you want residual Swarm magnetic features rather than raw spacecraft field values, you should compute those on the Swarm stream itself before you join to OMNI/GOES/SuperMAG. [chaosmagpy.readthedocs](https://chaosmagpy.readthedocs.io/en/master/usage.html)

## Recommended order

Here is the scientifically defensible order:

1. Download raw source data.
2. Clean to interim source tables.
3. Source-level interim EDA.
4. Source-specific preprocess:
- cadence conversion to 1 minute,
- flag-aware filtering/masking rules,
- coordinate/model preparation,
- ChaosMagPy residual computation for Swarm if used. [notebooks.vires](https://notebooks.vires.services/notebooks/07a1_sw-chaosmagpy)
5. Preprocessed-source EDA, if needed for sanity.
6. Time-safe fusion into station-time master table.
7. Fused-data EDA.
8. Feature engineering, including lags, rolling windows, coupling functions, local-time features, missingness flags.
9. Build ML-ready dataset.
10. Leakage-safe modeling and evaluation.

## Why Chaos goes before fusion

Do not fuse raw 1 Hz spacecraft magnetic vectors and only later decide how to residualize them. That creates three problems:

- You carry physically mixed representations into the fusion table.
- You risk inconsistent handling across satellites and months.
- You make source-level QA of model-data residuals much harder.

Instead, decide at the Swarm preprocessing stage whether your downstream Swarm feature family is:
- raw field components,
- 1-minute aggregates of raw field,
- CHAOS residual components,
- or both raw and residualized summaries.

That decision belongs before the fused master table. ChaosMagPy computes model fields from time, radius, colatitude, and longitude, so it is naturally a source-preprocess operation on the Swarm orbit stream. [chaosmagpy.readthedocs](https://chaosmagpy.readthedocs.io/en/master/classes/chaosmagpy.chaos.CHAOS.html)


