# Data Quality Notes

## 2026-08-27: Profile 419 removed

Profile 419 and its metadata row were removed from this repository. The
collector configuration for this profile used the same MMIX endpoint as valid
profile 246, but associated the measurements with PeeringDB IXP 4176 (PIT
Honduras). The profile therefore duplicated MMIX measurements and attributed
them to the wrong IXP.

The correction removes these files and records:

- `data/profiles/419_traffic_profile.parquet`
- The `index = 419` row in `data/metadata.csv`

No other profile was changed. Profile 246 remains the valid MMIX profile.
Profile 386 remains the profile associated with PIT Honduras.

### Impact assessment

The removed profile averaged 61.030 Gbps over the published 2023-2024
timeline. Its contribution ranged from 0.0181% to 0.0478% of the plotted global
daily mean and from 0.1027% to 0.3282% of the plotted South America aggregate.
A sensitivity analysis over the archived figure inputs changed tested traffic
growth estimates by at most 0.087 percentage points. Removing the profile
changed the Pearson correlation between log traffic and spectral entropy by
0.000134. These differences do not affect the paper's conclusions.
