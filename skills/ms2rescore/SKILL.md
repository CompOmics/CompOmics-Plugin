---
name: ms2rescore
description: Rescore peptide-spectrum matches (PSMs) from a DDA proteomics search engine with MS²Rescore, to get more peptide identifications at the same false discovery rate. Use when the user wants to rescore search results, improve identification rates, post-process PSMs from Sage, MaxQuant, MSGF+, X!Tandem, Mascot, PEAKS, or similar search engines, handle immunopeptidomics, metaproteomics, or timsTOF DDA-PASEF identifications (TIMS²Rescore), or when user mentions MS2Rescore.
---

# MS²Rescore

MS²Rescore (CompOmics) rescores the peptide-spectrum matches of a search engine with features
from MS²PIP, DeepLC, and IM2Deep, which gives more identifications at the same false
discovery rate (FDR).

These notes are for MS²Rescore 4 (checked with 4.0.2). Version 4 replaced the mokapot and
Percolator engines with a built-in one and renamed the output files, so do not rely on
remembered 3.x usage or configuration options. The tool's own documentation is the authority:
see "References" at the end for anything not covered here.

## Install

- MS²Rescore 4 needs Python 3.11 or newer. On an older Python, `pip install ms2rescore`
  installs version 3 without any warning. Install into a virtual environment and confirm that
  `ms2rescore --version` prints 4 or higher.
- DeepLC, IM2Deep, and MS²PIP are installed with it, so their install notes apply: the PyTorch
  download (`deeplc` skill) and the MS²PIP model files that download on first use (`ms2pip`
  skill).

## API

MS²Rescore can be run in three ways:

- **Command line:** `ms2rescore`, and `tims2rescore` with defaults for timsTOF DDA-PASEF
  data. The default choice.
- **Python:** `import ms2rescore`, as part of a script.
- **Graphical interface:** `ms2rescore-gui`, for users who want to run it themselves.

In every way of running it, options that are not on the command line go into a JSON or TOML
configuration file; command line options override the file.

### Command line

```bash
ms2rescore -p results.sage.tsv -s spectra.mgf               # defaults: HCD, 0.02 Da
ms2rescore -p results.sage.tsv -s spectra/ -c config.json   # with a configuration file
tims2rescore -p results.sage.tsv -s run.d                   # timsTOF models, adds IM2Deep
ms2rescore-report results.ms2rescore.tsv --fdr 0.05         # rebuild the HTML report
```

`-t` sets the PSM file type, `-o` the output location, and `-n` the number of processes. A
configuration file with the options that are needed most often:

```json
{
  "ms2rescore": {
    "modification_mapping": {"ox": "U:Oxidation"},
    "fixed_modifications": {"U:Carbamidomethyl": ["C"]},
    "id_decoy_pattern": "^DECOY_",
    "feature_generators": {
      "basic": {},
      "ms2pip": {"model": "HCD"},
      "deeplc": {},
      "ms2": {}
    }
  }
}
```

Match the MS²PIP model, and the fragment tolerance (`tolerance_value`, `tolerance_mode`), to
the user's instrument, and ask when they are not known.

### Python

```python
from ms2rescore import parse_configurations, rescore

config = parse_configurations([{"ms2rescore": {
    "psm_file": "results.sage.tsv",
    "spectrum_path": "spectra.mgf",
}}])
rescore(config)
```

The dictionary takes the same options as the configuration file.

### Graphical interface

On Windows there is an installer on the GitHub releases page. The interface is operated by
the user, not by Claude.

## Input

- **PSM file:** the output of a search engine, in any format `psm_utils` reads (Sage,
  MaxQuant `msms.txt`, mzIdentML, X!Tandem XML, Percolator, and others). It must come from a
  target-decoy search and hold **all** target and decoy PSMs, without FDR filtering. Several
  files can be given after `-p`; combine only fractions of the same sample.
- **Spectrum file:** mzML or MGF, or Bruker `.d` and miniTDF for timsTOF data. A folder also
  works; files are then found through the run names in the PSM file.
- **Retention times:** they must be present in the PSM file or the spectrum file.

Three things to check, in the log:

1. `No decoy PSMs found`: set `id_decoy_pattern` to a regular expression that matches the
   decoy protein names, or ask the user to rerun the search with decoys and without FDR filter.
2. `Non-mapped modifications found: {...}`: labels in that list that are Unimod or PSI-MOD
   names are fine. Any other label, such as a search engine's own `ox`, must be mapped in
   `modification_mapping`; in testing an unmapped label made the run end without a clear error.
   Fixed modifications that the search engine does not write into the sequences (MaxQuant) go
   into `fixed_modifications`; do not add them when they are already written.
3. `'spectrum_id_pattern' did not match any spectrum-file IDs`: the spectrum identifiers in
   the two files differ. Set `spectrum_id_pattern` and `psm_id_pattern` to regular expressions
   that extract the same identifier from both.

## Output

- **Location:** next to the PSM file, with the prefix `<PSM file name>.ms2rescore`. With `-o`,
  an existing folder receives the files; any other path is used as the prefix.
- **`<prefix>.tsv`:** the main result. Every PSM with its new `score`, `qvalue`, and `pep`,
  the values before rescoring in the `provenance:before_rescoring_*` columns, and the features
  in the `rescoring:*` columns.
- **Other files:** `<prefix>.psms.tsv`, `.peptidoforms.tsv`, `.peptides.tsv`, and
  `.proteins.tsv` are short tables with score, q-value, and PEP at each level;
  `<prefix>.report.html` is an interactive report for the user; `<prefix>.log.txt` and
  `<prefix>.full-config.json` record the run.
- **Python:** `rescore` writes the same files and returns nothing.
- **Values:** nothing is filtered, and decoys are included. For the list of identifications,
  keep rows with `is_decoy` false and `qvalue` at or below the FDR the user wants. The log
  line `Identified +N (x%) PSMs at 1.00% FDR after rescoring` gives the gain; report it.

## Citation

Ask users to cite MS²Rescore in publications: Buur, Declercq et al., *Journal of Proteome
Research* (2024), doi:10.1021/acs.jproteome.3c00785. For timsTOF data also: Declercq,
Devreese et al., *Journal of Proteome Research* (2025), doi:10.1021/acs.jproteome.4c00609.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when MS²Rescore does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/compomics/ms2rescore
- **Documentation:** https://ms2rescore.readthedocs.io (its source is in the `docs` folder of
  the repository, for when the site cannot be reached)
- **Built-in help:** `ms2rescore --help`, `tims2rescore --help`, and `ms2rescore-report --help`,
  for the exact options of the installed version
- **Issues and discussions:** https://github.com/compomics/ms2rescore/issues for known
  problems and for reporting behaviour that differs from the documentation, and
  https://github.com/compomics/ms2rescore/discussions for questions
