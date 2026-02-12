# NAO: North Atlantic Oscillation

**Type**: Atlantic Ocean atmospheric index  
**Code**: -9  
**Region**: North Atlantic (55°N, 25°W nominal center)  
**Data Coverage**: 1880-2025  
**Quality**: 100.0%

## Description

The North Atlantic Oscillation (NAO) is the dominant mode of atmospheric variability over the North Atlantic region, representing the pressure difference between the Icelandic Low and the Azores High. It profoundly influences weather patterns, sea level, and ocean circulation across Europe and eastern North America.

## Physical Mechanism

The NAO represents a north-south dipole in atmospheric mass:
- **Positive NAO**: Strong pressure gradient, enhanced westerlies, mild wet European winters
- **Negative NAO**: Weak gradient, blocked flow patterns, cold dry European winters

Unlike ENSO (ocean-driven), NAO is primarily atmospheric but has ocean feedbacks.

## Climate Impacts

**Europe:**
- Winter temperature variability (±5°C anomalies)
- Precipitation patterns (wet northwest, dry Mediterranean in NAO+)
- Storm track position

**North America:**
- Labrador region temperature
- East Coast storm frequency

**Ocean:**
- Gulf Stream position and intensity
- Subpolar gyre strength
- North Atlantic SST patterns

## LTE Tidal Forcing Perspective

The GEM-LTE analysis of NAO suggests:
- Significant correlation with lunar tidal cycles (13.6 day, 27.3 day)
- Possible modulation by Chandler wobble (433 day period)
- Draconic month influence on atmospheric mass distribution

This is controversial as NAO is conventionally viewed as intrinsic atmospheric chaos. However, tidally-driven ocean dynamics may provide subtle organizing influences on atmospheric circulation.

## Timescales

- **Daily-weekly**: Synoptic weather variations
- **Monthly-seasonal**: Persistent phase-locked patterns
- **Interannual**: ~2-8 year quasi-periodicity
- **Multidecadal**: Low-frequency trends (AMO interaction)

## Measurement

NAO index typically calculated as:
- Normalized pressure difference: Lisbon (Portugal) minus Stykkisholmur (Iceland)
- Or principal component of North Atlantic SLP field
- Station-based vs PC-based indices highly correlated

## Related Climate Patterns

- [[AMO]] - Atlantic Multidecadal Oscillation (ocean component)
- [[TNA]] - Tropical North Atlantic (low-latitude coupling)
- [[Site-1]] - Brest, France (sea level response)
- [[Site-95]] - North Shields, UK (storm surge correlation)

## Feb2026 Dataset

`experiments/Feb2026/nao/` contains:
- `nao.dat` - Monthly NAO index (1880-2025)
- `nao_raw.dat`, `nao_gib.dat` - Alternative formulations
- `lt.exe.nao.dat.par` - Optimized LTE model parameters
- Extensive parameter tuning runs showing harmonic fits

Key results:
- Correlation coefficients ~0.3-0.5 with tidal forcing
- Phase relationships with lunar cycles
- Modulation by 18.6-year nodal tide

## Prediction Implications

If tidal forcing provides even modest NAO predictability:
- **Monthly-seasonal forecasts**: Lunar cycle phasing could aid outlooks
- **Climate services**: European energy/agriculture sectors benefit
- **Extreme event probability**: Storm track positioning more forecastable

## Scientific Debate

**Conventional view**: NAO is chaotic atmospheric internal variability
**Tidal hypothesis**: External (lunar) forcing provides weak organizational structure

GEM-LTE results suggest the truth lies between: tidally-forced ocean may nudge atmospheric circulation patterns at specific phases.

## References

Back to: [[Feb2026-Sites-Index]] | [[Atlantic-Indices]]

**Key Papers:**
- Hurrell (1995): Original NAO index construction
- Walker & Bliss (1932): Early recognition of North Atlantic seesaw
- Keeling & Whorf (2000): Lunar tidal influence hypothesis
