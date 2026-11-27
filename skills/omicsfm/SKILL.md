---
name: omicsfm
description: Embed proteomics or transcriptomics samples and find related proteins or genes with OmicsFM, a transformer foundation model for omics expression data. Use when the user wants embeddings of whole proteomes or transcriptomes, a map of samples by tissue or cell type, protein or gene embeddings, a protein-protein network or protein associations from expression or PSM data, prediction of held-out expression values, or when user mentions OmicsFM.
---

# OmicsFM

OmicsFM (CompOmics) is a transformer foundation model for proteomics, bulk transcriptomics,
and single-cell transcriptomics. From the proteins or genes detected in a sample it gives
sample embeddings, protein or gene embeddings, and attention networks. It is state of the art
for recovering known protein-protein and gene-gene associations across different databases 
as reference. 

OmicsFM works at the level of whole proteins and genes. When the question is about
modification sites, use the `modpa` skill instead.

These notes are for OmicsFM 1.0.0. Installation, the command line, and the input handling
were checked; the model itself was not run when they were written, so rely on the README and
the tutorials for anything about results. See "References" at the end.

## Install

- Use a virtual environment on Python 3.10 or newer, and install PyTorch before OmicsFM so
  that the right build is used. Check for an NVIDIA GPU first, with `nvidia-smi`.
  - **GPU present:** install the CUDA build,
    `pip install torch --index-url https://download.pytorch.org/whl/cu128`, choosing the index
    on pytorch.org that matches the driver. This step matters most on Windows, where the
    default PyTorch is CPU-only. Confirm that
    `python -c "import torch; print(torch.cuda.is_available())"` prints `True`.
  - **No GPU:** on Linux install the CPU-only build,
    `pip install torch --index-url https://download.pytorch.org/whl/cpu`, to avoid a download
    of several GB.
- Then `pip install omicsfm`.
- Checkpoints and datasets download from the Hugging Face Hub on first use, into `~/.omicsfm`
  or the folder set in `OMICSFM_HOME`. If access is refused, the user must log in
  (`hf auth login`, or `HF_TOKEN`); the README states which artifacts are gated.
- Where the Hub cannot be reached, ask the user to put the files in a folder as
  `model/<name>/best_model.ckpt` and `model/<name>/config.yaml`, and set `OMICSFM_HOME` to it.
- The tutorials and the reference matrices are only in a checkout of the repository.

## API

OmicsFM can be used in three ways:

- **Python:** `omicsfm.api` and `omicsfm.attention`. The only way to run the model.
- **Command line:** `omicsfm download`, which only fetches checkpoints and datasets ahead of
  time.
- **Website:** https://compomics.github.io/OmicsFM_webview/, precomputed interactive maps of
  samples, proteins and genes, and tissue-specific attention networks, with no installation.

### Python

```python
import torch
from omicsfm.hub import get_checkpoint, get_dataset
from omicsfm.api import compute_sst, visualize_sst
from omicsfm.attention import attention_map

device = "cuda" if torch.cuda.is_available() else "cpu"
ckpt = get_checkpoint("proteomics")                  # downloads once
data = get_dataset("proteomics_uniprot", "test")     # or the user's own .h5ad or AnnData

sst = compute_sst(str(ckpt), str(data), device=device, batch_size=32)
visualize_sst(sst, save_path="samples.html")
network = attention_map(str(ckpt), str(data), device=device)
```

| Function | Gives |
|---|---|
| `api.compute_sst` | one embedding per sample (sample summary token, SST) |
| `api.visualize_sst`, `api.visualize_proteins` | interactive plots of sample or protein embeddings |
| `api.predict` | predicted expression bins for held-out features, with error metrics |
| `attention.attention_map` | a protein-by-protein attention map over a dataset |
| `attention.eval_attention_heads`, `attention.enrichment_curves` | attention scored against interaction and pathway databases |

Checkpoints are named by modality: `proteomics`, `bulk_transcriptomics`, and
`sc_transcriptomics`, each also with the suffix `_esmc`. The plain ones need data in the
protein or gene space they were trained on. The `_esmc` ones use protein sequence embeddings
and need `pip install "omicsfm[esmc]"` plus the `fasta_path` and `esmc_cache` arguments, as
the PSM tutorial shows.

### Command line

```bash
omicsfm download --dry-run          # show what would be fetched, and its size
omicsfm download                    # the checkpoints
omicsfm download models test --yes  # checkpoints and test datasets (several GB)
```

## Input

- **Data:** a path to an `.h5ad` file, or an AnnData object in memory. Samples are rows and
  proteins or genes are columns; the column names are accessions (UniProt for the proteomics
  checkpoints) and the values are raw abundances. Values are binned by rank within each
  sample, so any monotone abundance scale works.
- **From PSMs:** count PSMs per protein with `psm_utils`, divide by protein length, and build
  the AnnData from that table, as the tutorial `attention_network_from_psms.ipynb` does.

Three things to check:

1. `device` defaults to `"cuda"` in every function. Use the GPU whenever
   `torch.cuda.is_available()` is true, and pass `device="cpu"` otherwise. If the machine has
   a GPU but that check is false, the CPU build of PyTorch is installed: reinstall the CUDA
   build as described under "Install".
2. The model reads at most 1024 proteins or genes per pass. Deeper samples need several
   passes, set with `n_epochs` in `attention_map`; the SST tutorial explains the same for
   sample embeddings.
3. Scoring against the reference databases needs the repository checkout: pass
   `gt_dir="<repository>/reference"`, because a pip install does not contain those files.

## Output

- **`compute_sst`:** a dictionary with `sst_emb`, an array of one embedding per sample, and
  `sample_ids` in the same order.
- **`attention_map`:** a dictionary with `attn`, a protein-by-protein array, `count`, how
  often each pair was seen together, and `proteins`, the accessions for rows and columns.
- **`predict`:** a dictionary with predicted and true bins per sample and a `metrics` entry.
- **Plots:** Plotly figures; `save_path` ending in `.html` writes an interactive file.
- **Files:** a cache is written next to an `.h5ad` file when it is first read.
- **Values:** attention pairs that no database supports are hypotheses for follow-up, not
  established interactions. Say so when reporting a network.

## Citation

Heyndrickx S., Gabriels R., Ramadasan H., Martens L., Claeys T. OmicsFM brings proteomics
into the foundation model era. *bioRxiv* (2026). doi:10.64898/2026.08.25.747021

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when OmicsFM does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/CompOmics/OmicsFM
- **Tutorials:** the `tutorials` folder of the repository, with executed notebooks for the
  attention network from PSMs, sample embeddings, and protein embeddings
- **Built-in help:** `omicsfm download --help`, and the docstrings of the functions above
- **Checkpoints:** https://huggingface.co/rednaSander/omicsfm
- **Issues:** https://github.com/CompOmics/OmicsFM/issues, for known problems and for
  reporting behaviour that differs from the documentation
