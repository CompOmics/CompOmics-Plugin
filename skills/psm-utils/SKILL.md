---
name: psm-utils
description: Read, convert, and handle peptide-spectrum match (PSM) files and proteomics search engine results with psm_utils. Use when the user wants to convert identification results between file formats (for example Sage, MaxQuant msms.txt, FragPipe, MuMDIA, DIA-NN, mzIdentML, pepXML, X!Tandem, Percolator, Parquet, or TSV), load search results into Python or a table, rename or add peptide modifications, compute peptide masses or q-values, or when user mentions psm_utils.
---

# psm_utils

psm_utils (CompOmics) is a Python package that reads the output of many proteomics search
engines into one data structure, with peptides in ProForma notation, and writes it to several
formats. DeepLC, IM2Deep, MS²PIP, and MS²Rescore read their input through it, so this skill
also covers preparing input for those tools.

These notes are for psm_utils 1.5.5. The tool's own documentation is the authority: see
"References" at the end for anything not covered here.

## Install

- `pip install psm-utils` on Python 3.10 or newer. It is already present wherever DeepLC,
  IM2Deep, MS²PIP, or MS²Rescore is installed.
- OpenMS idXML files need `pip install "psm-utils[idxml]"`, and CBOR files `"psm-utils[cbor]"`.
- The supported formats differ between versions. List those of the installed one with
  `python -c "from psm_utils.io import READERS, WRITERS; print(sorted(READERS), sorted(WRITERS))"`.

## API

psm_utils can be used in three ways:

- **Python:** `import psm_utils`. The default choice for anything beyond a plain conversion.
- **Command line:** `psm_utils convert`, to convert one file into another format.
- **Web application:** https://psm-utils.streamlitapp.com/, for conversion and PSM statistics
  without installation.

### Python

```python
from psm_utils import Peptidoform
from psm_utils.io import read_file, write_file

psm_list = read_file("psm.tsv", filetype="fragpipe")      # filetype is optional
psm_list.rename_modifications({"+57.0214": "Carbamidomethyl", "+15.9949": "Oxidation"})
psm_list.calculate_qvalues()
table = psm_list.to_dataframe()                           # a pandas DataFrame
write_file(psm_list, "results.parquet")

Peptidoform("AC[Carbamidomethyl]DEM[Oxidation]K/2").theoretical_mz
```

| On a `PSMList` | Does |
|---|---|
| `psm_list["score"]`, `psm_list[mask]` | a NumPy array of one field; a subset by index, slice, or boolean mask |
| `rename_modifications(mapping)` | renames modification labels, for example mass shifts to Unimod names |
| `add_fixed_modifications(rules)`, then `apply_fixed_modifications()` | writes fixed modifications into every peptidoform |
| `find_decoys(pattern)` | marks decoys by a regular expression on the protein names |
| `calculate_qvalues()` | target-decoy q-values from the scores |
| `set_ranks()`, then `get_rank1_psms()` | ranks the PSMs of each spectrum and keeps the best |
| `to_dataframe()` | a pandas DataFrame with one row per PSM |

A `Peptidoform` gives `sequence`, `proforma`, `precursor_charge`, `theoretical_mass`,
`theoretical_mz`, and `composition`.

### Command line

```bash
psm_utils convert results.pout results.tsv --input-filetype percolator --output-filetype tsv
```

Both file type options can be left out when the file names make the types clear.

## Input

- **File types:** each format has a tag, such as `sage_tsv`, `msms`, `fragpipe`, `diann`,
  `mzid`, `pepxml`, `xtandem`, `percolator`, `peprec`, `parquet`, and `tsv`. Most formats can
  only be read; the writable ones are in `WRITERS`.
- **Type from the file name:** without a tag, the type is guessed from the name: `*.sage.tsv`,
  `*psm.tsv` for FragPipe, `*diann.tsv`, `*msms.txt`, `*.pin` and `*.pout`, `*.mzid`,
  `*.t.xml`, `*.pep.xml`. Any other `.tsv` is read as psm_utils' own TSV format. Pass the tag
  whenever a file was renamed.
- **psm_utils TSV:** tab-separated with the columns `peptidoform` and `spectrum_id`, and
  optionally `run`, `collection`, `is_decoy`, `score`, `qvalue`, `pep`, `precursor_mz`,
  `retention_time`, `ion_mobility`, `protein_list`, and `rank`. Extra columns are prefixed
  with `provenance:`, `meta:`, or `rescoring:`.

Four things to check:

1. `psm_utils convert` exits with code 0 even when the conversion fails. Read its output for
   a traceback, and check that the output file exists and has the expected number of rows.
2. Compressed files are not read. Decompress a `.gz` file first.
3. Apply fixed modifications only when they are missing from the sequences; applied to
   peptidoforms that already carry them, they are written twice.
4. `get_rank1_psms()` returns nothing for a file without ranks. Call `set_ranks()` first.

## Output

- **Files:** `write_file` and `convert` write the format given by the tag or the file name.
  The psm_utils TSV format keeps every field of a PSM; most other formats lose some
  information, so use TSV or Parquet for intermediate files.
- **mzIdentML:** writing this format failed in testing with version 1.5.5, with
  `AttributeError: 'PSM' object has no attribute 'get'`. Check the result if the user needs it.
- **In Python:** `read_file` returns a `PSMList`; fields come out as NumPy arrays or as a
  DataFrame.
- **Values:** `calculate_qvalues()` treats a higher score as better unless `reverse=False`
  is passed, and it needs decoys in the list: without them it still returns numbers, which
  mean nothing. Report which score the q-values were computed from.

## Citation

Ask users to cite psm_utils in publications: Gabriels et al., *Journal of Proteome Research*
(2022), doi:10.1021/acs.jproteome.2c00609.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when psm_utils does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/CompOmics/psm_utils, with the table of supported file formats
- **Documentation:** https://psm-utils.readthedocs.io (its source is in the `docs` folder of
  the repository, for when the site cannot be reached)
- **Built-in help:** `psm_utils convert --help`, and the docstrings of the functions above
- **Issues:** https://github.com/CompOmics/psm_utils/issues, for known problems and for
  reporting behaviour that differs from the documentation
