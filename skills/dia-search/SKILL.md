---
name: dia-search
description: Search data-independent acquisition (DIA) proteomics data with MuMDIA, a DIA search engine, to identify and quantify peptides and proteins. Use when the user wants to search or analyse DIA runs (Orbitrap or Astral mzML, Thermo raw, Bruker diaPASEF) against a protein FASTA file or a spectral library, get peptide and protein identifications with label-free quantities from DIA data, view or visualize the results of such a search with visDIA, or when user mentions MuMDIA or visDIA.
---

# DIA search with MuMDIA

MuMDIA (CompOmics) is a search engine for data-independent acquisition (DIA) proteomics. It
searches DIA runs against a FASTA digest or an imported spectral library, and reports
peptides and protein groups under target-decoy FDR control, with label-free quantities.

These notes are for MuMDIA 0.15.1. Its command line, configuration, and file formats can
still change between minor versions, and an earlier Python program of the same name is
archived, so do not rely on remembered usage. The tool's own documentation is the authority:
see "References" at the end for anything not covered here.

## Install

- MuMDIA is not on PyPI. Download the release archive for the platform from
  https://github.com/CompOmics/MuMDIA/releases, check it against its `.sha256` file, and
  unpack it outside the user's data folders. The archive holds the `mumdia` binary with its
  `scripts`, `configs`, `docs`, and `env` folders; keep them together.
- Prove the installation without any data: `mumdia --version`, then `bash ci/smoke.sh` from
  the unpacked folder, which needs a Python with `pyarrow` and takes under a minute.
- Real searches need Python "sidecars" for the predictions: an environment with DeepLC 4.5.0
  or newer, MS²PIP, and PyTorch, plus IM2Deep and AlphaPeptDeep for diaPASEF. The `env`
  folder has conda specifications; a virtual environment with the same packages also works.
  Activate it, or set `MUMDIA_PYTHON` to its Python. The `deeplc` and `ms2pip` skills cover
  those installs.
- Before every search, run `mumdia doctor --config <config>`. It must end with
  `configuration is runnable`; otherwise its `[FAIL]` lines name what is missing.

## API

MuMDIA can be run in three ways:

- **Command line:** `mumdia`, one binary with a subcommand per stage. The default choice.
- **Desktop application:** a Windows installer and a Linux AppImage on the releases page,
  which set up the Python environments and run searches.
- **Docker:** the image `ghcr.io/compomics/mumdia`, with the sidecars installed.

There is no Python API.

### Command line

```bash
# check the setup
mumdia doctor --config configs/examples/fasta-sidecars.json

# search one run against a FASTA file
mumdia run --fasta proteome.fasta --mzml sample.mzML --out-dir results \
    --config configs/examples/fasta-sidecars.json

# search against an imported spectral library
mumdia run --lib-precursors lib_precursors.parquet --lib-fragments lib_fragments.parquet \
    --mzml sample.mzML --out-dir results --config configs/examples/diann-library.json

# several runs as one experiment: repeat --mzml
mumdia run --fasta proteome.fasta --mzml a.mzML --mzml b.mzML --out-dir experiment \
    --config configs/examples/fasta-sidecars.json

# Bruker diaPASEF
mumdia run --fasta proteome.fasta --mzml sample.d --out-dir results \
    --config configs/examples/diapasef.json
```

- **Configuration:** start from the example in `configs/examples` that matches the workflow
  and instrument; `configs/README.md` explains each. A FASTA search without `--config` is
  refused. `native.json` needs no Python but only proves an installation; do not use it for
  real searches.
- **Settings:** enzyme, modifications, tolerances, and the MS²PIP model are fields of the
  configuration file, listed in `docs/24_config_reference.md`. Unknown keys are rejected.
- **Output folder:** use a fresh `--out-dir` for every run; `run` always recomputes.
- **Threads:** `--threads N` limits the cores used, including those of the sidecars.

### Desktop application and Docker

Both are operated by the user. The README gives the Docker command and its two built-in
configurations.

## Input

