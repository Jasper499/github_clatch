<div align="center">

# Universal Brain Model

### One foundation model for EEG, MEG, iEEG, fMRI and fNIRS

[![Paper](https://img.shields.io/badge/Paper-PDF-b31b1b?style=flat-square)](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf)
[![Demo](https://img.shields.io/badge/Demo-aidemos.atmeta.com-1f6feb?style=flat-square)](https://aidemos.atmeta.com/universal-brain/)
[![Weights](https://img.shields.io/badge/%F0%9F%A4%97_Weights-Hugging_Face-ffcc4d?style=flat-square)](https://huggingface.co/facebook/universal-brain-base)
[![NeuralBench](https://img.shields.io/badge/Benchmark-NeuralBench-24292f?style=flat-square)](https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo)
[![Tutorials: Open in Colab](https://img.shields.io/badge/Tutorials-Open_in_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)](#tutorials)

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-2ea44f?style=flat-square)](https://github.com/facebookresearch/universal-brain/blob/main/LICENSE)
[![Weights: CC BY-NC 4.0](https://img.shields.io/badge/Weights-CC_BY--NC_4.0-lightgrey?style=flat-square)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json&style=flat-square)](https://github.com/astral-sh/ruff)

<img src="https://raw.githubusercontent.com/facebookresearch/universal-brain/main/assets/hero_paper.webp" alt="Universal Brain Model: one model for EEG, MEG, iEEG, fMRI and fNIRS, ranked first on each device's NeuralBench" width="100%">

<sub>One model for every device: recordings of the human brain from EEG, MEG, iEEG, fMRI and fNIRS (pretraining hours per device) are cut into tokens that one model reads, then adapted to the 74 tasks of NeuralBench, grouped by domain. <b>Benchmark:</b> mean over each device's tasks of each model's score relative to the best model of the task, Universal Brain Model (black) against every other model (colour), and its rank.</sub>

**[Demo](https://aidemos.atmeta.com/universal-brain/)** · **[Paper](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf)** · **[Weights](https://huggingface.co/facebook/universal-brain-base)**

[Tutorials](#tutorials) · [Installation](#installation) · [Quickstart](#embed-brain-recordings) · [NeuralBench](#evaluate-on-neuralbench) · [Pretraining](#pretraining) · [Citation](#citation)

</div>

## Highlights

- **One model, five devices:** EEG, MEG, intracranial EEG, fMRI and fNIRS, each read through its own input layer.
- **Pretrained on 113k hours** of recordings, by reconstructing masked brain signals and predicting the stimuli (text, speech, images, video).
- **First on every device** of [NeuralBench](https://facebookresearch.github.io/neuroai/stable/neuralbench) (74 tasks, 60 models), with a performance that scales with model size and compute.

## Model

| Model | Encoder | # Parameters | # Parameters + Input Proj |
|:--|:--|--:|--:|
| [🤗 universal-brain-xtiny](https://huggingface.co/facebook/universal-brain-xtiny) | 6 layers, width 128 | **1.6M** | 46M |
| [🤗 universal-brain-tiny](https://huggingface.co/facebook/universal-brain-tiny) | 12 layers, width 192 | **5.3M** | 50M |
| [🤗 universal-brain-small](https://huggingface.co/facebook/universal-brain-small) | 12 layers, width 384 | **21M** | 66M |
| [🤗 universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | 12 layers, width 768 | **85M** | 130M |
| universal-brain-large (coming soon) | 24 layers, width 1024 | **308M** | 354M |

> **Note:** the released checkpoints (v0.1) were trained on a subset of the pretraining studies. Updated checkpoints and the large model are coming soon.

## Tutorials

Notebooks that run on a CPU in a few minutes, with Universal Brain Model Tiny:

| Notebook | Task | Data |
|:--|:--|:--|
| [`eeg_meg_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb) | which of 4 stimuli (tones, checkerboards; left, right) from 1 s of MEG, then of EEG | [MNE sample](https://mne.tools/stable/documentation/datasets.html#sample) (1.6 GB) |
| [`ieeg_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/ieeg_decoding.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/ieeg_decoding.ipynb) | the grip force of the left hand, from each second of ECoG | [Merk et al., 2022](https://doi.org/10.7554/eLife.75126), one patient (33 MB) |
| [`fnirs_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fnirs_decoding.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fnirs_decoding.ipynb) | whether each participant is a younger (18-35) or an older (69+) adult, from 30 s of fNIRS, by a model trained on other dyads | [InterGenSynchrony](https://openneuro.org/datasets/ds008192), 31 dyads (170 MB) |
| [`fmri_decoding.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fmri_decoding.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fmri_decoding.ipynb) | whether each image shows an animal, from 4 s of fMRI | [NOD](https://openneuro.org/datasets/ds004496), one participant's 6 runs (560 MB) |
| [`fmri_volumetric.ipynb`](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/fmri_volumetric.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facebookresearch/universal-brain/blob/main/tutorials/fmri_volumetric.ipynb) | child or adult, from the first seconds of fMRI volumes in MNI space, projected onto fs_LR with Connectome Workbench | [nilearn's development dataset](https://nilearn.github.io/stable/modules/generated/nilearn.datasets.fetch_development_fmri.html), 66 participants (400 MB) |

## Installation

```bash
pip install universal-brain
```

Python 3.12 or later; this installs the [neuroai](https://github.com/facebookresearch/neuroai) packages 0.5.0, and the weights download from the [Hugging Face Hub](https://huggingface.co/facebook/universal-brain-base) on first use, with no login.
To change the code: `pip install -e ".[dev]"` in a clone, then `pytest universal_brain`.

## Embed brain recordings

```python
import mne
import torch

from universal_brain import load_encoder, load_processor

path = mne.datasets.sample.data_path() / "MEG" / "sample" / "sample_audvis_raw.fif"
processor = load_processor("base", device="eeg")
encoder = load_encoder("base", device="eeg")

inputs = processor(path, starts=[0, 8, 16], duration=8)  # three 8-s windows
with torch.no_grad():
    tokens = encoder(**inputs)  # (3 windows, 60 channels x 16 patches, 768)
embedding = tokens.mean(dim=1)  # one vector per window, e.g. for a linear probe
```

`device` is `"eeg"`, `"meg"`, `"ieeg"`, `"fnirs"` or `"fmri"`, and the model a released size, `"xtiny"`, `"tiny"`, `"small"` or `"base"` (`revision=` pins a Hub revision), or the path of a local checkpoint: a downloaded release or one of your pretraining runs.

<details>
<summary><b>Expected inputs</b>: to pass tensors without <code>load_processor</code></summary>

<br>

`x` (windows, channels, samples) and, except for fMRI, `channel_positions`; for iEEG and fNIRS, regions and types, where known, go in `channel_regions` and `channel_types`.

| Device | Sampling | Filters | Scaling | Window | One token | Channel description |
|:--|:--|:--|:--|:--|:--|:--|
| EEG | 200 Hz | band-pass 0.1–75 Hz, notch 50 and 60 Hz | robust scaling per channel, clipped at ±20 | 8 s | 0.5 s of a channel | 3D position in MNI305, metres |
| MEG (magnetometers, gradiometers) | 200 Hz | as EEG | as EEG | 8 s | 0.5 s of a sensor | MNI305 position (3), direction (3), one-hot magnetometer / gradiometer (2) |
| iEEG (sEEG, ECoG, DBS) | 500 Hz | band-pass 0.1–200 Hz, notch 50 and 60 Hz | as EEG | 8 s | 0.5 s of a contact | 3D position in the head frame, metres × 4.348; region and type optional |
| fMRI | 1 Hz | detrended | z-scored per grayordinate | 16 s, from 5 s after the stimulus window | 2 s of a Glasser parcel (or subcortical structure) | the 91k fs_LR CIFTI grayordinates, in standard order |
| fNIRS (each pair's HbO and HbR as consecutive channels) | 5 Hz | band-pass 0.01–0.5 Hz | robust scaling, clipped at ±5 | 16 s, from 5 s after the stimulus window | 2 s of a source–detector pair | MNI305 position of the pair's midpoint, metres; region and type optional; pairs closer than 15 mm dropped |
| Stimulus | 20 Hz | – | – | the brain window's | 50 ms | 5,120 features: Llama-3.2-3B (3,072), w2v-BERT 2.0 (1,024), DINOv2-large (1,024) |

</details>

## Evaluate on NeuralBench

```bash
pip install neuralbench
neuralbench eeg lite -m universal_brain_eeg -w frozen_no-agg_attentive lpft_no-agg_attentive
```

`--checkpoint hf://facebook/universal-brain-small` selects another size.

## Pretraining

The configs in [`universal_brain/configs/`](https://github.com/facebookresearch/universal-brain/tree/main/universal_brain/configs) list the datasets of the released checkpoints, and [`universal_brain/launch.py`](https://github.com/facebookresearch/universal-brain/blob/main/universal_brain/launch.py) runs them on Slurm:

```bash
python -m universal_brain.launch --devices eeg meg --size base --print  # show the config
python -m universal_brain.launch --grid scaling  # the released sizes
```

A dataset whose study class is not installed is skipped (the public ones come with [NeuralFetch](https://github.com/facebookresearch/neuroai/tree/main/neuralfetch-repo)), and NeuralBench's test data are held out of pretraining.

<details>
<summary><b>Settings</b>: folders, Slurm and W&B</summary>

<br>

Folders and Slurm placement come from environment variables
([`universal_brain/config_utils.py`](https://github.com/facebookresearch/universal-brain/blob/main/universal_brain/config_utils.py)):

| Variable | Default | Use |
|:--|:--|:--|
| `NEURALSET_STUDY_FOLDER` | `~/studies` | the datasets, one folder per study |
| `UNIVERSAL_BRAIN_DIR` | `~/universal-brain` | caches (`CACHE_DIR`: `cache/`) and runs (`SAVE_DIR`: `results/`) |
| `NEURALSET_PRESETS_CACHE_FOLDER` | NeuralSet's | the features of the preset extractors |
| `SLURM_PARTITION`, `SLURM_QOS`, `SLURM_ACCOUNT`, `SLURM_CONSTRAINT` | Slurm's | training jobs |
| `EXTRACTOR_PARTITION`, `EXTRACTOR_QOS` | the training jobs' | GPU feature extraction (stimulus features) |
| `CPU_PARTITION`, `CPU_QOS` | Slurm's | CPU jobs (brain signals, study timelines, NeuralBench launchers) |
| `WANDB_HOST`, `WANDB_ENTITY` | W&B's | logging |

</details>

## Citation

If you use Universal Brain Model, its code or its weights, please cite:

```bibtex
@misc{banville2026universal,
  title  = {{Universal Brain Model}: A unified architecture to scale with human brain activity},
  author = {Banville, Hubert and d'Ascoli, St{\'e}phane and Dahan, Simon and
            Gadonneix, Julien and Aristimunha, Bruno and Benchetrit, Yohann and
            Guetschel, Pierre and Rapin, J{\'e}r{\'e}my and Careil, Marl{\`e}ne and
            L{\'e}vy, Jarod and Panchavati, Saarang and Ratouchniak, Antoine and
            Evanson, Linnea and Zhang, Mingfang (Lucy) and Cascardi, Elisa and Begany, Katelyn and
            Brooks, Teon and Raugel, Josephine and Houhamdi, Sophia and Bel, Corentin and
            Santos Revilla, Andrea and Rommel, C{\'e}dric and Kowshik, Bhargav and
            Cobos {\'A}lvarez, Juan and Trinh Manh, Cuong and Nguyen, Quoc Duc and
            Bonnaire, Julie and Bourdillon, Pierre and Pallier, Christophe and
            Moreau, Thomas and Delorme, Arnaud and King, Jean-R{\'e}mi},
  year   = {2026},
  url    = {https://aidemos.atmeta.com/universal-brain/}
}
```

## License

Code: [MIT](https://github.com/facebookresearch/universal-brain/blob/main/LICENSE). Weights: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial use).
