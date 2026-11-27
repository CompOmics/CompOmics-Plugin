---
name: peptonizer2000
description: Find out which taxa are present in a metaproteomics sample, with a probability for each. Use when the user wants taxonomic analysis or taxonomic inference of metaproteomics peptide identifications, wants to know which species or organisms are in a microbiome sample from proteomics data with a confidence for each, or when user mentions Peptonizer, Peptonizer2000, or PepGM.
---

# Peptonizer2000

The Peptonizer2000 (Unipept, Ghent University) infers which taxa are present in a
metaproteomics sample. It takes the identified peptides with their scores, looks up the taxa
each peptide can come from in Unipept, and computes a probability for every candidate taxon
with a graphical model.

These notes are for the repository at version 0.1.28 (`peptonizer_rust` 0.1.1). Installation
and the workflow plan were checked; the analysis itself was not run when they were written,
because it needs the Unipept web service. Rely on the README for anything about results: see
"References" at the end.

## Install

- There is no PyPI package. Clone https://github.com/unipept/Peptonizer2000.
- **Workflow with conda,** as the README describes: in `snakemake/workflow`, run
  `conda env create -f env.yml`, install Snakemake into that environment, and activate it.
- **Own environment:** do not install it next to the other tools of this plugin. Its
  dependency `rbo` requires NumPy below 2 and downgrades it, which breaks them.
- **Workflow without conda:** in a virtual environment on Python 3.12, run
  `pip install snakemake rbo matplotlib numpy pandas`, then `pip install` the wheel for the
  platform from the `peptonizer_rust/dist` folder of the repository. The wheels are built for
  Python 3.12 only.
- **Native tools:** `cargo build --release -p peptonizer_analysis` from the repository root,
  which needs a Rust toolchain.
- **Network:** the taxonomic analysis calls `api.unipept.ugent.be`. Where that host is
  blocked, the first step fails with `Failed to retrieve taxa data`; use a machine with
  access, or the web application.

## API

The Peptonizer2000 can be run in three ways:

- **Snakemake workflow:** from a peptide list to probabilities per taxon and a bar plot. The
  default choice.
- **Native command-line tools:** `taxonomic_analysis`, `protein_inference`, and
  `functional_analysis`, for when the user supplies the peptide-to-taxon, peptide-to-protein,
  or peptide-to-function relationships themselves.
- **Unipept web application:** https://unipept.ugent.be, which has the Peptonizer built in
  and needs no installation.

### Snakemake workflow

```bash
cd snakemake/workflow
snakemake -n            # show the planned jobs without running them
snakemake --cores 4     # add --use-conda with the conda setup of the README
```

All settings are in `snakemake/config/config.yaml`, which must stay in that location:

| Setting | Meaning |
|---|---|
| `input_file` | the peptide file, relative to the `workflow` folder |
| `data_dir` | where the results go |
| `taxon_query` | NCBI taxon IDs that restrict the search; `[2]` is bacteria, `[1]` is everything |
| `taxon_rank` | the rank at which taxa are reported, `species` by default |
| `alpha`, `beta`, `prior` | the values of the parameter grid search |
| `effects_in_graph`, `effects_in_plot` | how many taxa enter the model and the plot |

Ask the user what is known about the sample, to set `taxon_query` and `taxon_rank`. The grid
search runs one job per parameter combination, 24 with the defaults, so more cores make it
faster.

### Native command-line tools

```bash
./target/release/taxonomic_analysis --peptide-taxa peptide_taxa.tsv \
    --peptide-scores peptide_scores.tsv --peptide-counts peptide_counts.tsv \
    --output taxonomic_analysis_results.tsv
```

`protein_inference` and `functional_analysis` take `--peptide-proteins` and
`--peptide-functions` instead, and make no Unipept queries.

### Unipept web application

The web application is operated by the user, not by Claude.

## Input

- **Workflow:** a tab-separated file with the header `peptide` and `score`: the peptide
  sequence and the score the search engine gave it, one row per PSM. A peptide that was
  identified several times appears on several rows. In the test files of the repository the
  scores lie between 0 and 1, with higher being better.
- **Native tools:** three tab-separated files without a header: `peptide` and ID, `peptide`
  and score, and `peptide` and PSM count. A peptide may have several rows in the first file.
- **Where the peptides come from:** any search of the metaproteomics data. The test files
  were made with X!Tandem and MS²Rescore; the `ms2rescore` skill covers that step.

Two things to check:

1. The workflow needs internet access to the Unipept web service for every run.
2. `taxon_query` decides which taxa can be found at all. Do not leave it at bacteria when the
   sample may contain other organisms.

## Output

- **Workflow:** in `data_dir`, `peptonizer_result.json` holds the result of the best
  parameter set and `peptonizer_result.png` is a bar plot of the highest scoring taxa.
  `best_parameters.csv` names the chosen parameters, and the folders per prior hold the
  results of every parameter combination.
- **Native tools:** a tab-separated file with a header, one row per ID and its `probability`,
  sorted from high to low.
- **Values:** the numbers are probabilities that a taxon is present, not abundances. Report
  them with the `taxon_query` and `taxon_rank` that were used.

## Citation

Ask users to cite the Peptonizer2000 publication, "The Peptonizer2000: bringing confidence to
metaproteomics", bioRxiv (2024), doi:10.1101/2024.05.20.594958, and to check whether a
journal version has appeared since.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the repository is newer than the version checked here, or when the Peptonizer2000
does not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/unipept/Peptonizer2000, with the installation steps, the
  configuration file, the output files, and the native tools
- **Configuration:** `snakemake/config/config.yaml` in the repository, with a comment on every
  setting
- **Test files:** `snakemake/resources/test_files`, as examples of the input format
- **Unipept:** https://unipept.ugent.be, the web application and its documentation
- **Issues:** https://github.com/unipept/Peptonizer2000/issues, and unipept@ugent.be for
  questions
