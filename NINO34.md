# NINO3.4 Climate Index

**Type**: Pacific Ocean ENSO indicator  
**Code**: -1  
**Region**: Equatorial Central Pacific (5°N-5°S, 170°W-120°W)  
**Data Coverage**: 1880-2025  
**Quality**: 100.0%

## Description

The NINO3.4 index is the primary indicator for El Niño-Southern Oscillation (ENSO) events, measuring sea surface temperature anomalies in the central equatorial Pacific Ocean. This region bridges the eastern Pacific (NINO3) and western Pacific (NINO4) zones, making it particularly sensitive to both traditional eastern Pacific El Niño events and central Pacific "Modoki" events.

## Significance

NINO3.4 is the most widely used ENSO index in climate science because:
- Captures both eastern and central Pacific ENSO variations
- Strong correlation with global climate impacts
- Standard metric for defining El Niño/La Niña events
- Used by NOAA/CPC for official ENSO status determinations

## LTE Modeling Context

In the GEM-LTE framework, NINO3.4 serves as:
- Primary validation target for tidal forcing models
- Test case for harmonic decomposition of climate oscillations
- Reference for comparing modulation parameter effectiveness

The Feb2026 dataset includes extensive parameter optimization runs showing tidal forcing can explain significant ENSO variance through:
- Long-period tidal constituents (27.3 day, 13.6 day cycles)
- Draconic and anomalistic lunar cycles
- Modulation by Chandler wobble and LOD variations

## Directory Contents

`experiments/Feb2026/nino34/` contains:
- `nino34.dat` - Monthly SST anomaly time series (1880-2025)
- `lt.exe.nino34.dat.par` - Optimized LTE parameters
- Model-data comparison outputs
- Correlation metrics and phase analysis

## Related Indices

- [[NINO4]] - Western Pacific ENSO
- [[NINO3]] - Eastern Pacific ENSO
- [[EMI]] - ENSO Modoki Index (central Pacific variant)
- [[PDO]] - Pacific Decadal Oscillation (longer timescale)

## References

Back to: [[Feb2026-Sites-Index]]
