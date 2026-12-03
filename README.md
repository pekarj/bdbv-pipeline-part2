# BDBV Phylodynamics Pipeline (Part 2)

BEAST XML generation, execution, convergence monitoring, and postprocessing for Bundibugyo ebolavirus phylodynamics. Picks up where `bdbv-pipeline` (Part 1) leaves off — takes a final alignment as input, runs BEAST, and produces a HiPSTR summary tree and demographic reconstruction.

Designed for field epidemiologists in outbreak settings. The pipeline is pathogen-agnostic — swap the alignment and templates for any organism.

## Setup

### Dependencies

Create the conda environment:

```bash
mamba env create -f environment.yml
conda activate bdbv
```

This installs Python (>=3.10), NumPy, matplotlib, and PyYAML.

### BEAST

[BEAST X v10.7.0-dev2](https://github.com/beast-dev/beast-mcmc/releases) must be installed separately. The pipeline expects `beast` and `treeannotator` on `PATH`, or you can point to `beast.jar` in the config:

```yaml
beast:
  beast_jar: /path/to/beast.jar
```

For large datasets with MAT (mutation-annotated tree), BEAST's default Java heap (`-Xmx2048m`) may not be enough. If you see `OutOfMemoryError`, edit the BEAST wrapper script to increase `-Xmx` (e.g., `-Xmx8g`), or reduce `chain_threads` to run fewer chains concurrently.

## Quick start

1. Copy the example config and edit it:

```bash
cp run_config.example.yaml my_run.yaml
# Edit my_run.yaml — set your alignment path, prefix, and anchor date
```

2. Run the pipeline:

```bash
python bin/run.py --config my_run.yaml
```

The pipeline will:
- Generate BEAST XML from your alignment and template
- Validate the XML (pre-flight check)
- Run BEAST with multiple chains, checking convergence at checkpoints
- Combine logs and trees, check ESS, reconstruct Ne trajectory, generate HiPSTR summary tree

## Usage

### Config file (recommended)

See `run_config.example.yaml` for all options with inline explanations. The config captures everything needed to reproduce a run.

Key settings to change for each analysis:
- `alignment` — path to your FASTA alignment from pipeline part 1
- `prefix` — a name for your output files (e.g., `BDBV2026.drc`)
- `model` — population size model: `skygrid` (recommended), `exponential`, `logistic`, or `constant`
- `mat` — mutation-annotated tree (default: `true`; set `false` for GPU-only runs)
- `anchor_date` — start of the SkyGrid time window (should be ~12 weeks before the earliest sample)

### Command-line flags

CLI flags override config file values:

```bash
# Generate and validate XML only:
python bin/run.py \
    --config my_run.yaml \
    --stop-after validate_xml

# Override chain length for a quick test:
python bin/run.py \
    --config my_run.yaml \
    --chain-length 100000 \
    --force-low-ess

# Postprocess existing BEAST output:
python bin/run.py \
    --beast-dir /path/to/beast/output \
    --outdir output/ \
    --prefix BDBV2026.drc \
    --skip-to postprocess_logs
```

### Pipeline steps

| Step | Name | Description |
|------|------|-------------|
| 1 | `generate_xmls` | Generate BEAST XML from alignment + template |
| 2 | `validate_xml` | Pre-flight validation (taxa, dates, SkyGrid params, operator weights) |
| 3 | `run_beast` | Run BEAST chains with checkpoint-and-resume convergence loop |
| 4 | `postprocess_logs` | Combine chain logs via LogCombiner, remove burnin, check ESS |
| 5 | `reconstruct_ne` | Demographic (Ne) trajectory reconstruction and plotting |
| 6 | `postprocess_trees` | Combine trees, remove burnin, resample, generate HiPSTR summary tree |
| 7 | `generate_figures` | *(not yet implemented)* |
| 8 | `generate_report` | *(not yet implemented)* |

Use `--skip-to <step>` to start at a later step and `--stop-after <step>` to stop early.

### BEAST execution

The pipeline runs BEAST with a **checkpoint-and-resume** strategy:

1. Launches N independent chains (default: 1)
2. Each chain runs for a checkpoint interval (default: 50M states)
3. At each checkpoint, the pipeline checks convergence (ESS) across all chains
4. If converged (all key parameters ESS >= 200), it stops early
5. Otherwise, it resumes from the checkpoint and continues

Progress reports are in plain language:

```
Checkpoint 3 of ~10 | 2026-12-01 14:30
  8 of 12 key parameters converged (67%).
  4 parameter(s) still need more sampling.
  Not yet converged — continuing to next checkpoint.
```

### ESS gate

After combining logs (step 4), the pipeline checks ESS for key parameters (posterior, likelihood, root height, clock rate, population size parameters). If any key parameter has ESS below the threshold (default: 200), the pipeline stops and tells you what to do:

1. Run more BEAST chains and re-run postprocessing
2. Set `force_low_ess: true` in config (or `--force-low-ess`)
3. Re-enter at a later step: `--skip-to postprocess_trees --force-low-ess`

### Ne trajectory reconstruction

Step 5 produces both a TSV and a PNG plot of the effective population size over time:

- **SkyGrid** — one point per grid point (matching Tracer's rendering), no binning. X-axis shows calendar dates when tip dates are available.
- **Exponential / Logistic** — evaluated at evenly spaced time bins (default: 100). Pass `--ne-bins` to change resolution.
- **Constant** — skipped (Ne is a single parameter in the ESS report).

The plot shows the median Ne with a 95% HPD shaded band, plus median and HPD TMRCA as vertical lines.

## Key flags reference

| Flag | Description |
|------|-------------|
| `--config` | YAML config file (recommended) |
| `--alignment` | Final alignment from pipeline part 1 |
| `--beast-dir` | Directory with existing BEAST output |
| `--outdir` | Output directory |
| `--prefix` | Output file prefix |
| `--model` | Population size model |
| `--mat` / `--no-mat` | Enable/disable mutation-annotated tree |
| `--template` | Explicit BEAST XML template (overrides `--model`) |
| `--anchor-date` | SkyGrid anchor date (YYYY-MM-DD) |
| `--chain-length` | MCMC chain length (default: 100M) |
| `--num-chains` | Number of BEAST chains (default: 1) |
| `--checkpoint-every` | States between convergence checks (default: 50M) |
| `--min-ess` | Minimum ESS for key parameters (default: 200) |
| `--force-low-ess` | Continue past ESS check despite low values |
| `--skip-to` | Start at a specific step |
| `--stop-after` | Stop after a specific step |

## Individual scripts

Each script can be run standalone. Use `--help` for full options.

| Script | Purpose |
|--------|---------|
| `generate_beast_xml.py` | Generate BEAST XML from alignment + template |
| `validate_xml.py` | Pre-flight XML validation |
| `run_beast.py` | BEAST runner with checkpoint-and-resume |
| `beast_cmd.py` | Modular BEAST command builder |
| `convergence.py` | Convergence assessment from log files |
| `postprocess_logs.py` | LogCombiner wrapper + ESS checking |
| `postprocess_trees.py` | LogCombiner (trees) + TreeAnnotator |
| `tracer_cli.py` | Ne trajectory reconstruction and plotting |
| `config.py` | YAML config loader with defaults and validation |

## Output files

| File | Description |
|------|-------------|
| `{prefix}.manifest.json` | Run provenance (config snapshot, alignment checksum, timestamp) |
| `{prefix}.*.meta.json` | XML metadata (taxa count, tip dates — consumed by later steps) |
| `{prefix}.chains.json` | Chain state registry (convergence history per checkpoint) |
| `{prefix}.combined.log` | Combined chain logs (burnin removed) |
| `{prefix}.ess_report.txt` | ESS report for all parameters |
| `{prefix}.ne_trajectory.tsv` | Ne trajectory (time, median, mean, 95% HPD) |
| `{prefix}.ne_trajectory.png` | Ne trajectory plot |
| `{prefix}.burninRemoved.trees` | Combined trees (burnin removed) |
| `{prefix}.burninRemoved.resampled.trees` | Resampled trees |
| `{prefix}.hipstr.tree` | HiPSTR summary tree |

## Templates

| Template | Model | Description |
|----------|-------|-------------|
| `GTR_SG_MAT.template.xml` | SkyGrid + MAT | Recommended for most analyses |
| `GTR_SG.template.xml` | SkyGrid | Standard (no MAT) |
| `GTR_EGC.template.xml` | Exponential growth | Parametric |
| `GTR_LGC.template.xml` | Logistic growth | Parametric |
| `GTR_CS.template.xml` | Constant size | Simplest model |

The `--model` and `--mat` flags select the right template automatically. Use `--template` only for custom templates.

## Data files

- **`data/aliases.csv`** — Place-name canonicalization (maps spelling variants in FASTA headers to canonical health zone names)
- **`data/health_area_zone_province_slim.csv`** — Health zone to province lookup table

Sequence alignments (`data/example/`) are excluded from the repository — they contain real outbreak data and must be kept local.

## Relationship to other repos

| Repo | Role |
|------|------|
| `bdbv-pipeline` (Part 1) | Download, clean, align, build ML tree |
| **This repo** (Part 2) | BEAST XML → run → HiPSTR tree + Ne reconstruction |
| `2026_BDBV_phylogeography` | Phylogeographic analysis (DTA/BSSVS on empirical trees) |

## Notes for Nextflow conversion

This pipeline is designed so each step maps to a Nextflow process. Key things to handle:

1. **Python cross-imports**: Scripts import sibling modules (`beast_cmd`, `config`) via `sys.path.insert`. Set `PYTHONPATH` to include `bin/` in the container, or package them as a Python module.
2. **Exit code 2**: `postprocess_logs.py` and `run_beast.py` exit with code 2 for "completed with warnings" (low ESS / not converged). Add `validExitStatus [0, 2]` to those process definitions and branch on the exit code.
3. **Template staging**: Template paths (`templates/*.xml`) are relative to the repo root. Stage the `templates/` directory as an input to the `generate_xml` process.
4. **Container**: Build from `environment.yml` (Python, NumPy, matplotlib, PyYAML) plus BEAST X v10.7.0-dev2. BEAST is auto-discovered from `PATH`, so just ensure it's installed in the container.
5. **Config → params**: The YAML config maps nearly 1:1 to Nextflow `params`. Flatten nested keys (e.g., `params.beast_chain_length`) or use Nextflow's native YAML params support.
6. **Explicit channels**: Steps pass files by deterministic paths (`{prefix}.n{n}.GTR_SG.mat.xml`, `{prefix}.combined.log`, etc.). Wire these as explicit Nextflow channels rather than relying on `publishDir` co-location. The `.meta.json` sidecar from step 1 is consumed by step 5 — surface it as a channel output, or pass `--age-of-youngest` directly.
7. **BEAST checkpoint-resume**: BEAST manages its own checkpoint loop internally (`--convergence`, `--save_every`). The entire BEAST execution is a single long-running process — just set adequate `time` and `memory` directives.

## To do

- [ ] Resume from checkpoint — re-running `run.py` should detect existing BEAST checkpoint files and resume rather than starting over
- [ ] Auto-configure Java heap size (`-Xmx`) based on dataset size and MAT usage
- [ ] Install BEAGLE and verify pipeline commands correctly pass BEAGLE flags
- [ ] Step 7: summary figures
- [ ] Step 8: run report
