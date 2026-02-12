# GEM-LTE Feb2026 Sites Index

This directory contains climate model data for Mean Sea Level (MSL) tide gauge stations and climate indices analyzed using the GEM-LTE tidal modeling system.

> **See also**: [[Related-Resources]] for books, blog, and collaborative projects

## Climate Indices

Climate oscillations and indices representing large-scale ocean-atmosphere patterns:

### Pacific Ocean Indices
- [[NINO34]] - NINO3.4 region (5°N-5°S, 170°W-120°W), primary ENSO indicator
- [[NINO4]] - NINO4 region (5°N-5°S, 160°E-150°W), western Pacific ENSO
- [[NINO3]] - NINO3 region (5°N-5°S, 150°W-90°W), eastern Pacific ENSO
- [[NINO12]] - NINO1+2 region (0°-10°S, 90°W-80°W), coastal ENSO
- [[EMI]] - ENSO Modoki Index, central Pacific ENSO pattern
- [[PDO]] - Pacific Decadal Oscillation, North Pacific climate pattern
- [[M4]] - M4 North Pacific Gyre Oscillation
- [[IC3TSFC]] - IC3 tropical surface temperature reconstruction

### Atlantic Ocean Indices
- [[NAO]] - North Atlantic Oscillation, dominant N. Atlantic pattern
- [[AMO]] - Atlantic Multidecadal Oscillation
- [[TNA]] - Tropical North Atlantic index
- [[TSA]] - Tropical South Atlantic index
- [[M6]] - M6 Atlantic Niño index

### Indian Ocean Indices
- [[IOD]] - Indian Ocean Dipole
- [[IODW]] - IOD Western pole
- [[IODE]] - IOD Eastern pole

### Other Indices
- [[QBO30]] - Quasi-Biennial Oscillation at 30 hPa
- [[Darwin-SOI]] - Darwin Southern Oscillation Index

## Mean Sea Level Stations by Region

### Northern Europe

#### Scandinavia - [[Scandinavia-MSL]]
**Sweden** (14 sites)
- [[Site-76]] - Aarhus (actually Denmark, see below)
- [[Site-78]] - Stockholm
- [[Site-68]] - Landsort
- [[Site-69]] - Ölands Norra Udde
- [[Site-70]] - Kungsholmsfort
- [[Site-72]] - Ystad
- [[Site-73]] - Varberg
- [[Site-88]] - Ratan
- [[Site-179]] - Smögen
- [[Site-203]] - Furuögrund
- [[Site-330]] - Klagshamn

**Finland** (10 sites) - [[Finland-MSL]]
- [[Site-14]] - Helsinki (1857-2019)
- [[Site-57]] - Vaasa/Vasa
- [[Site-71]] - Hanko/Hangö
- [[Site-79]] - Oulu/Uleåborg
- [[Site-172]] - Mäntyluoto
- [[Site-229]] - Kemi
- [[Site-239]] - Turku/Åbo
- [[Site-240]] - Raahe/Brahestad
- [[Site-249]] - Föglö/Degerby (Åland Islands)
- [[Site-285]] - Kaskinen/Kaskö

**Norway** (7 sites) - [[Norway-MSL]]
- [[Site-47]] - Stavanger
- [[Site-58]] - Bergen
- [[Site-62]] - Oslo
- [[Site-302]] - Tregde

**Denmark** (11 sites) - [[Denmark-MSL]]
- [[Site-76]] - Aarhus
- [[Site-80]] - Esbjerg
- [[Site-81]] - Fredericia
- [[Site-82]] - København (Copenhagen)
- [[Site-89]] - Hirtshals
- [[Site-91]] - Frederikshavn
- [[Site-98]] - Slipshavn
- [[Site-113]] - Korsør

#### Central Europe - [[Central-Europe-MSL]]

**Germany** (3 sites)
- [[Site-7]] - Cuxhaven 2 (1843-2018)
- [[Site-8]] - Wismar 2 (1848-2018)
- [[Site-11]] - Warnemünde 2 (1855-2019)

**Netherlands** (7 sites) - [[Netherlands-MSL]]
- [[Site-20]] - Vlissingen
- [[Site-22]] - Hoek van Holland
- [[Site-23]] - Den Helder
- [[Site-24]] - Delfzijl
- [[Site-25]] - Harlingen
- [[Site-32]] - IJmuiden
- [[Site-236]] - West-Terschelling

**Poland**
- [[Site-2]] - Świnoujście (1811-1999)

**Belgium**
- (Site 413 - Oostende, listed in ID.yml but no directory)

#### Western Europe

**France** - [[France-MSL]]
- [[Site-1]] - Brest (1807-2019, longest European record)
- [[Brestexcl]] - Brest from 1880 (filtered dataset)

**United Kingdom** - [[UK-MSL]]
- [[Site-5]] - Holyhead
- [[Site-95]] - North Shields
- [[Site-202]] - Newlyn

#### Mediterranean

**Italy** - [[Italy-MSL]]
- [[Site-154]] - Trieste (1875-2020)

### Eastern Europe & Western Asia

**Georgia**
- [[Site-41]] - Poti (1874-2018)

**Ukraine**
- [[Site-42]] - Sevastopol (1910-1995)

### North America

#### United States Pacific Coast - [[US-Pacific-MSL]]
- [[Site-127]] - Seattle, WA (1899-2020)
- [[Site-10]] - San Francisco, CA (1854-2020, 2nd longest US record)
- [[Site-155]] - Honolulu, HI (1905-2020)
- [[Site-245]] - Los Angeles, CA
- [[Site-256]] - La Jolla (Scripps Pier), CA

#### United States Atlantic Coast - [[US-Atlantic-MSL]]
- [[Site-183]] - Portland, ME (1912-2020)
- [[Site-234]] - Charleston, SC (1921-2020)

#### United States Gulf Coast - [[US-Gulf-MSL]]
- [[Site-161]] - Galveston II (Pier 21), TX
- [[Site-246]] - Pensacola, FL

#### United States Alaska
- [[Site-225]] - Ketchikan, AK (1919-2020)

#### Panama
- (Site 163 - Balboa, listed in ID.yml but no directory)

### Pacific Region

#### Australia - [[Australia-MSL]]
- [[Site-111]] - Fremantle, WA (1897-2020)
- [[Denison]] - Fort Denison (Sydney area, special study)

## Special Data Sets

- [[Denison]] - Fort Denison historical tide gauge analysis
- [[Brestexcl]] - Brest filtered/excluded interval analysis

## Organization Notes

- **Numbered directories** (1, 2, 5, 7, 8, 10, 11, 14, etc.) correspond to PSMSL (Permanent Service for Mean Sea Level) station codes
- **Named directories** (nino34, amo, nao, etc.) contain climate index data
- Each site directory contains:
  - `.dat` files - time series data
  - `.par` files - optimized LTE model parameters
  - `.p` files - JSON format parameters
  - `.csv` files - results and comparisons
  - `dlod_ref.dat` - day length of day reference forcing
  - `dlod_compare.csv` - model vs observation comparison

## Data Coverage

- **Climate Indices**: Typically 1880-2025 (145 years)
- **European MSL**: Many records from 1800s (Brest from 1807)
- **US MSL**: Primarily 1850s-present (San Francisco from 1854)
- **Pacific MSL**: Primarily late 1800s-present

## Cross-References

See [[ID.yml]] for complete station metadata including:
- Precise coordinates (latitude/longitude)
- Data quality scores
- Start/stop years
- PSMSL station codes
- Country affiliations

---

*Generated from experiments/Feb2026 directory structure and ID.yml metadata*
