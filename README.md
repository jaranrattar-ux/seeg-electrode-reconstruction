# 3D Reconstruction of SEEG Electrodes from Post-Implantation MRI

**Jaranrat Toranonboonsong | 6993508 | M.D.–M.Eng.**  
Deep Learning Final Project

## Overview

This project investigates the localization of stereoelectroencephalography (SEEG) contacts from post-implantation T1-weighted MRI. Identifying contact positions in anatomical space is important for interpreting intracranial EEG recordings and comparing connectivity across brain regions.

A small 3D U-Net is trained to detect electrode shaft artifacts and compared with a conventional dark-line baseline. Both methods use the same geometric reconstruction procedure to estimate contact positions along the detected shafts.

## Methodology

```mermaid
flowchart TD
    A[Post-implantation T1 MRI] --> B[Resampling and intensity normalization]
    B --> C[3D U-Net]
    B --> D[Dark-line baseline]
    C --> E[Voxel-wise shaft scores]
    D --> F[Local contrast scores]
    E --> G[Thresholding and shaft tracking]
    F --> G
    G --> H[Line fitting and contact localization]
    H --> I[One-to-one matching with reference contacts]
```

### Data preparation

| Dataset | Role | Reference contacts | Documented shafts |
| --- | --- | ---: | ---: |
| UCI29 | Training and threshold selection | 56 | 7 |
| Grenoble | Evaluation on a separate patient | 124 | 15 |

MRI volumes are resampled to a 1 mm isotropic grid and intensity-normalized. The UCI29 training mask is generated from CT-derived contact coordinates by interpolating along each shaft, refining the centerline toward nearby dark MRI voxels, and applying binary dilation.

### 3D U-Net and training

The model uses 3D convolutional layers, ReLU activation, one downsampling level, nearest-neighbor upsampling, and a skip connection between the encoder and decoder. It produces one logit per voxel; sigmoid converts logits into shaft scores.

| Training setting | Value |
| --- | --- |
| Patch size | 32 × 32 × 32 voxels |
| Encoder / bottleneck channels | 6 / 12 |
| Batch size | 6 patches |
| Optimization steps | 200 |
| Optimizer | Adam |
| Learning rate | 0.002 |
| Loss | Weighted binary cross-entropy (positive weight = 12) + soft Dice loss |
| Random seed | 29 |

Patch sampling emphasizes shaft regions, with a hard example when available and a randomly sampled patch in each batch. Random flips and intensity scaling are used for augmentation. Thresholds for both methods are selected separately on the UCI29 training mask. The selected U-Net cutoff is 0.90.

### Dark-line baseline and reconstruction

The baseline detects hypointense structures by comparing voxel intensity with surrounding voxels. For both methods, local score maxima are linked across cross-sections and filtered according to length, continuity, orientation and straightness. Singular value decomposition (SVD) estimates shaft direction, and contacts are placed along the reconstructed line using the specified spacing (3.5 mm for Grenoble).

## Installation and usage

The implementation is contained in a single Jupyter notebook. No separate training or inference scripts are required.

Install the dependencies in a Python environment (Python 3.10 or 3.11 is a suggested starting point):

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Download the required input files from the original dataset providers:

- **UCI29:** [Zenodo dataset](https://doi.org/10.5281/zenodo.1201560) and [FieldTrip tutorial](https://www.fieldtriptoolbox.org/tutorial/intracranial/human_ecog/)
- **Grenoble:** [Brainstorm DatasetEpileptogenicity tutorial](https://neuroimage.usc.edu/brainstorm/DatasetEpileptogenicity)

Place the following files next to the notebook or in a local `data/` directory. For Grenoble, either the `.nii` or `.nii.gz` version of the MRI is supported.

```text
SEEG_3D_UNet.ipynb
data/
  SubjectUCI29_postimpl_MR_acpc_f.nii
  SubjectUCI29_elec_acpc_f.mat
  sub-01_ses-postimp_T1w.nii
  sub-01_ses-postimp_space-ScanRAS_electrodes.tsv
```

The notebook expects physical coordinates in millimeters and checks the UCI29 coordinate system and Grenoble reference count. Raw MRI and electrode coordinate files are not distributed in this repository; obtain them from their original sources and follow the applicable data-use terms.

Open [`SEEG_3D_UNet.ipynb`](SEEG_3D_UNet.ipynb) in Jupyter and select **Run All** to train the model and reproduce the evaluation. The notebook also includes the saved outputs from the reported run, which can be viewed without rerunning training.

The trained weights and reconstruction settings are saved locally as `seeg_outputs/uci29_presentation.pt`. For the optional local interactive viewer, install Gradio (`python -m pip install gradio`) and set `OPEN_DEMO = True` in the last cell.

## Results

### Training loss

The training loss decreased from 1.808 to 0.523 over 200 optimization steps.

![Training loss over 200 optimization steps](figures/training_loss.png)

### Evaluation on Grenoble

Predicted and reference contacts are matched one-to-one within a maximum Euclidean distance of 2.5 mm. Recall is calculated using the number of documented reference contacts.

| Metric | 3D U-Net | Dark-line baseline |
| --- | ---: | ---: |
| Known contacts | 124 | 124 |
| Matched contacts | 69 | 85 |
| Missed known contacts | 55 | 39 |
| Recall (%) | 55.65 | 68.55 |
| Unmatched predictions | 35 | 46 |
| Mean matched localization error (mm) | 1.01 | 1.07 |

The dark-line baseline achieved higher recall in this case. The U-Net had a slightly lower mean error among matched contacts, although the two methods matched different groups of contacts. This does not establish superior overall localization accuracy for the U-Net.

### Contact visualization

![Predicted and reference SEEG contacts in MRI planes and 3D](figures/contact_localization.png)

Red markers indicate U-Net predictions, and blue crosses indicate documented reference contacts.

## Limitations

- Training and evaluation each involved only one patient, limiting conclusions about generalizability.
- The coordinate-derived training mask may not perfectly represent electrode susceptibility artifacts on MRI.
- Both detection thresholds were selected using the training case, rather than an independent validation set.
- The shared reconstruction procedure assumes sufficiently straight trajectories and a dominant tracking direction, which may limit detection of differently oriented shafts.
- Reference annotations may be incomplete; unmatched predictions cannot automatically be classified as false positives.

## Future work

The next step is to evaluate the pretrained nnU-Net provided in MAP18 by Prof. Hans-Jürgen Huppertz. MAP18 runs in a MATLAB/SPM12 workflow and performs electrode artifact segmentation and geometric reconstruction using electrode specifications. MRIcroGL is used for visualization and inspection. The planned evaluation will use the same reference contacts and matching criterion; MAP18 has not yet been evaluated in this project.

For the thesis, verified SEEG contact locations will support anatomical mapping and comparisons of connectivity estimates from simultaneous low-density scalp EEG and SEEG recordings in corresponding brain regions.

## References and acknowledgements

- Stolk et al. [Subject UCI29 dataset](https://doi.org/10.5281/zenodo.1201560).
- FieldTrip. [Human intracranial electrophysiology tutorial](https://www.fieldtriptoolbox.org/tutorial/intracranial/human_ecog/).
- Brainstorm. [Grenoble SEEG tutorial dataset](https://neuroimage.usc.edu/brainstorm/DatasetEpileptogenicity).
- Hans-Jürgen Huppertz. *Recipes for SPM12 & MAP18* (2026), Chapter 13, pp. 42–48. MAP18 method and example reconstructions in the notebook are credited to this documentation.

This repository is intended for academic project assessment. The code is a research prototype, not a clinically validated localization tool.
