# AMO: Atlantic Multidecadal Oscillation

**Type**: Atlantic Ocean SST pattern  
**Code**: -3  
**Region**: North Atlantic (35°N, 41°W nominal center)  
**Data Coverage**: 1880-2025  
**Quality**: 100.0%

## Description

The Atlantic Multidecadal Oscillation (AMO) represents basin-wide sea surface temperature (SST) variations in the North Atlantic Ocean, with a characteristic period of 60-80 years. It profoundly influences Atlantic hurricane activity, Sahel rainfall, North American and European summer climate, and global temperature trends.

## Physical Characteristics

**Warm Phase (AMO+):**
- North Atlantic SSTs ~0.2-0.4°C above average
- Enhanced Atlantic hurricane activity
- Wet Sahel conditions
- Warm summers in North America/Europe

**Cold Phase (AMO-):**
- North Atlantic SSTs below average
- Reduced hurricane frequency/intensity
- Sahel drought conditions
- Cooler Northern Hemisphere summers

## Historical Record

The AMO index shows clear multidecadal swings since 1880:
- **1880-1925**: Cold phase
- **1925-1965**: Warm phase
- **1965-1995**: Cold phase
- **1995-2020s**: Warm phase

Recent warming complicates AMO analysis due to superimposed anthropogenic trend.

## Physical Mechanism Debate

**Leading hypotheses:**
1. **AMOC variability**: Changes in Atlantic Meridional Overturning Circulation
2. **External forcing**: Solar, volcanic, anthropogenic aerosols
3. **Tidal resonance**: GEM-LTE perspective suggests lunar tidal modulation
4. **Stochastic integration**: Atmospheric noise integrated by ocean

Likely all contribute to varying degrees.

## GEM-LTE Tidal Analysis

The Feb2026 results suggest AMO correlates with:
- **18.6-year lunar nodal cycle** (multiple harmonics create ~65-year beat)
- **Perigean spring tide variations** (8.85-year cycle)
- **Chandler wobble modulation** (433-day period)

Key findings:
- Strong correlation with long-period tidal constituents
- Phase relationships consistent with ocean basin resonance
- Multidecadal timescale emerges from tidal frequency beating

## Climate Impacts

**Atlantic Hurricanes:**
- AMO+ phases: +40% major hurricane frequency
- Modulates seasonal forecasts

**Rainfall:**
- Sahel: Strong positive correlation
- Amazon: Drought during AMO+/NAO+ combination
- North American monsoon intensity

**Fisheries:**
- North Atlantic cod stock fluctuations
- Caribbean coral bleaching risk

**Temperature:**
- Summer temperature across Northern Hemisphere
- Modulates anthropogenic warming signal

## Global Teleconnections

AMO influences climate far beyond the Atlantic:
- [[NINO34]]: Weak modulation of ENSO behavior
- [[NAO]]: Low-frequency NAO phase preference
- Indian monsoon rainfall
- Pacific Decadal Oscillation interaction

## Predictability

If tidally forced as GEM-LTE suggests:
- **Decadal forecasts**: Lunar orbital parameters known centuries ahead
- **Hurricane season outlooks**: Improved multi-year predictions
- **Drought early warning**: Sahel climate services

## Measurement Caveats

AMO index calculation controversies:
- **Detrending method**: Linear vs polynomial vs no detrend
- **Spatial domain**: Full North Atlantic vs tropical only
- **Anthropogenic removal**: How to separate forced vs internal signal

Feb2026 uses standard detrended North Atlantic SST index.

## Related Climate Patterns

- [[NAO]] - North Atlantic Oscillation (atmospheric component)
- [[TNA]] / [[TSA]] - Tropical Atlantic indices
- [[Site-1]] - Brest sea level (AMO signature in MSL)
- [[PDO]] - Pacific counterpart

## Directory Contents

`experiments/Feb2026/amo/` contains:
- `amo.dat` - Monthly AMO index (1880-2025)
- `lt.exe.amo.dat.par` - Optimized LTE parameters
- Multiple parameter tuning runs (AMO-IDATE series)
- Cross-correlation with tidal forcing

Notable results:
- CC ~0.4-0.6 with optimal tidal parameters
- 18.6-year signal clearly present
- Multidecadal beat pattern reproduced

## Scientific Significance

AMO challenges:
- **Attribution**: Natural vs anthropogenic contributions
- **Prediction**: Can we forecast decades ahead?
- **Mechanism**: Ocean circulation vs external forcing?

GEM-LTE offers testable tidal forcing hypothesis with clear predictions.

## References

Back to: [[Feb2026-Sites-Index]] | [[Atlantic-Indices]]

**Key Papers:**
- Schlesinger & Ramankutty (1994): Original identification
- Kerr (2000): "A North Atlantic climate pacemaker"
- Trenberth & Shea (2006): Anthropogenic contamination issues
- Keeling & Whorf (1997): Lunar tidal forcing hypothesis
