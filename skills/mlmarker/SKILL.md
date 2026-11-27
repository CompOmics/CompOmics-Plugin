---
name: mlmarker
description: Predict which tissue a proteomics sample comes from, and which proteins drive that prediction. Use when the user wants to predict or check the tissue of origin of a human proteomics sample from its identified proteins, explain a tissue prediction per protein, find the tissue-specific proteins in a sample, or when user mentions MLMarker.
---

# MLMarker

MLMarker predicts the tissue of origin of a proteomics sample from the proteins identified in
it, and explains each prediction with SHAP values per protein. It ships two trained models: a
quantitative one and a binary one.

These notes are for MLMarker 0.1.6. The tool's own documentation is the authority: see
"References" at the end for anything not covered here.

## Install

- `pip install mlmarker`, in a virtual environment of its own on Python 3.11 or older. It pins
  `numpy==1.23.5`, which has no build for newer Python versions.
- Do not install it next to the other tools of this plugin: the pin downgrades NumPy and
  breaks them.
- The trained models are inside the package, so predictions need no download. The helper
  functions that look up protein information do need internet access.

## API

MLMarker can be used in one way:

- **Python:** `from mlmarker import MLMarker`. There is no command line and no web
  application.

### Python

```python
import pandas as pd
from mlmarker import MLMarker

sample = pd.read_csv("sample.csv")                 # one row, one column per protein

model = MLMarker(binary=False, penalty_factor=1)   # binary=True for the binary model
missing = model.load_sample(sample, output_added_features=True)
predictions = model.predict_top_tissues_shap(n_preds=5)
shap_table = model.explainability.get_shap_values(n_preds=5)
```

| Call | Gives |
|---|---|
| `MLMarker(binary=False)` | the quantitative model; `binary=True` gives the presence/absence model |
| `penalty_factor` | how much proteins that are absent from the sample count against a tissue: 0 is not at all, 1 is fully |
| `get_model_features()`, `get_model_classes()` | the proteins the model uses and the tissues it can predict |
| `load_sample(df, output_added_features=True)` | fits the sample to the model and returns the model proteins it did not contain |
| `predict_top_tissues_shap(n_preds=5)` | the best scoring tissues |
| `explainability.get_shap_values()` | the contribution of every protein to every tissue |
| `explainability.calculate_NSAF(df, lengths)` | NSAF values from a table with the columns `count` and `Length` |
| `radar_chart()`, `shap_force_plot()` | plots, in a notebook only |

`mlmarker.utils` has `get_protein_info`, `get_hpa_info`, and `get_go_enrichment` to look up
the proteins that drive a prediction.

## Input

- **Shape:** a pandas DataFrame with one row for the sample and one column per protein. The
  column names are UniProt accessions, as in `get_model_features()`.
- **Values:** NSAF values for the quantitative model, and 1 or 0 for the binary model. NSAF
  is the spectral count of a protein divided by its length, divided by the sum of that ratio
  over all proteins.
- **From search results:** count the PSMs per protein, for example with the `psm-utils` skill,
  and compute NSAF with the protein lengths from the FASTA file.

Three things to check:

1. Proteins of the model that are missing from the sample are filled with 0, and columns the
   model does not know are dropped, both without a message. Compare the list that
   `load_sample` returns with the number of model features, and tell the user how many
   proteins of the sample were actually used. With few of them, the prediction means little.
2. The models can only answer with one of their own tissues. List them with
   `get_model_classes()` and say so when the user's tissue is not among them.
3. The accessions and tissues of the models are human. Do not use it for other species.

## Output

- **Predictions:** a list of `(tissue, score)` pairs, best first. The score is the sum of the
  SHAP values of the tissue plus its base value. It ranks the tissues, but it is not a
  calibrated probability, and with a penalty it can be negative.
- **Explanation:** `get_shap_values()` returns a table with tissues as rows and proteins as
  columns; the proteins with the largest values for a tissue drive its prediction.
- **Plots:** `radar_chart()` shows a figure and returns nothing, and `shap_force_plot()` needs
  IPython, so outside a notebook neither leaves a file. To give the user a figure, build it
  from the predictions with Plotly and save it with `write_html`.
- **Report:** tell the user the model, the `penalty_factor`, the number of proteins used, and
  the top tissues with their scores.

## Citation

The README names no publication. Ask users to cite the repository,
https://github.com/TineClaeys/MLMarker, with the version they used, and to check the README
for a reference.

## References

These sources are maintained by the developers. Read them when a task goes beyond these
notes, when the installed version is newer than the one checked here, or when MLMarker does
not behave as described. Where the installed tool and these notes disagree, the tool is
right.

- **README:** https://github.com/TineClaeys/MLMarker
- **Package:** https://pypi.org/project/mlmarker/
- **Built-in help:** the docstrings of `MLMarker` and of the functions above
- **Issues:** https://github.com/TineClaeys/MLMarker/issues, for known problems and for
  reporting behaviour that differs from the documentation
