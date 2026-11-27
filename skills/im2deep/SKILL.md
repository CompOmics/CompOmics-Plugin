---
name: im2deep
description: Predict peptide collisional cross section (CCS) or ion mobility (1/K0) with IM2Deep, including peptides that carry modifications, for TIMS (timsTOF) data. Use when the user wants to predict CCS or ion mobility values for peptides, add predicted CCS to a peptide list, search result, or spectral library, compare observed with predicted CCS, or when user mentions IM2Deep.
---

# IM2Deep

IM2Deep (CompOmics) predicts the collisional cross section (CCS) of peptide ions from
sequence, modifications, and charge. Its model is trained on TIMS data.

These notes are for IM2Deep 2 (checked with 2.0.2). The tool's own documentation is the
authority: see "References" at the end for anything not covered here.

## Install

- IM2Deep 2 needs Python 3.11 or newer. On an older Python, `pip install im2deep` installs
  version 1 without any warning. Install into a virtual environment and confirm that
  `im2deep --version` prints 2 or higher.
- It depends on PyTorch. On Linux without a GPU, install CPU-only PyTorch first
  (`pip install torch --index-url https://download.pytorch.org/whl/cpu`), then
  `pip install im2deep`. Otherwise pip downloads about 3 GB of GPU libraries. If that index is
  not reachable, plain `pip install im2deep` still works.

## API

IM2Deep can be run in two ways:

- **Command line:** `im2deep`, for files. The default choice.
- **Python:** `import im2deep`, for peptides held in memory or as part of a script.

The authors highly recommend calibration in both. It uses peptides from the user's own data
with their observed CCS or ion mobility.

### Command line

```bash
im2deep peptides.tsv -c calibration.tsv   # calibrate on peptides with observed CCS
im2deep peptides.tsv                      # no calibration
```

`-i` adds ion mobility (1/K0) to the output. `--multi` predicts two conformers per peptide.
`-o` sets the output file.

### Python

```python
from psm_utils.io import read_file
from im2deep import predict, predict_and_calibrate

psm_list = read_file("peptides.tsv")
calibration = read_file("calibration.tsv")
predicted_ccs = predict_and_calibrate(psm_list, calibration)
uncalibrated_ccs = predict(psm_list)
```

`im2deep.ccs2im` and `im2deep.im2ccs` convert between CCS and ion mobility.

## Input

- Files that `psm_utils` reads can be passed directly. The simplest is a tab-separated
  `.tsv` with the columns `peptidoform` and `spectrum_id`. For the calibration file, add the
  observed value as an `ion_mobility` column (1/K0) or a `meta:CCS` column.
- The older CSV format with the columns `seq`, `modifications`, `charge`, and `CCS` for
  calibration is still accepted.
- Peptidoforms are ProForma strings with named modifications and the precursor charge, for
  example `AC[Carbamidomethyl]DEM[Oxidation]K/2`.

Three things to check:

1. Every peptidoform needs a charge from 1 to 6. A single row without a charge, or with a
   charge above 6, makes the whole run fail. Remove those rows and tell the user.
2. Modifications written as mass shifts (`M[+15.9949]`) or unknown names are skipped, and the
   peptide is predicted as unmodified. IM2Deep prints `Skipping modification` when this
   happens. Rename them first, for example with `PSMList.rename_modifications` from `psm_utils`.
3. A peptide containing a non-standard residue such as `X` aborts the whole run with
   `KeyError`. Remove those rows and tell the user.

## Output

- **Command line:** a CSV next to the input, named `<input>_IM2Deep-predictions.csv`, with
  the columns `index` (the input's `spectrum_id`), `peptidoform`, and `predicted_CCS`. `-i`
  adds `predicted_ion_mobility`. With `--multi` the columns are `predicted_ccs_low` and
  `predicted_ccs_high`.
- **Python:** a NumPy array with one prediction per input entry, in input order.
- **Values:** CCS is in Å² and ion mobility is 1/K0. The calibration shift is computed from
  the calibration peptides that also occur in IM2Deep's built-in reference set. If the log
  says `No overlapping peptides`, no shift was applied and the output is uncalibrated; tell
  the user.

## Citation

Ask users to cite IM2Deep in publications: Devreese et al., *Analytical Chemistry* (2025),
doi:10.1021/acs.analchem.5c01142.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when IM2Deep does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/compomics/IM2Deep
- **Documentation:** https://im2deep.readthedocs.io (its source is in the `docs` folder of the repository, for when
  the site cannot be reached)
- **Built-in help:** `im2deep --help`, and `--help` on each subcommand, for the exact options
  of the installed version
- **Issues:** https://github.com/compomics/IM2Deep/issues, for known problems and for reporting behaviour that differs from
  the documentation
