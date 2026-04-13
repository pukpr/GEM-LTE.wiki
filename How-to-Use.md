# How to Use GEM-LTE

This page provides a high-level guide to getting started and running your first experiment.

## 1. Installation

```bash
git clone https://github.com/pukpr/GEM-LTE.git
cd GEM-LTE
pip install -r requirements.txt
```

## 2. Running Your First Example

See [[Examples-Feb2026]] for detailed, annotated walkthroughs.

## 3. Key Commands

- List available scripts: `ls scripts/`
- Run an example:  
  ```bash
  python examples/Feb2026/run_example.py
  ```

## 4. Aggregating PSMSL sites with `scripts/aggregate_sites.py`

Use `scripts/aggregate_sites.py` to inspect groups of PSMSL tide-gauge stations,
plot their anomaly series, and write a regional aggregate such as
`southeast-asia.dat`.

### Prepare the input table

The script expects a local cache file named `filtered_psmsl_1880_2026.txt` in
the working directory. The helper wrapper `scripts/aggregate_sites.sh` builds it
by downloading PSMSL monthly files and extracting the `(station, date, value)`
triples used by the Python script.

```bash
bash scripts/aggregate_sites.sh
```

### Typical regional-average run

The sample command in `scripts/aggregate_sites.txt` captures the intended flag
combination, but it still uses the older `spike.py` name. Run the same pattern
with the current script `scripts/aggregate_sites.py`:

```bash
python3 scripts/aggregate_sites.py \
  --region southeast-asia \
  --average-output \
  --start-date 1880 \
  --detrend \
  --save-map
```

This does three things:

- plots the selected stations after demeaning and annual-cycle removal
- writes a regional average file such as `southeast-asia.dat`
- saves a coverage map such as `southeast-asia_map.png`

### Useful flags

- `--region <name>` limits the run to a named PSMSL region such as
  `baltic-north-sea`, `north-atlantic`, `southeast-asia`, `japan`,
  `east-coast-usa`, or `alaska-se`
- `--average-output` builds the regional mean in stitched 25-year windows
  across the full 1880-2026 cache
- `--average-all` averages over the full record in one pass instead of using
  25-year windows
- `--detrend` removes a linear trend from the averaged output
- `--save-map` writes a PNG showing all stations in the region and which ones
  are active in the selected date window
- `--align-signs` flips station polarity to maximize correlation with the
  ensemble mean before plotting

### Notes

- The plotting window uses `--start-date` / `--end-date` and defaults to
  `2020.0` through `2030.0`.
- The `.dat` output created by `--average-output` and `--average-all` is built
  from the full cached file, not just the visible plotting window.
- `--save-map` requires `cartopy`; the rest of the script relies on the usual
  scientific Python stack (`numpy`, `pandas`, `matplotlib`, `scipy`).

## 5. Links

- [[Examples-Feb2026]]
- [[FAQ]]
- [[Architecture]]
- [Operation](Operation.md)

---
