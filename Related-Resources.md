# Related Resources and Publications

This page catalogs external resources, publications, and collaborative projects related to GEM-LTE (GeoEnergyMath Laplace's Tidal Equations) modeling work.

## Primary Book

### Mathematical Geoenergy

**Authors**: Paul Pukite, Dennis Coyne, Daniel Challou  
**Publisher**: Wiley-AGU (American Geophysical Union)  
**Publication Date**: March 2019  
**ISBN**: 978-1-119-43084-0

**Purchase Links:**
- [Wiley Official Page](https://www.wiley.com/en-us/Mathematical+Geoenergy%3A+Discovery%2C+Depletion%2C+and+Renewal-p-9781119430841)
- [Amazon](https://www.amazon.com/Mathematical-Geoenergy-Discovery-Depletion-Geophysical/dp/1119430844)

**Description:**

*Mathematical Geoenergy: Discovery, Depletion, and Renewal* presents a unified mathematical framework for understanding natural resource dynamics and climate patterns through geophysical modeling. The book covers:

- **Oil depletion analysis**: Production decline curves, discovery models, reserve estimation
- **Climate oscillations**: ENSO, QBO, tidal forcing of ocean-atmosphere patterns
- **Tidal dynamics**: Laplace's Tidal Equations applied to climate indices
- **Statistical mechanics**: Applying physics principles to geoscience problems

**Relevance to GEM-LTE:**

The climate oscillation chapters (particularly ENSO modeling) form the theoretical foundation for the GEM-LTE software. Key concepts implemented in this codebase:

- **Laplace's Tidal Equations (LTE)**: Nonlinear differential equations governing atmospheric/oceanic wave behavior
- **Tidal forcing mechanisms**: Lunar cycles (draconic, anomalistic, tropical months)
- **Chandler wobble modulation**: 433-day polar motion period
- **Harmonic decomposition**: Fourier analysis of climate index time series
- **Modulation theory**: Long-period amplitude and phase variations

The book's ENSO analysis demonstrated correlation coefficients exceeding 0.8 between tidal forcing models and Niño3.4 observations, motivating the development of this optimization software.

**Citations:**

Cite the book as:
```
Pukite, P., Coyne, D., & Challou, D. (2019). Mathematical Geoenergy: 
Discovery, Depletion, and Renewal. AGU/Wiley. doi:10.1002/9781119434351
```

---

## Blog and Online Resources

### GeoEnergyMath.com

**URL**: https://GeoEnergyMath.com

**Description:**

The GeoEnergyMath blog serves as the ongoing research notebook and publication platform for developments in mathematical geoscience modeling. Updated regularly with:

- **ENSO model refinements**: Latest parameter fits, correlation improvements
- **Tidal forcing analysis**: New insights into lunar cycle influences
- **QBO modeling**: Quasi-Biennial Oscillation predictions
- **Sea level studies**: Tide gauge analysis, regional sea level patterns
- **IOD, AMO, NAO**: Modeling other climate indices with tidal forcing
- **Code snippets**: Example calculations, visualization scripts
- **Peer interaction**: Comments and discussions with climate science community

**Key Blog Series:**

- **ENSO series**: Multi-year investigation of El Niño predictability
- **Tidal constituents**: Detailed analysis of specific lunar cycles
- **Model validation**: Comparing predictions against observations
- **Literature reviews**: Critiques of conventional ENSO theories

**Connection to GEM-LTE:**

Many of the parameter files in `experiments/Feb2026/` originated from analyses first documented on the blog. Blog posts often show:
- Screenshots of model outputs
- Parameter exploration rationale
- Failed approaches (valuable negative results)
- Incremental improvements leading to current optimal configurations

The blog provides the "lab notebook" context for understanding why specific parameter choices were made in the production runs.

**Research Philosophy:**

The blog embodies open science principles:
- Share methods and code
- Publish iterative results, not just final polished papers
- Engage with critics and skeptics
- Make data and tools accessible

---

### GeoEnergy Math repos

These were scratch pad repositories for exploring concepts

**GitHub**: https://github.com/pukpr/GeoEnergyMath
**Lineage**: [GeoEnergyMath Lineage](https://github.com/pukpr/GEM-LTE/blob/main/docs/GeoEnergyMath-Lineage.md) - traces which Ada sources, data files, and runtime conventions carried from GeoEnergyMath into GEM-LTE
**GIST**:   https://gist.github.com/pukpr/

### My Earth sciences GitHub page

**GitHub.io**:  https://Pukite.com

---

## Collaborative Projects


### Azimuth Project

**GitHub**: https://github.com/azimuth-project  
**Forum**:  https://github.com/orgs/azimuth-project/discussions

**Description:**

The Azimuth Project is a collaborative, international effort to create tools and resources for understanding and addressing environmental challenges. Founded by mathematical physicist John Baez, it brings together scientists, programmers, and concerned citizens to work on climate science, renewable energy, and mathematical ecology.

**Subprojects Relevant to GEM-LTE:**

1. **Climate data analysis**: Time series processing tools
2. **ENSO modeling**: Alternative approaches to El Niño prediction
3. **Network theory**: Climate network analysis
4. **Open data initiatives**: Making climate datasets accessible
5. **Education**: Teaching materials on climate science and math

**Collaborative History:**

The GEM-LTE modeling work has been discussed extensively in Azimuth Project forums and blog comments:
- Peer review of tidal forcing hypotheses
- Technical critiques improving model robustness
- Suggestions for statistical validation methods
- Comparisons with other ENSO modeling approaches

**Community Values Alignment:**

Both projects share:
- **Open source**: Code freely available for scrutiny and reuse
- **Reproducibility**: Document methods sufficiently for independent verification
- **Interdisciplinary**: Combine physics, mathematics, computation, geoscience
- **Practical focus**: Build tools that advance understanding and prediction

**Resources from Azimuth:**

- [Archived Forum discussions on ENSO](https://web.archive.org/web/20190130165945/http://azimuthproject.org/azimuth/show/Azimuth+Project) -- the original forum was deleted
- [John Baez's blog series on El Niño](https://johncarlosbaez.wordpress.com/category/climate/)
- Network analysis tools applicable to climate data
- Educational materials on differential equations in climate science

---

## Academic Papers and Preprints

### Key Publications Using GEM-LTE Approach

*(Note: This section would list peer-reviewed papers once published. Current status is book chapter and blog-based dissemination.)*

**Preprint locations:**
- arXiv.org (search: "Pukite ENSO" or "tidal forcing climate")
- ResearchGate
- Personal website archives

### Conference Presentations

GEM-LTE results have been presented at:
- AGU (American Geophysical Union) Fall Meetings
- Online climate science seminars
- Azimuth Project discussions

---

## Related Software Projects

### Data Sources Used by GEM-LTE

**PSMSL** (Permanent Service for Mean Sea Level)  
https://www.psmsl.org/  
Source for tide gauge data in Feb2026 MSL sites

**NOAA Climate Indices**  
https://www.esrl.noaa.gov/psd/data/climateindices/  
Source for ENSO, NAO, AMO, PDO indices

**IERS** (International Earth Rotation Service)  
https://www.iers.org/  
Source for dLOD (day length) and polar motion data

### Complementary Tools

**Project-specific interactive tools:**
- [Pukite QBO Pressure-Level Explorer](https://pukpr.github.io/GEM-LTE/pukite-qbo.html) - simple interactive QBO simulator for exploring pressure-level behavior and sideband settings in the browser
- [GEM-LTE Holdout Validation Viewer](https://pukpr.github.io/GEM-LTE/gem-lte-results.html) - interactive dashboard for browsing 1940-1970 holdout-validation results across tide gauges and climate indices
- [Chandler Wobble Explorer](https://pukpr.github.io/ChandlerWobble/) - interactive visualization for exploring Chandler wobble and related Earth-orientation behavior

**General climate data analysis:**
- Python climate libraries (xarray, netCDF4)
- R packages for time series analysis
- MATLAB Climate Data Toolbox

**Tidal Prediction:**
- XTide (harmonic tidal prediction)
- T_Tide (MATLAB tidal analysis package)
- OTIS/OTPS (Oregon State tidal models)

---

## Citation Guidelines

### Citing GEM-LTE Software

If using this software in research, please cite:

```
Pukite, P. (2026). GEM-LTE: Geoenergy Math Laplace's Tidal Equations 
optimization software. GitHub. https://github.com/pukpr/GEM-LTE
```

### Citing the Methodology

For the underlying scientific approach:

```
Pukite, P., Coyne, D., & Challou, D. (2019). Mathematical Geoenergy: 
Discovery, Depletion, and Renewal. AGU/Wiley. Chapter 11: ENSO Dynamics.
```

### Citing Specific Results

For results from the Feb2026 experimental dataset:

```
Pukite, P. (2026). Tidal forcing analysis of climate indices and 
mean sea level variations [Dataset]. In GEM-LTE experiments/Feb2026/. 
https://github.com/pukpr/GEM-LTE
```

---

## Community and Contact

### Discussion Forums

- **Azimuth Forum**: Technical discussions welcome
- **GeoEnergyMath blog comments**: Specific questions on methodology
- **GitHub Issues**: Bug reports, feature requests, technical questions

### Contributing

The GEM-LTE project welcomes contributions:
- Code improvements (Ada optimization, new analysis features)
- Documentation enhancements
- Additional climate index / MSL site datasets
- Validation studies comparing with other models
- Theoretical insights into tidal forcing mechanisms

See `CONTRIBUTING.md` (if it exists) or open a GitHub issue to discuss.

### Staying Updated

- Watch the [GitHub repository](https://github.com/pukpr/GEM-LTE) for updates
- Subscribe to GeoEnergyMath.com blog RSS feed
- Follow related discussions on Azimuth Project forums

---

## Historical Context

### Origins of the Tidal Forcing Hypothesis

The idea that lunar tidal forces might influence climate indices dates back decades:

- **Keeling & Whorf (1997, 2000)**: Proposed lunar tidal influence on ENSO
- **Ray & Egbert (2003)**: Documented changes in ocean tides
- **Munk (1997)**: "Once again: once again—tidal friction" examining Earth rotation

The GEM-LTE work builds on these foundations, adding:
- Rigorous mathematical framework (Laplace's equations)
- Systematic parameter optimization
- Validation across multiple climate indices and MSL sites
- Open source implementation for reproducibility

### Skepticism and Controversy

Tidal forcing of climate indices remains controversial because:
- **Small forcing magnitude**: Lunar gravitational effects appear weak
- **Conventional explanations**: Ocean-atmosphere coupling may be sufficient
- **Correlation ≠ causation**: Statistical relationships need physical mechanisms
- **Community resistance**: Paradigm shifts face scrutiny (appropriately)

The GEM-LTE approach addresses skepticism through:
- **Reproducible code**: Anyone can verify the calculations
- **Multiple indices**: Consistent results across ENSO, NAO, IOD, etc.
- **Physical model**: Not just curve fitting—based on differential equations
- **Out-of-sample testing**: Predictions can be checked against future data

---

## Future Directions

### Planned Enhancements

- **Real-time forecasting**: Deploy GEM-LTE for operational ENSO predictions
- **Ensemble methods**: Multiple model configurations for uncertainty quantification
- **Machine learning integration**: Hybrid physics-ML approaches
- **Extended validation**: Apply to longer paleoclimate records
- **Mechanism studies**: Detailed investigation of tidal energy pathways

### Collaboration Opportunities

Seeking partnerships with:
- Oceanography labs (validate tidal forcing mechanisms)
- Climate modeling centers (compare with GCMs)
- Statistical climatologists (improve validation methods)
- Operational forecast centers (test real-time prediction skill)

---

Back to: [[README]] | [[Feb2026-Sites-Index]]
