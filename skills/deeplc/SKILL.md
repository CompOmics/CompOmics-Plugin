---
name: deeplc
description: Predict peptide retention times in liquid chromatography (LC-MS) with DeepLC, including peptides that carry modifications. Use when the user wants to predict or check peptide retention times, add predicted retention times to a peptide list, search result, or spectral library, compare observed with predicted retention times, or when user mentions DeepLC.
---

# DeepLC

DeepLC (CompOmics) predicts peptide retention times from sequence and modifications.

These notes are for DeepLC 4 (checked with 4.5.0). Version 3 had a different command line,
input format, and Python API, so do not rely on remembered 3.x usage. The tool's own
documentation is the authority: see "References" at the end for anything not covered here.

## Install

- DeepLC 4 needs Python 3.11 or newer. On an older Python, `pip install deeplc` installs
  version 3 without any warning. Install into a virtual environment and confirm that
  `deeplc --version` prints 4 or higher.
- On Linux without a GPU, install CPU-only PyTorch first
  (`pip install torch --index-url https://download.pytorch.org/whl/cpu`), then
  `pip install deeplc`. Otherwise pip downloads about 3 GB of GPU libraries. If that index is
  not reachable, plain `pip install deeplc` still works.

## API

DeepLC can be run in four ways:

- **Command line:** `deeplc predict`, for files. The default choice.
- **Python:** `import deeplc`, for peptides held in memory or as part of a script.
- **Graphical interface:** `deeplc gui`, for users who want to run it themselves.
- **Web application:** https://iomics.ugent.be/deeplc/, when nothing can be installed.

Retention time depends on the LC setup, so in every way of running it, calibrate whenever the
user has peptides with observed retention times from the same setup.

### Command line

```bash
deeplc predict input.tsv --reference reference.tsv   # calibrate on observed retention times
deeplc predict results.tsv --auto-calibrate          # reference taken from the file's best PSMs
deeplc predict input.tsv                             # no calibration
```

`--auto-calibrate` needs scores or q-values in the file. `--finetune` can be added to either
calibrated command. `-o` sets the output file.

### Python

```python
from psm_utils.io import read_file
from deeplc import predict, predict_and_calibrate

psm_list = read_file("input.tsv")              # a list of ProForma strings also works
reference = read_file("reference.tsv")
predicted = predict_and_calibrate(psm_list, psm_list_reference=reference)
uncalibrated = predict(psm_list)
```

### Graphical interface and web application

The graphical interface needs `pip install "deeplc[gui]"`; on Windows there is an installer
on the GitHub releases page. Both are operated by the user, not by Claude.

## Input

- Search engine results that `psm_utils` reads (Sage, MaxQuant `msms.txt`, FragPipe, DIA-NN,
  mzIdentML, and others) can be passed directly; `--psm-filetype` sets the type.
- Otherwise use a tab-separated `.tsv` with the columns `spectrum_id` and `peptidoform`, plus
  `retention_time` on reference rows.
- Peptidoforms are ProForma strings with named modifications, for example
  `AC[Carbamidomethyl]DEM[Oxidation]K` or `[Acetyl]-PEPTIDEK`. Unimod and PSI-MOD names or
  accessions and `[Formula:...]` are understood.

Three things to check, because they do not always stop the run:

1. Modifications written as mass shifts (`M[+15.9949]`) or unknown names are skipped, and the
   peptide is predicted as unmodified. DeepLC prints `Skipping modification` when this
   happens. Rename them first, for example with `PSMList.rename_modifications` from `psm_utils`.
2. Fixed modifications must be written in every peptidoform; there is no separate setting.
3. A peptide containing `X`, `B`, `Z`, or `J` aborts the whole run with `KeyError`. Remove
   those rows and tell the user.

## Output

- **Command line:** a CSV next to the input, named `<input>_deeplc_predictions.csv`, with the
  columns `peptidoform`, `observed_rt`, and `predicted_rt`. It has one row per input row in
  the same order and no identifier column, so join it to the input by row position.
- **Python:** a NumPy array with one prediction per input entry, in input order.
- **Values:** calibrated predictions are in the unit of the reference (minutes or seconds).
  Without calibration the values are not on the user's gradient and can be negative; say so
  when reporting them.

## Citation

Ask users to cite DeepLC in publications: Bouwmeester et al., *Nature Methods* 18, 1363–1369
(2021), doi:10.1038/s41592-021-01301-5.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when DeepLC does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/compomics/DeepLC
- **Documentation:** https://deeplc.readthedocs.io (its source is in the `docs` folder of the repository, for when
  the site cannot be reached)
- **Built-in help:** `deeplc --help`, and `--help` on each subcommand, for the exact options
  of the installed version
- **Issues:** https://github.com/compomics/DeepLC/issues, for known problems and for reporting behaviour that differs from
  the documentation
