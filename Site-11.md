# Site 11: Warnemünde 2, Germany

**PSMSL Code**: 120  
**Location**: Warnemünde, Germany  
**Coordinates**: 54.17°N, 12.10°E  
**Data Coverage**: 1855-2019 (164 years)  
**Quality Score**: 99.75% (excellent)  
**Regional Index**: 20

## Overview

Warnemünde is one of the longest continuous tide gauge records in the Baltic Sea, located at the mouth of the Warnow River on Germany's northern coast. This site provides critical data for understanding Baltic Sea level changes and regional glacial isostatic adjustment.

## Historical Significance

- **Third-oldest German record** after Cuxhaven (1843) and Wismar (1848)
- **164-year span** provides excellent long-term sea level trend analysis
- Nearly complete record (99.75% data availability)
- Important for Baltic Sea circulation studies

## Geographic Context

Warnemünde sits in the southern Baltic Sea, influenced by:
- **Glacial isostatic rebound**: Land rising ~1-2 mm/year from post-glacial adjustment
- **Baltic Sea dynamics**: Sensitive to atmospheric pressure variations (inverted barometer effect)
- **Riverine effects**: Warnow River freshwater discharge
- **Storm surge exposure**: Vulnerable to winter storm-driven water level extremes

## LTE Modeling Results

The Feb2026 dataset shows strong tidal forcing correlations at Warnemünde:
- Primary constituents: M2 (semidiurnal), K1 (diurnal)
- Significant modulation by Chandler wobble period
- Long-period atmospheric loading effects captured by LPAP terms

## Related Sites

**Nearby Baltic Stations:**
- [[Site-8]] - Wismar 2, Germany (50 km west)
- [[Site-7]] - Cuxhaven 2, Germany (North Sea connection)
- [[Site-2]] - Świnoujście, Poland (160 km east)

**Regional Network:**
- [[Site-76]] - Aarhus, Denmark (Baltic entrance)
- [[Site-14]] - Helsinki, Finland (northern Baltic)

## Directory Contents

`experiments/Feb2026/11/` contains:
- `11.dat` - Monthly mean sea level time series
- `lt.exe.11.dat.par` - Optimized LTE model parameters
- `dlod_ref.dat` - Day length variations (tidal forcing)
- `dlod_compare.csv` - Model-observation comparisons
- Multiple parameter optimization variants (lt.exe.par.11_cc, etc.)

## Applications

This long, high-quality record is valuable for:
- **Climate change studies**: Robust sea level rise quantification
- **Glacial rebound modeling**: Constraining vertical land motion
- **Storm surge analysis**: Extreme event frequency/magnitude trends
- **Tidal analysis**: Long-term tidal constituent evolution

## Data Notes

- Part of PSMSL (Permanent Service for Mean Sea Level) network
- Data quality exceptionally high (99.75% completeness)
- Some gaps during WWI/WWII periods (common for European gauges)

## References

Back to: [[Feb2026-Sites-Index]] | [[Germany-MSL]] | [[Baltic-Sea-Network]]