- **Spectra:** centroided mzML from Orbitrap or Astral instruments, or a Bruker diaPASEF `.d`
  folder, which is read directly with ion mobility. A Thermo `.raw` file is converted
  automatically when ThermoRawFileParser is installed (see the `thermorawfileparser` skill);
  `doctor` reports whether it is. Convert
  other vendor formats to mzML with ProteoWizard `msconvert` first.
- **Search space:** a protein FASTA file, or an imported predicted spectral library as two
  Parquet tables. `docs/13_sidecars.md` describes how to build and import a library.
- **DIA only:** for data-dependent acquisition results, use a DDA search engine and the
  `ms2rescore` skill.

Three things to check:

1. Match the configuration to the data: `diapasef.json` for timsTOF, `diann-library.json` for
   an imported library, and the right MS²PIP model for the instrument in a FASTA search.
2. A run that stops with `rescore requires both target and decoy PSMs` or that reports no
   confident seed targets found too little evidence: the input is very small, or the
   settings do not fit the data. `docs/17_troubleshooting.md` covers both.
3. The README lists what is not supported, such as C-terminal modifications. Check its
   "Limits" section before promising a search with unusual modifications or vendor formats.

## Output

- **For reading:** `peptides.tsv`, `precursors.tsv`, and `proteins.tsv` in the output folder,
  with identifications, q-values, and quantities. Their values are rounded.
- **For analysis:** `psms_scored.parquet` holds every scored PSM with all q-value columns;
  `peptide_quant.parquet` and `protein_group_quant.parquet` hold the quantities; for several
  runs `lfq_maxlfq.parquet` is the protein-by-run matrix.
- **Provenance:** `manifest.json` and a `report.json` beside every table record the version,
  the resolved parameters, and the models used.
- **Values:** each q-value column controls its own unit: `run_psm_q` per run, `precursor_q`
  per precursor, `peptide_q_value` per peptide, and `pg_q_value` per protein group. Name the
  column with every count that is reported. `peptides.tsv` lists precursors filtered on the
  peptide-level q-value, so it holds about one precursor per peptide.
- **Size:** the output folder also keeps intermediate tables. `--retain viewer` keeps the
  results and what the viewer below needs; `--retain results` keeps only the results, and the
  viewer then cannot show the evidence.

### Visualization

Use visDIA to visualize a finished search. Its command, `mumdia-viewer`, opens an interactive,
read-only viewer on a run or experiment folder. It shows the identifications, the evidence
behind each one (chromatograms, spectra, decoy competition), the calibrations, the
quantification, and the differences between two result sets.

```bash
mumdia-viewer results --fasta proteome.fasta        # opens a browser on the local address
mumdia-viewer results --compare other_results       # compare two result sets
mumdia-viewer results --no-browser --port 8050      # only print the address
```

- **Install:** visDIA is not on PyPI. Clone https://github.com/CompOmics/visDIA and run
  `pip install .` in it, on Python 3.11 or newer.
- **Who looks at it:** the viewer is a local web server for the user. Start it, give the user
  the address it prints, which contains a random token, and leave it running while they
  look. On a remote machine use `--no-browser`; the viewer prints the `ssh -L` command that
  forwards the port.
- **What it needs:** an output folder that still has its evidence tables, so do not search
  with `--retain results` when the user wants to look at the results. The viewer never
  writes into the folder.
- **In a script:** `mumdia_viewer.data` gives the same tables and counts as pandas
  DataFrames; the visDIA README has an example.

## Citation

There is no publication or DOI yet. Ask users to cite the repository URL with the release
tag they used.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when MuMDIA does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/CompOmics/MuMDIA
- **Documentation:** the `docs` folder of the repository and of the release archive:
  `19_getting_started.md` for worked runs, `17_troubleshooting.md` for failures,
  `23_cli_reference.md` and `24_config_reference.md` for every subcommand and field, and
  `configs/README.md` for the example configurations
- **Built-in help:** `mumdia --help`, and `--help` on each subcommand, for the exact options
  of the installed version
- **visDIA:** https://github.com/CompOmics/visDIA, with `docs/user-guide.md` for every page
  and option of the viewer, and `mumdia-viewer --help`
- **Issues:** https://github.com/CompOmics/MuMDIA/issues, for known problems and for
  reporting behaviour that differs from the documentation
