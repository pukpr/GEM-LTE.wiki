# Site 1: Brest, France

**PSMSL Code**: 190  
**Location**: Brest, Brittany, France  
**Coordinates**: 48.38°N, 4.49°W  
**Data Coverage**: 1807-2019 (212 years)  
**Quality Score**: 89.75%  
**Regional Index**: 90

## Overview

Brest holds one of the world's longest continuous sea level records, making it a cornerstone dataset for global sea level research and climate change studies. Located on the Atlantic coast of Brittany, it provides unparalleled insight into 19th and 20th century ocean dynamics.

## Historical Significance

- **Longest European tide gauge record** (212 years)
- **Among world's top 5 longest records**
- Continuous operation through Napoleonic Wars, WWI, WWII
- Critical baseline for Atlantic Ocean sea level rise estimates
- Reference station for French geodetic networks

## Data Record Details

The exceptional length comes with some caveats reflected in the 89.75% quality score:
- **1807-1850**: Earlier measurements less frequent, some reconstruction
- **1850-present**: High-quality, nearly continuous record
- **WWII period**: Some data gaps during German occupation
- Multiple gauge relocations over 212 years (datum adjustments documented)

## Geographic Context

Brest's location makes it ideal for Atlantic studies:
- **Atlantic Ocean exposure**: Direct oceanic influence, minimal coastal complexity
- **NAO sensitivity**: Strong correlation with North Atlantic Oscillation
- **Mid-latitude position**: Captures both subtropical and subpolar signals
- **Major port**: Long history of maritime observations

## LTE Modeling

The Brest dataset in Feb2026 includes special analyses:
- **Multiple filtered versions**: `brest.dat`, `brest1880.dat`, `brest_1880.txt`
- **Brestexcl variant**: Excluding certain intervals for comparison
- Extensive parameter optimization showing strong tidal forcing signatures
- Long record enables robust harmonic decomposition

### Key Tidal Components
- Dominant semidiurnal tides (M2, S2)
- Significant diurnal inequality
- Long-period modulation by lunar nodal cycle (18.6 years)
- Chandler wobble correlation (~433 days)

## Sea Level Trends

Brest shows classic 20th century sea level rise pattern:
- ~1.5-2 mm/year average rise over full record
- Acceleration visible in recent decades
- Decadal variability linked to AMO and NAO
- Strong seasonal cycle (~20 cm range)

## Related Indices

Brest sea level correlates with:
- [[AMO]] - Atlantic Multidecadal Oscillation
- [[NAO]] - North Atlantic Oscillation
- [[TNA]] - Tropical North Atlantic
- Regional atmospheric pressure patterns

## Special Datasets

**Brestexcl**: Filtered version removing certain problematic intervals:
- See [[Brestexcl]] for details on exclusion criteria
- Used for testing parameter sensitivity to data quality
- Directory: `experiments/Feb2026/brestexcl/`

## Directory Contents

`experiments/Feb2026/1/` contains:
- `1.dat` - Full 1807-2019 monthly mean sea level
- Multiple parameter files showing optimization history
- Comparison with climate indices

Additional Brest-related directories:
- `brest/` - Alternative processing
- `brestexcl/` - Filtered dataset variant

## Scientific Impact

This record has been cited in:
- IPCC sea level rise assessments
- Glacial isostatic adjustment models
- Tidal evolution studies
- Atlantic Ocean circulation research

## Data Sources

- PSMSL (Permanent Service for Mean Sea Level)
- REFMAR (French sea level network)
- SONEL (GPS positioning for vertical motion)

## References

Back to: [[Feb2026-Sites-Index]] | [[France-MSL]] | [[Atlantic-Stations]]

**Key Papers:**
- Wöppelmann et al. (2006): Brest sea level record GPS analysis
- Woodworth et al. (2009): Evidence for century-timescale acceleration
