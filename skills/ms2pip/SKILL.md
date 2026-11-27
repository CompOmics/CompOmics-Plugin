---
name: ms2pip
description: Predict peptide fragmentation (MS2) spectra and fragment ion intensities with MS²PIP. Use when the user wants to predict MS2 spectra or peak intensities for peptides, build a predicted spectral library from a peptide list or a protein FASTA file (MSP, MGF, Spectronaut, BiblioSpec, DLIB), compare predicted with observed spectra, or when user mentions MS2PIP.
---

# MS²PIP

MS²PIP (CompOmics) predicts the fragment ion intensities of peptide MS2 spectra, with models
for several fragmentation methods, instruments, and labels.

These notes are for MS²PIP 4 (checked with 4.2.0). The tool's own documentation is the
authority: see "References" at the end for anything not covered here.

## Install

- `pip install ms2pip` into a virtual environment on Python 3.11 or newer. An older Python
  gets an older release.
- The models download on first use from `genesis.ugent.be` (fallback `zenodo.org`) into
  `~/.ms2pip`; the default model is about 950 MB. Where both hosts are blocked, prediction
  fails with a `URLError`. Then ask the user to put the model files from
  https://genesis.ugent.be/uvpublicdata/ms2pip/ in a folder and pass it with `--model-dir`.

## API

MS²PIP can be run in three ways:

- **Command line:** `ms2pip <command>`, for files. The default choice.
- **Python:** `import ms2pip`, for peptides held in memory or as part of a script.
- **Web server:** https://iomics.ugent.be/ms2pip/, when nothing can be installed.

In every way of running it, match the model to the user's fragmentation method, instrument,
and labeling, and ask when it is not known. The default is `HCD` (the HCD2021 model);
`timsTOF` is the timsTOF2024 model. Others include `CID`, `TMT`, `CID-TMT`, `iTRAQ`,
`iTRAQphospho`, `TTOF5600`, and `Immuno-HCD`.

### Command line

```bash
ms2pip predict-single "PGAQANPYSR/3" --model TMT      # one peptide, printed as a table
ms2pip predict-batch peptides.tsv --model HCD -f msp  # a list of peptides
ms2pip predict-library proteins.fasta                 # a library from a protein FASTA file
ms2pip correlate psms.tsv spectra.mgf -x              # compare with observed spectra
```

- `-f` sets the output format and `-o` the output name, without extension.
- `predict-library` defaults to tryptic peptides of 8 to 30 residues with up to 2 missed
  cleavages, charges 2 and 3, fixed carbamidomethylation of C, and variable oxidation of M. A
  configuration file passed with `-c` changes them.
- `-r` and `-i` add DeepLC retention times and IM2Deep ion mobility, and need
  `pip install "ms2pip[rt,im]"`.
- `predict-single --plot` needs `pip install "ms2pip[plotting]"`.

### Python

```python
import ms2pip

results = ms2pip.predict_batch("peptides.tsv", model="HCD")   # model_dir= as on the CLI
```

`predict_single`, `predict_library`, and `correlate` are available in the same way.

### Web server

The web server is operated by the user, not by Claude. It also offers a REST API.

## Input

- Files that `psm_utils` reads (Sage, MaxQuant `msms.txt`, FragPipe, DIA-NN, mzIdentML, and
  others) can be passed directly; `--psm-filetype` sets the type. The simplest is a
  tab-separated `.tsv` with the columns `peptidoform` and `spectrum_id`.
- Peptidoforms are ProForma strings that include the precursor charge, for example
  `RNVIM[Oxidation]DKVAK/2`. Modifications can be Unimod or PSI-MOD names or accessions,
  `[Formula:...]`, or a mass shift such as `[+15.9949]`.
- For `correlate`, `spectrum_id` must match the `TITLE` (MGF) or `nativeID` (mzML) of the
  spectrum. `--spectrum-id-pattern` takes a regular expression with one group for the case
  where the identifier is only part of that field.

Two things to check:

1. Peptides are skipped when they have no charge, fewer than 4 or more than 100 residues, or
   contain `B`, `J`, `O`, `U`, `X`, or `Z`. The run continues and logs
   `Skipped n/N PSMs with invalid peptidoforms`. Look for that line and tell the user which
   peptides were skipped.
2. A modification name that cannot be resolved aborts the whole run with `KeyError`. Rename
   it first, for example with `PSMList.rename_modifications` from `psm_utils`.

## Output

- **Command line:** a file next to the input, named `<input>_predictions` plus the extension
  of the format: `tsv`, `msp`, `mgf`, `spectronaut`, `bibliospec`, or `dlib`. The `dlib`
  format requires `-r`. `predict-single` writes `ms2pip_prediction_<peptidoform>.tsv` in the
  current directory. `correlate -x` adds a file with one Pearson correlation per PSM.
- **TSV format:** one row per fragment ion. `psm_index` is the row position in the input,
  starting at 0, not the `spectrum_id`. `predicted` is log2-transformed:
  `intensity = 2 ** predicted - 0.001`.
- **Python:** a list with one result per predicted peptide. `result.psm.peptidoform` is the
  peptide, and `result.theoretical_mz` and `result.predicted_intensity` map each ion type to
  an array; the intensities are log2-transformed as in the TSV.
- **Values:** retention times added with `-r` are uncalibrated, so they are not on the user's
  gradient and can be negative. In MS²PIP 4.2.0 the ion mobility field added with `-i` holds
  the CCS in Å², not 1/K0. Tell the user both.

## Citation

Ask users to cite MS²PIP in publications and to mention the version used: Declercq et al.,
*Nucleic Acids Research* (2023), doi:10.1093/nar/gkad335.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when MS²PIP does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/compomics/ms2pip
- **Documentation:** https://ms2pip.readthedocs.io (its source is in the `docs` folder of the repository, for when
  the site cannot be reached)
- **Built-in help:** `ms2pip --help`, and `--help` on each subcommand, for the exact options
  of the installed version
- **Issues:** https://github.com/compomics/ms2pip/issues, for known problems and for reporting behaviour that differs from
  the documentation
