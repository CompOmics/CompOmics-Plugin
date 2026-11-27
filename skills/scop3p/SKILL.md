---
name: scop3p
description: Look up human phosphorylation sites and their context. Use when the user wants to know which phosphosites are known on a human protein, the mass spectrometry evidence for a phosphosite, its structural or biophysical context, predicted kinases, mutations or disease context around it, to search phosphosites by gene, protein, or project, or when user mentions Scop3P.
---

# Scop3P

Scop3P is a knowledgebase of human phosphorylation sites. It combines uniformly reprocessed
phosphoproteomics data from PRIDE with UniProt annotations, PDB and AlphaFold structures,
biophysical predictions, conservation, mutations, and project metadata.

These notes are for Scop3P 5.0.0 and version 1 of its REST API. The tool's own documentation
is the authority: see "References" at the end for anything not covered here.

## Install

- The website and the REST API need no installation and no key. Any HTTP client works, for
  example `requests` in Python.
- `pip install scop3p` (also on Bioconda) gives a Python client and the `scop3p` command.
  Version 1.1.0 of it calls endpoints from before version 1 of the API, so test it on one
  protein first and use the REST API directly when it fails.

## API

Scop3P can be used in four ways:

- **REST API:** `https://iomics.ugent.be/scop3p/api/v1/...`, the main way for a script.
- **Website:** https://iomics.ugent.be/scop3p/, to search, browse, and view structures.
- **Downloads:** the source tables of the whole database, for proteome-wide work.
- **Python client:** the `scop3p` package, see "Install".

### REST API

All endpoints are `GET` requests that return JSON.

```python
import requests
base = "https://iomics.ugent.be/scop3p/api/v1"
protein = requests.get(f"{base}/proteins/accession/P04637", timeout=30)
protein.raise_for_status()                      # 404 when Scop3P does not have the protein
sites = requests.get(f"{base}/proteins/P04637/modifications", timeout=30).json()
```

| Endpoint | Gives |
|---|---|
| `/proteins/accession/{accession}`, `/proteins/gene/{gene}`, `/proteins/uniprot_id/{entry}` | one protein |
| `/proteins/keyword/{word}`, `/proteins/pdb_id/{pdb}`, `/proteins/project_id/{PXD}` | matching proteins |
| `/proteins/{accession}/modifications` | the phosphosites of a protein |
| `/proteins/{accession}/peptides` | the peptides and projects behind those sites |
| `/proteins/{accession}/kinase-predictions` | predicted kinases per site |
| `/proteins/{accession}/structures-modifications` | PDB structures with the mapped sites |
| `/proteins/{accession}/af_structure_modifications` | the AlphaFold model with the mapped sites |
| `/proteins/{accession}/mutations`, `/proteins/{accession}/projects` | variants, and PRIDE projects |
| `/phosphosites/search` | a search over all sites, with filters |
| `/projects`, `/projects/{PXD}`, `/stats/overview`, `/downloads` | projects, totals, and file list |

`/phosphosites/search` takes `protein`, `gene`, `project`, `position`, `source`, `disease`,
`min_probability`, `sort_by`, and `sort_desc`. It is paged with `page` and `page_size` (at
most 200), and returns `items` and `total`.

### Website and downloads

The home page searches by gene, UniProt entry, or PDB identifier. The "Downloads" page lists
tab-separated tables (proteins, modifications, peptides, mutations, structures, projects) of
up to a few hundred megabytes each. Their columns can differ from the API responses.

## Input

- **Protein:** a UniProt accession (`P04637`), a gene name (`TP53`), or an entry name
  (`P53_HUMAN`).
- **Other keys:** a PDB identifier, a PRIDE project identifier (`PXD...`), or a keyword.
- **Site:** a position in the canonical UniProt sequence.

Four things to check:

1. Scop3P holds human proteins only. Look the protein up first: the list of phosphosites
   comes back empty, without an error, for an accession Scop3P does not have. An empty list
   therefore means "no known sites" only when the protein itself was found.
2. Positions follow the canonical UniProt sequence. Convert isoform or peptide positions
   before comparing.
3. `min_probability` in the search takes a value from 0 to 1, while `best_probability` in
   the results runs from 0 to 100. Check that the filter did what was meant, or filter the
   results afterwards.
4. Some answers are large: a well-studied protein has hundreds of structures and thousands
   of mutations. For many proteins at once, use the download files, not thousands of
   requests.

## Output

- **Phosphosite:** `uniprot_position`, `modified_residue`, `source`, `best_probability`,
  `number_of_projects`, `best_peptide`, `usi`, and disease and tissue fields. `source` is
  `PRIDE` (seen by mass spectrometry), `UniProt` (curated), or both; a UniProt-only site
  has no probability.
- **Peptide:** the sequence, PRIDE project, localisation probability per candidate residue,
  and a USI that points to the spectrum.
- **Kinase prediction:** candidate kinases per site with a percentile and a score.
- **Structure:** per structure, the mapped residues with secondary structure and solvent
  accessibility.

Scop3P asks that its layers are kept apart when reading them:

- A kinase prediction is a sequence preference, not evidence that the kinase acts on the site.
- A site mapped onto a PDB or AlphaFold structure is a position annotation. It does not show
  that the phosphate is present in that structure, or that phosphorylation changes it.
- A site found in a sample from a disease is not thereby relevant to that disease.
- Sites on the same protein are not proven to occur together on one molecule.

**Report:** tell the user the accession, the position, the source, the probability, and the
number of projects of each site, and say which statements are observations, which are
curated annotations, and which are predictions.

## Citation

Ramasamy P., Turan D., Tichshenko N., Hulstaert N., Vandermarliere E., Vranken W., Martens L.
Scop3P: A Comprehensive Resource of Human Phosphosites within Their Full Context. *Journal of
Proteome Research* 19, 3478-3486 (2020). doi:10.1021/acs.jproteome.0c00306

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the API is newer than the one checked here, or when Scop3P does not behave as
described. Where the live API and these notes disagree, the API is right.

- **Website:** https://iomics.ugent.be/scop3p/
- **API documentation:** https://iomics.ugent.be/scop3p/api/v1/docs, with every endpoint, and
  https://iomics.ugent.be/scop3p/api/v1/openapi.json for the same as a machine-readable file
- **Documentation:** https://iomics.ugent.be/scop3p/documentation, with a guide on how to
  interpret a phosphosite and the definition of every field
- **Python client:** https://github.com/Bio2Byte/scop3p-api-client, and `scop3p --help`
- **Contact:** scop3p.compomics@vib-ugent.be, for missing entries and for reporting behaviour
  that differs from the documentation
