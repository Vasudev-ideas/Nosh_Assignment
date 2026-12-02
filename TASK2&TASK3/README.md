# Task 2 and Task 3 — Classical CV Segmentation

## Selected method
E4 Original — primary method.

## Comparison method
E4.3-A — alternative threshold configuration.

## Dataset split
- Development: 86 images
- Evaluation: 22 images
- Total processed: 108 images

The two unlabeled images were excluded from this split.

## Folder contents
- development/: development prediction masks
- evaluation/: evaluation masks and visual comparisons
- experiments/: experiment logs and comparison CSV files
- split_manifest.csv: development/evaluation assignment
- Task2_Task3_Final_Report.md: methodology and results

## Evaluation limitation
Complete reference segmentation masks were unavailable.
Therefore, IoU, Dice, precision and recall are not reported.
Foreground coverage is descriptive only.

## Reproducibility
The split manifest and experiment CSV files are included.
The source notebook/code must be submitted separately if required.