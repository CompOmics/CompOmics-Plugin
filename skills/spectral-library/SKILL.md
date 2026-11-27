---
name: spectral-library
description: Build a predicted (in silico) spectral library for peptides. Use when the user wants to create or generate a spectral library, for example for DIA analysis, from a peptide list or a protein FASTA file, in MSP, MGF, Spectronaut, BiblioSpec, or DLIB format, or when user mentions a predicted spectral library.
---

# Predicted spectral library

A predicted spectral library needs up to three predictions per peptide. Each comes from a tool
with its own skill, which holds the details for that tool. Read the skill before using the
tool:

| Prediction | Tool | Skill |
|---|---|---|
| Fragment ion intensities | MS²PIP | `ms2pip` |
| Retention time | DeepLC | `deeplc` |
| Ion mobility, for ion mobility instruments only | IM2Deep | `im2deep` |

MS²PIP assembles and writes the library; DeepLC and IM2Deep supply values to it. These notes
were checked with MS²PIP 4.2.0, DeepLC 4.5.0, and IM2Deep 2.0.2.

These spectral libraries can be used in MuMDIA, DIANN, Spectronaut, AlphaDIA. 

## Install

`pip install "ms2pip[rt,im]"` puts all three tools in one virtual environment. The "Install"
sections of the three skills apply: Python 3.11 or newer, the PyTorch download, and the
MS²PIP model files.

## API

A library can be built in two ways:

- **One command:** MS²PIP calls DeepLC and IM2Deep itself. Quick, but the retention times and
  ion mobilities are not calibrated to the user's setup.
- **Step by step:** predict retention time and ion mobility with calibration first, then let
  MS²PIP add the spectra. Choose this when the user has identified peptides from their own
  setup to calibrate on.

Before either, ask the user what is not yet known: the fragmentation method and instrument
(the MS²PIP model), the library format their software needs, and whether they have peptides
with observed retention times and ion mobilities.

### One command

```bash
ms2pip predict-library proteins.fasta --model HCD -f msp -r -i   # from a protein FASTA file
ms2pip predict-batch peptides.tsv --model HCD -f msp -r -i       # from a peptide list
```

Leave out `-i` when the instrument has no ion mobility.

### Step by step

1. Get the peptide list: the user's own, or a digest of the FASTA file.
2. Predict retention times with DeepLC, calibrated (`deeplc` skill).
3. Predict ion mobility with IM2Deep, calibrated, as 1/K0 (`im2deep` skill).
4. Put the values in the `retention_time` and `ion_mobility` columns of the peptide `.tsv`
   and run `ms2pip predict-batch` without `-r` and `-i`. MS²PIP copies them into the library.

The same in Python:

```python
import numpy as np
import deeplc, im2deep, ms2pip
from ms2pip.search_space import ProteomeSearchSpace
from ms2pip.spectrum_output import write_spectra
from psm_utils import PSMList
from psm_utils.io import read_file

# 1. Peptides: digest a FASTA file (or read_file("peptides.tsv") for a peptide list)
search_space = ProteomeSearchSpace(fasta_file="proteins.fasta")
search_space.build()
psm_list = PSMList(psm_list=list(search_space))

# 2. Retention time, calibrated on peptides observed on the user's LC setup
rt = deeplc.predict_and_calibrate(psm_list, psm_list_reference=read_file("rt_reference.tsv"))
psm_list["retention_time"] = np.asarray(rt, dtype=float)

# 3. Ion mobility (1/K0), calibrated on peptides observed on the user's instrument
ccs = im2deep.predict_and_calibrate(psm_list, read_file("im_calibration.tsv"))
psm_list["ion_mobility"] = np.array(
    [im2deep.ccs2im(c, p.peptidoform.theoretical_mz, p.peptidoform.precursor_charge)
     for c, p in zip(ccs, psm_list)], dtype=float)

# 4. Fragment intensities, and write the library
results = ms2pip.predict_batch(psm_list, model="HCD")
write_spectra("library", results, "msp")       # writes library.msp
```

## Input

- **Peptides:** a protein FASTA file, or a tab-separated `.tsv` with the columns `peptidoform`
  (ProForma, with charge) and `spectrum_id`. The digest settings for a FASTA file are in the
  `ms2pip` skill.
- **For calibration:** peptides identified on the user's own setup, with observed retention
  times for DeepLC and observed CCS or ion mobility for IM2Deep.

One thing to check: the three tools do not accept the same peptides. Write modifications by
name, because DeepLC and IM2Deep skip mass shifts that MS²PIP accepts, and keep charges
between 1 and 6 for IM2Deep. The "Input" section of each skill lists what that tool rejects.

## Output

- **Format:** `msp`, `mgf`, `spectronaut`, `bibliospec`, `dlib`, or `tsv`, written by MS²PIP;
  file names are described in the `ms2pip` skill.
- **Retention time unit:** MS²PIP writes the value as it receives it. The MGF and DLIB
  formats label it as seconds and Spectronaut as iRT, so provide it in the unit the user's
  software expects. Calibrated DeepLC predictions are in the unit of the reference.
- **One command:** the retention times are uncalibrated, so they are not on the user's
  gradient. In MS²PIP 4.2.0 the ion mobility field holds the CCS in Å², not 1/K0. Tell the
  user both.
- **Report:** tell the user the model, the number of spectra, how many peptides were skipped,
  and whether retention time and ion mobility were calibrated.

## Citation

Ask users to cite each tool that contributed to the library; the citations are in the three
skills.

## References

- The `ms2pip`, `deeplc`, and `im2deep` skills, for everything specific to one tool.
- **MS²PIP:** https://github.com/compomics/ms2pip and https://ms2pip.readthedocs.io
- **DeepLC:** https://github.com/compomics/DeepLC and https://deeplc.readthedocs.io
- **IM2Deep:** https://github.com/compomics/IM2Deep and https://im2deep.readthedocs.io

Where an installed tool and these notes disagree, the tool is right.
