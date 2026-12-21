# emg2handwriting

Handwriting decoding from wrist sEMG using covariance matrices as input features.

This repository is a fork of Meta's [generic-neuromotor-interface](https://github.com/facebookresearch/generic-neuromotor-interface) ([paper](https://www.nature.com/articles/s41586-025-09255-w)). It makes two points:

1. **Covariance features are enough.** The multivariate power frequency (MPF) features of the original handwriting model are replaced with simple second-order statistics: one channel covariance matrix per 64-sample window of raw EMG. The character error rate is unchanged, and feature extraction needs more than 50% fewer FLOPs.
2. **EMG carries the same information in different spectra.** A discrete-gestures model trained on any single one of the six MPF frequency bands gets close to the full-band model.

## Handwriting: covariance instead of MPF

MPF features compute a short-time Fourier transform, a cross-spectral density matrix in each of six frequency bands, and a matrix logarithm of each. The covariance model skips the Fourier transform and the bands: it takes the covariance of the 16 channels over 64 samples, every 10 samples, followed by a matrix logarithm. The rest of the network is the original conformer.

Character error rate (%) on the public split (80 train, 10 validation, 10 test participants), greedy decoding:

| Features | Val CER | Test CER |
|---|---|---|
| MPF (released checkpoint) | 42.57 | 30.07 |
| Covariance (this repository) | 41.76 | **29.22** |

## Discrete gestures: one band at a time

The original discrete-gestures network and training recipe, with the EMG filtered to a single band (causal 4th-order Butterworth). Test CLER is the mean over the 10 test participants; lower is better.

| Band | Val accuracy | Test CLER |
|---|---|---|
| Full band (released checkpoint) | 0.4742 | 0.1819 |
| 0–50 Hz | 0.4219 | 0.2210 |
| 30–100 Hz | 0.4486 | 0.1964 |
| 100–225 Hz | 0.4723 | **0.1739** |
| 225–375 Hz | 0.4423 | 0.1853 |
| 375–700 Hz | 0.4475 | 0.2140 |
| 700–1000 Hz | 0.3769 | 0.2658 |

## Checkpoints

The handwriting covariance model and the six single-band models are attached to the [v0.1-checkpoints release](https://github.com/MyoVerse/emg2handwriting/releases/tag/v0.1-checkpoints).

## Usage

Setup and data download are the same as in the [original repository](https://github.com/facebookresearch/generic-neuromotor-interface#setup). Set `data_location` in the configs to your data directory.

```bash
conda env create -f environment.yml
conda activate neuromotor
pip install -e .

# Handwriting with covariance features
python -m generic_neuromotor_interface.train --config-name=handwriting_covariance

# Discrete gestures on a single band
python -m generic_neuromotor_interface.train --config-name=discrete_gestures band='[100,225]'
```

## License and citation

The code and the dataset are CC-BY-NC-4.0 licensed, as found in the LICENSE file. The original code and dataset are © Meta Platforms, Inc.

```
@article{generic_neuromotor_interface_2025,
  title = {A generic non-invasive neuromotor interface for human-computer interaction},
  author = {Kaifosh, Patrick and Reardon, Thomas R. and CTRL-labs at Reality Labs},
  journal = {Nature},
  year = {2025},
  doi = {10.1038/s41586-025-09255-w},
  issn = {1476-4687},
  url = {https://www.nature.com/articles/s41586-025-09255-w},
}
```
