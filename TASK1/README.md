# Task 1 - Egg Segmentation using SAM 2.1

## 1. Overview

This package contains the saved Task 1 egg-segmentation outputs
generated using the pretrained Segment Anything Model 2.1
Hiera Large checkpoint.

The model was used for automatic mask generation. It was not
fine-tuned on the project dataset.

## 2. Package structure

- 01_code_and_configuration/
  - sam2.1_hiera_l.yaml

- 02_results/
  - development/
  - evaluation/
  - batch_summary.csv

- 03_model/
  - sam2.1_hiera_large.pt
  - model_info.json
  - checkpoint_sha256.txt

- 04_documentation/
  - experiment_summary.json
  - output_counts.json
  - output_manifest.csv
  - packaging_environment.txt
  - limitations.md

## 3. Result contents

Each processed image folder may contain:

- overlay.png
- combined_mask.png
- metadata.json
- egg_instance_*.png

The metadata files contain image dimensions, proposal counts,
filtered candidate counts, inference time, and candidate-level
measurements and scores.

## 4. Model configuration

The included YAML file is the SAM 2.1 Hiera Large model
configuration recovered from the project checkpoint directory.

The model checkpoint is provided separately in 03_model/.

## 5. Important interpretation

The generated masks are automatic segmentation outputs or
pseudo-labels. They must not be described as manually verified
ground-truth annotations unless independently reviewed.

SAM proposal scores are model-generated scores. They are not
equivalent to segmentation accuracy, Dice, or IoU against
ground-truth masks.

## 6. Reproducibility

The original inference source script was not found in the
inspected project files. Therefore, this package includes the
recovered model configuration and experiment outputs, but does
not claim to contain the original inference implementation.

The saved outputs are preserved from task1_sam/recovery_v1.
No segmentation inference was rerun during packaging.
