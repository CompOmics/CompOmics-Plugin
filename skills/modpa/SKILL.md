---
name: modpa
description: Find associations between post-translational modifications (PTMs) across many proteomics experiments using correlations. Use when the user wants to find PTM sites that are co-regulated, study PTM crosstalk, build or cluster a PTM association network from peptidoform identifications and counts over many MS runs, reproduce the MoDPA results, or when user mentions MoDPA.
---

# MoDPA

MoDPA (Modification-Dependent Protein Associations) infers which PTM events vary together
across many MS runs. It builds a matrix of relative PTM counts per MS run, embeds each PTM event
with a variational autoencoder (VAE), scores every pair of PTM events in that latent space, and
clusters the resulting network.

MoDPA works at the level of single modification sites. When the question is about whole
proteins or genes, without modifications, use the `omicsfm` skill instead.

These notes are for MoDPA v1.0, the repository as of September 2026. The tool's own
documentation is the authority: see "References" at the end for anything not covered here.

## Install

MoDPA is a set of analysis scripts, not a package, so it is cloned and run by path.

- `git clone https://github.com/CompOmics/MoDPAv1.0`, then from the repository root
  `conda env create -f env.yml` and `conda activate MoDPA-env`. The environment uses Python 3.10.
- Without conda, the `pip:` list of `env.yml` installs with pip in a Python 3.10 virtual
  environment, again from the repository root.
- `env.yml` has no TensorFlow, which training, validating, and encoding all need. On a CPU,
  add `pip install tensorflow==2.21.0`. With a GPU on WSL, run
  `bash setup-wsl-gpu.sh setup` and then `bash setup-wsl-gpu.sh check` instead.

## API

MoDPA can be used in three ways:

- **Command line:** one script per step, in five numbered stage folders. This is the main way.
- **Python:** the functions in `modpa_network_utilities.py`, to query a network.
- **Notebooks:** stages 1, 4, and 5 also come as Jupyter notebooks.

### Command line

Run the scripts from the folder where the results should go. Stage 1 turns identifications
into the MoDPA matrix:

```bash
Q=MoDPAv1.0/1-quant-pipeline-latest
python $Q/quant_pipeline_executable.py ids.csv.gz counts.csv.gz $Q/Human_2026_01_canonical.fasta.gz \
    -p myrun -m $Q/PTMs-of-interest-submission.csv -c $Q/MQcontaminants_2023_11_14.fasta.gz
```

Stage 2 trains the VAE and scores the PTM pairs, one command after the other:

```bash
V=MoDPAv1.0/2-VAE-code
python $V/VAE_gridsearch_subprocess.py MoDPA_matrices_myrun/<matrix>.pkl.gz -f models -p grid.json
python $V/VAE_validation.py models                   # ranks the models
python $V/VAE_encode.py models/<run> MoDPA_matrices_myrun/<matrix>.pkl.gz
python $V/calculate_sdcorr.py models/<run>           # scores every PTM pair
python $V/build_modpa_network.py models/<run>/<...>-signed-distances.csv.gz
```

- **Grid:** `grid.json` is a list of `[loss, hidden1, hidden2, latent_dim, rec_weight_exponent,
  replicate]`, for example `[["cos+KL", 5120, 512, 128, 5, 0]]`. Without `-p` the built-in grid
  trains that large model three times, which needs a GPU on real data.
- **Network:** an edge is kept when `Score >= 0.6` and `qvalue < 0.05`; change this with
  `--min-score` and `--qvalue`. `--ptm-names <PTM list>` adds modification names.
- **Later stages:** validation against pulsed SILAC (3), annotation against UniProt (4), and
  Reactome pathway analysis (5) each have a README in their folder.

### Python

```python
import sys; sys.path.insert(0, "MoDPAv1.0")
from modpa_network_utilities import parse_network, build_graph, run_leiden

edges = parse_network("<...>-signed-distances.csv.gz", min_score=0.6).collect()
site = "P04637|15|S|21"
partners = edges.filter((edges["nodeA"] == site) | (edges["nodeB"] == site))
clusters = run_leiden(build_graph(edges))            # node -> cluster
```

## Input

- **Peptidoform IDs:** a CSV with one row per modification of a peptidoform, and exactly these
  columns in this order: `peptidoform_id`, `peptide_id`, `is_modified` (`t` or `f`), `sequence`,
  `ptm_name` (as `[21]Phospho`), `ptm_loc` (position in the peptide, from 1), `ptm_res`,
  `classification`. An unmodified peptidoform has one row with the last four columns empty.
- **Peptidoform counts:** a CSV with `file_name`, `PXD`, `peptidoform_id`, `psm_counts`.
- **FASTA:** the proteins to map to. A human one and a contaminant one are in the stage 1 folder.
- **PTM list:** a CSV with `AA`, `unimod_id`, `ptm_name`, one row per residue and modification.

Four things to check:

1. The README does not describe the two input files; the columns above come from the code. For
   data from another source, build these files first and test on a small part.
2. A site only counts in an MS run where both its modified and its unmodified form were
   identified, and each PTM event must be seen in at least 5 runs. MoDPA is therefore meant
   for hundreds of runs or more, not for a single experiment.
3. The names in the PTM list must match `ptm_name` exactly, and the FASTA file must be the same
   in stage 1 and in `build_modpa_network.py`, which stops on an unknown accession.
4. Stage 1 stops if a `counts-per-msrun` folder is left from an earlier run. Delete it first.

## Output

- **Matrix:** `MoDPA_matrices_<prefix>/<prefix>-PTMs-thresh5r5c-std0.05.pkl.gz`, a pandas table
  with PTM events as rows and MS runs as columns, and a CSV that lists the PTM events.
- **Models:** one folder per trained model in the output folder, and `models_summary.csv`
  after validation.
- **Association list:** `<...>-signed-distances.csv.gz` in the model folder, with `nodeA`,
  `nodeB`, `Score`, `pval`, `distance`, `PCC`, `qvalue`. A node is
  `UniProtAccession|Position|Residue|UnimodID`. `Score` is the signed distance correlation.
- **Network:** `<prefix>-filtered-distances.csv` with the kept edges, and
  `<prefix>-Leiden-clusters.csv` with the cluster, protein, and gene of every node.
- **Reading it:** an edge means two PTM events vary together across runs; it is not proof of
  crosstalk. The README warns that `shared_peptide` and `potential_artefact` are rough.
- **Report:** tell the user the number of MS runs and PTM events in the matrix, the model that
  was used, the thresholds, and the number of nodes, edges, and clusters.

The published data and models are on Zenodo (see the README). The models archive holds weights
only, so run `VAE_encode.py` and `calculate_sdcorr.py` on a model before the later stages.

## Citation

The README names no publication. Ask users to cite the repository and the Zenodo record,
"MoDPA: Inferring Modification-dependent Protein Associations from Uniformly Reprocessed Mass
Spectrometry" (doi:10.5281/zenodo.18310674), and to check the README for a paper.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the repository is newer than the one checked here, or when MoDPA does not behave
as described. Where the scripts and these notes disagree, the scripts are right.

- **README:** https://github.com/CompOmics/MoDPAv1.0
- **Documentation:** the `README.md` in each of the five stage folders, with the commands,
  inputs, and outputs of that stage
- **Built-in help:** `python <script>.py -h` for the exact options of each script
- **Issues:** https://github.com/CompOmics/MoDPAv1.0/issues, for known problems and for
  reporting behaviour that differs from the documentation
