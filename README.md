# CompOmics plugin

Agent skills that let AI agents such as Claude and OpenAI Codex run the tools of the
[CompOmics](https://www.compomics.com) group (VIB-UGent): how to install them, how to prepare
the input, and how to run them. The skills follow the open Agent Skills format (one `SKILL.md`
per tool), so any agent that supports that format can use them.

## Skills

| Skill | What the agent does with it |
|---|---|
| `deeplc` | Predicts peptide retention times with [DeepLC](https://github.com/compomics/DeepLC), calibrated to your own LC setup. |
| `im2deep` | Predicts peptide collisional cross sections and ion mobility with [IM2Deep](https://github.com/compomics/IM2Deep). |
| `ms2pip` | Predicts peptide fragmentation spectra with [MS²PIP](https://github.com/compomics/ms2pip). |
| `spectral-library` | Builds a predicted spectral library by combining the three tools above: spectra, retention time, and ion mobility. |
| `ms2rescore` | Rescores search engine results with [MS²Rescore](https://github.com/compomics/ms2rescore) to get more peptide identifications at the same FDR. |
| `omicsfm` | Embeds proteomics and transcriptomics samples and derives protein or gene attention networks with [OmicsFM](https://github.com/CompOmics/OmicsFM). |
| `dia-search` | Searches DIA proteomics data with [MuMDIA](https://github.com/CompOmics/MuMDIA) to identify and quantify peptides and proteins, and shows the results with [visDIA](https://github.com/CompOmics/visDIA). |
| `peptonizer2000` | Finds which taxa are present in a metaproteomics sample, with a probability for each, using the [Peptonizer2000](https://github.com/unipept/Peptonizer2000). |
| `psm-utils` | Reads, converts, and handles PSM files and search engine results with [psm_utils](https://github.com/CompOmics/psm_utils). |
| `mlmarker` | Predicts the tissue of origin of a proteomics sample, and the proteins that drive the prediction, with [MLMarker](https://github.com/TineClaeys/MLMarker). |
| `modpa` | Finds associations between post-translational modifications across many MS runs, and builds and clusters the PTM network, with [MoDPA](https://github.com/CompOmics/MoDPAv1.0). |
| `lessdrf` | Creates and validates SDRF metadata files for proteomics data with [lesSDRF](https://github.com/CompOmics/lesSDRF). |
| `scop3p` | Looks up human phosphorylation sites with their evidence, structures, predicted kinases, and mutations in [Scop3P](https://iomics.ugent.be/scop3p/). |
| `thermorawfileparser` | Converts Thermo RAW files to mzML, MGF, or Parquet on any operating system with [ThermoRawFileParser](https://github.com/CompOmics/ThermoRawFileParser). |

More tools will follow.

## Install

### Claude

**Claude (web or desktop app).** Open *Customize > Plugins*, choose *Add > Add marketplace*,
and enter the address of this repository (`compomics/CompOmics-Plugin`). Then add the *CompOmics*
plugin from the list.

**Claude Code.**

```
/plugin marketplace add compomics/CompOmics-Plugin
/plugin install compomics@compomics
```

### OpenAI Codex

Add this repository as a plugin marketplace:

```
codex plugin marketplace add CompOmics/CompOmics-Plugin
```

Then install the *CompOmics* plugin from the Plugins Directory in the Codex or ChatGPT
desktop app.

### Other agents

Copy the folders under `skills/` into the skills directory of your agent. Each folder is a
self-contained skill.

## Use

Ask in your own words, for example:

- "Predict retention times for the peptides in `peptides.csv`. `identified.tsv` has peptides
  from the same gradient with their observed retention times."
- "Add DeepLC retention times to my Sage results."
- "Predict CCS values for these peptides; `calibration.csv` has CCS values we measured."
- "Build an MSP spectral library for `proteins.fasta` for a timsTOF."
- "Rescore my Sage results; the spectra are in `run1.mzML`."
- "Search my DIA runs in `raw/` against `human.fasta`."
- "Which species are in this gut sample? The peptides are in `peptides.tsv`."
- "Convert my MaxQuant `msms.txt` to a Parquet file."
- "Which tissue does this sample look like? The protein counts are in `proteins.csv`."
- "Which phosphosites vary together with p53 S15 in this MoDPA association list?"
- "Make an SDRF file for my PRIDE submission from this sample sheet and methods section."
- "Which phosphosites are known on human p53, and what is the evidence for S315?"
- "Convert the RAW files in this folder to mzML."

The agent loads the matching skill by itself. In Claude Code you can also call a skill
explicitly: type `/compomics:deeplc`,
`/compomics:im2deep`, `/compomics:ms2pip`, `/compomics:spectral-library`,
`/compomics:ms2rescore`, `/compomics:omicsfm`, `/compomics:dia-search`,
`/compomics:peptonizer2000`, `/compomics:psm-utils`, `/compomics:mlmarker`, `/compomics:modpa`, `/compomics:lessdrf`, `/compomics:scop3p`, or `/compomics:thermorawfileparser`.

The tools run where the agent can execute commands, for example Claude Code, Codex, or Claude
with access to a folder on your computer. The agent installs a tool when it is not there yet;
the Python tools need Python 3.11 or newer. MS²PIP downloads its models on first use, so it
needs internet access to `genesis.ugent.be` or `zenodo.org`.

## Repository layout

```
.claude-plugin/
    plugin.json           plugin manifest for Claude (name, version)
    marketplace.json      lets people install straight from this repository
.codex-plugin/
    plugin.json           plugin manifest for OpenAI Codex and ChatGPT
assets/
    logo.png              CompOmics logo, used as the plugin icon
skills/
    deeplc/SKILL.md       one page of notes, plus links to the tool's own documentation
    im2deep/SKILL.md
    ms2pip/SKILL.md
    spectral-library/SKILL.md   a workflow that points to the three tool skills
    ms2rescore/SKILL.md
    omicsfm/SKILL.md
    dia-search/SKILL.md
    peptonizer2000/SKILL.md
    psm-utils/SKILL.md
    mlmarker/SKILL.md
    modpa/SKILL.md
    lessdrf/SKILL.md
    scop3p/SKILL.md
    thermorawfileparser/SKILL.md
```

Each skill is one short file: what the tool is for, how to install and run it, the few
things that go wrong silently, and links to the tool's README and documentation, which stay
the authority. To add a tool, add a folder under `skills/` with its own
`SKILL.md`, and raise `version` in both
`.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` so that existing users receive
the update.

## Citing

The skills remind users to cite the tools they use:

- DeepLC: Bouwmeester et al., *Nature Methods* (2021), doi:10.1038/s41592-021-01301-5
- IM2Deep: Devreese et al., *Analytical Chemistry* (2025), doi:10.1021/acs.analchem.5c01142
- MS²PIP: Declercq et al., *Nucleic Acids Research* (2023), doi:10.1093/nar/gkad335
- MS²Rescore: Buur, Declercq et al., *Journal of Proteome Research* (2024), doi:10.1021/acs.jproteome.3c00785;
  for timsTOF data also Declercq, Devreese et al., *Journal of Proteome Research* (2025), doi:10.1021/acs.jproteome.4c00609
- OmicsFM: Heyndrickx et al., *bioRxiv* (2026), doi:10.64898/2026.08.25.747021
- MuMDIA: no publication yet; cite https://github.com/CompOmics/MuMDIA with the release used
- Peptonizer2000: "The Peptonizer2000: bringing confidence to metaproteomics", *bioRxiv* (2024), doi:10.1101/2024.05.20.594958
- psm_utils: Gabriels et al., *Journal of Proteome Research* (2022), doi:10.1021/acs.jproteome.2c00609
- MLMarker: no publication yet; cite https://github.com/TineClaeys/MLMarker with the version used
- MoDPA: Zenodo record, doi:10.5281/zenodo.18310674
- lesSDRF: Claeys et al., *Nature Communications* (2023), doi:10.1038/s41467-023-42543-5
- Scop3P: Ramasamy et al., *Journal of Proteome Research* (2020), doi:10.1021/acs.jproteome.0c00306
- ThermoRawFileParser: Hulstaert et al., *Journal of Proteome Research* (2020), doi:10.1021/acs.jproteome.9b00328
