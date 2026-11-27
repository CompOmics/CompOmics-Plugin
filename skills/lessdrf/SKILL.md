---
name: lessdrf
description: Create and validate SDRF metadata files for proteomics data. Use when the user wants to annotate a proteomics dataset with sample and experiment metadata, make an SDRF file for a ProteomeXchange or PRIDE submission, turn a sample sheet or a methods section into SDRF, check or fix an existing SDRF file, or when user mentions lesSDRF or SDRF.
---

# lesSDRF

lesSDRF is a web application that builds an SDRF file (Sample and Data Relationship Format, the
HUPO-PSI metadata format for proteomics) step by step. It offers the columns of the official
templates, restricts values to ontology terms, and validates the result.

These notes are for lesSDRF 0.2.0, which follows the SDRF-Proteomics specification v1.1.0. The
tool's own documentation is the authority: see "References" at the end for anything not
covered here.

## Install

- The hosted application at https://lessdrf.streamlit.app/ needs no installation.
- To run it locally: `git clone https://github.com/CompOmics/lesSDRF`, then
  `pip install -r requirements.txt` in a virtual environment on Python 3.10 or newer (it is
  tested with 3.11). It is not on PyPI.
- The requirements include `sdrf-pipelines`, the official validator, with its `parse_sdrf`
  command. `pip install "sdrf-pipelines[ontology]"` adds the online check of ontology terms.

## API

lesSDRF can be used in four ways:

- **Web application:** the hosted site, for a user who wants to fill in the file personally.
- **Local application:** `streamlit run Home.py` in the cloned folder, then
  http://localhost:8501. A `Dockerfile` is included.
- **Python:** the modules behind the application, to build the file for the user.
- **Command line:** `parse_sdrf validate-sdrf`, to check a finished file.

### Web and local application

The home page asks for the templates (technology, organism, experiment types) and the raw file
names. Five steps follow in the sidebar: (1) map a metadata sheet or a pasted methods section,
(2) labels, (3) required columns, (4) additional columns and factor values, (5) experiment
types. The sidebar downloads and validates the file at any point, and a downloaded file can
be uploaded again to continue.

### Python

The modules are internal to the application, not a documented interface, so check them
against the source after an update.

```python
import sys; sys.path.insert(0, "lesSDRF")
import pandas as pd, spec, app_utils as au, textmining

templates = ["ms-proteomics", "human"]
df = pd.DataFrame({c: [None] * len(files) for c in spec.template_columns(templates)})
df["comment[data file]"] = files
df["characteristics[organism]"] = au.find_organism("human")
df["characteristics[disease]"] = au.canonical_term("all_disease_elements", "hepatocellular carcinoma")
df["comment[instrument]"] = au.with_accession("comment[instrument]", "Q Exactive HF")
df["comment[modification parameters]"] = spec.modification_string(
    "Oxidation", "UNIMOD:35", "Variable", targets="M")

hits = textmining.extract(methods_text)["hits"]            # column, value, confidence
tsv = spec.to_tsv(df, templates)
problems = spec.validate_tsv(tsv, tuple(templates))        # empty when the file is valid
```

- **Templates:** the names are in `spec.TECHNOLOGY_TEMPLATES`, `spec.SAMPLE_TEMPLATES`, and
  `spec.EXPERIMENT_TEMPLATES`. `spec.template_columns` gives the required and recommended
  columns, and `spec.column_rules(templates)[column]` the requirement, allowed values, and
  examples of one column.
- **Terms:** `au.ONTOLOGY_COLUMNS` names the term list of each ontology column.
  `au.canonical_term` returns the ontology spelling or `None`, and `au.search_terms(list,
  text)` finds candidates.
- **Several values:** a second value for a column goes in a column with the suffix `_1`, as
  in `comment[modification parameters]_1`. `spec.to_tsv` writes both under the same name.
- **Warnings:** outside the application Streamlit prints "No runtime found". This is harmless.

### Command line

```bash
parse_sdrf validate-sdrf -s study.sdrf.tsv -t ms-proteomics -t human
```

## Input

- **Raw file names:** one per MS run. They are the basis of the file.
- **Metadata sheet (optional):** a `.xlsx`, `.csv`, or `.tsv` with one row per sample or file.
- **Methods text (optional):** lesSDRF finds instrument, enzyme, modifications, labels,
  tolerances, and more in it, without an external service.
- **Existing SDRF (optional):** a tab-separated file to continue or to check.

Four things to check:

1. Never invent metadata. What the user's material does not state, ask for, or write
   `not available`. Sample details such as age, sex, and disease are personal data in
   clinical studies, so use only what the user provides.
2. Suggestions from methods text are not facts. Each has a confidence score; those for
   sample columns such as disease and organism part are often low. Show them to the user
   and let the user accept them.
3. Ontology columns need the exact ontology term, so look every value up. Other formats are
   fixed too: age as `45Y` or `30Y6M`, sex as `male`, `female`, or `intersex`, tolerances as
   `10 ppm` or `0.02 Da`.
4. The validation inside lesSDRF checks structure and formats, not ontology terms online.
   For a submission, also run `parse_sdrf validate-sdrf` with the ontology extra installed.

## Output

- **File:** a tab-separated text file, by convention `<name>.sdrf.tsv`, with one row per data
  file, and one row per label for labelled samples.
- **Columns:** `source name`, the `characteristics[...]` of the sample, `assay name`,
  `technology type`, the `comment[...]` columns of the measurement, and `factor value[...]`
  for the variable under study. Ontology terms in comment columns read `NT=<name>;AC=<accession>`.
- **Added on export:** the specification version, the templates, and lesSDRF as the annotation
  tool. Empty optional columns are dropped.
- **Report:** tell the user the templates, the number of rows, the validation result, and
  every value that was assumed or left as `not available`.

## Citation

Claeys T., Van Den Bossche T., Perez-Riverol Y., Gevaert K., Vizcaíno J.A., Martens L.
lesSDRF is more: maximizing the value of proteomics data through streamlined metadata
annotation. *Nature Communications* 14, 6743 (2023). doi:10.1038/s41467-023-42543-5

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when lesSDRF does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/CompOmics/lesSDRF
- **Manual:** `lesSDRF_manual.pdf` in the repository
- **Specification:** https://sdrf.quantms.org/, for what each column means, and
  https://github.com/bigbio/sdrf-pipelines for the validator
- **Built-in help:** `parse_sdrf validate-sdrf --help` and `parse_sdrf list-templates`
- **Issues:** https://github.com/CompOmics/lesSDRF/issues, for known problems and for
  reporting behaviour that differs from the documentation
