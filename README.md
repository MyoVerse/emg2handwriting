# emg2handwriting

Handwriting and wrist-angle decoding from wrist sEMG using covariance matrices as input features.

This repository is a fork of Meta's [generic-neuromotor-interface](https://github.com/facebookresearch/generic-neuromotor-interface) ([paper](https://www.nature.com/articles/s41586-025-09255-w)). It makes two points:

1. **Covariance features are enough.** The multivariate power frequency (MPF) features of the original handwriting and wrist models are replaced with simple second-order statistics: covariance matrix of raw EMG. For handwriting, the character error rate is unchanged (29.22% vs 30.07% on test), and the model needs 50% fewer FLOPs (6x fewer flops for feature extraction). For wrist, the error in angular velocity is unchanged (11.09 vs 11.23 deg/s on test) with slightly fewer parameters.
2. **EMG carries the same information in different spectra.** A discrete-gestures model trained on any single one of the six MPF frequency bands gets close to the full-band model.

## Handwriting: covariance instead of MPF

Character error rate (%) on the public split (80 train, 10 validation, 10 test participants), greedy decoding:

| Features | Val CER | Test CER |
|---|---|---|
| MPF (released checkpoint) | 42.57 | 30.07 |
| Covariance (this repository) | 41.76 | **29.22** ( parity with 50% reduction in FLOPs)|

## Wrist: covariance instead of MPF

Mean absolute error of wrist angular velocity (deg/s) on the public split; lower is better.

| Features | Parameters | Val MAE | Test MAE |
|---|---|---|---|
| MPF (released checkpoint) | 4,400,129 | 12.40 | 11.23 |
| Covariance (this repository) | 4,211,329 | 12.48 | **11.09** |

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

- **Handwriting and discrete gestures:** the handwriting covariance model and the six single-band models are attached to the [v0.1-checkpoints release](https://github.com/MyoVerse/emg2handwriting/releases/tag/v0.1-checkpoints).
- **Wrist:** the wrist covariance model is attached to the [v0.2-wrist release](https://github.com/MyoVerse/emg2handwriting/releases/tag/v0.2-wrist).

## Usage

Setup and data download are the same as in the [original repository](https://github.com/facebookresearch/generic-neuromotor-interface#setup). Set `data_location` in the configs to your data directory.

```bash
conda env create -f environment.yml
conda activate neuromotor
pip install -e .

# Handwriting with covariance features
python -m generic_neuromotor_interface.train --config-name=handwriting_covariance

# Wrist with covariance features
python -m generic_neuromotor_interface.train --config-name=wrist_covariance

# Discrete gestures on a single band
python -m generic_neuromotor_interface.train --config-name=discrete_gestures band='[100,225]'
```

### Evaluate a released checkpoint

To skip training and only evaluate a checkpoint on the validation and test splits, download it from the releases and pass it as `checkpoint`:

```bash
REL=https://github.com/MyoVerse/emg2handwriting/releases/download

# Handwriting with covariance features
wget $REL/v0.1-checkpoints/covariance.pt
python -m generic_neuromotor_interface.train --config-name=handwriting_covariance checkpoint=covariance.pt

# Wrist with covariance features
wget $REL/v0.2-wrist/wrist_covariance.pt
python -m generic_neuromotor_interface.train --config-name=wrist_covariance checkpoint=wrist_covariance.pt

# Discrete gestures on a single band (the band must match the checkpoint)
wget $REL/v0.1-checkpoints/band_100_225.pt
python -m generic_neuromotor_interface.train --config-name=discrete_gestures band='[100,225]' checkpoint=band_100_225.pt
```

## License and citation
If you use this code, please cite the blog post describing this work:

```@misc{gowda2026emg2qwerty,
 author = {Gowda, Harsha},
 title = {sEMG Spectral Band Powers Are Redundant},
 howpublished = {\url{https://harshavardhanatg.github.io/blog/semg-band-powers.html}},
 year = {2026}
}
```
and the dataset and baselines:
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
