# Classical Computer Vision Segmentation
## Task 2 and Task 3 — Final Report

### 1. Objective

Develop a classical computer vision approach to segment egg regions
from images and evaluate its behaviour on a held-out evaluation split.

### 2. Dataset and split

- Total dataset images: 110
- Development split: 86 images
- Evaluation split: 22 images
- Split manifest: `Task2_OpenCV/split_manifest.csv`

The split manifest is retained to make the experiments reproducible.

### 3. Methodology

The selected E4 Original method uses classical image processing:

1. Convert the RGB image into LAB colour space.
2. Calculate chroma using the LAB a and b channels.
3. Estimate local texture using grayscale local variation.
4. Apply percentile-based thresholds to chroma, texture and lightness.
5. Generate a binary foreground segmentation mask.

The method does not require a trained neural network.

### 4. Experiment comparison

Several variations were evaluated:

- E4 Original: baseline LAB and texture thresholding.
- E4.2 Median: median filtering comparison.
- E4.2 Opening: morphological opening comparison.
- E4.3-A: lower chroma threshold.
- E4.3-B: higher chroma threshold.
- E4.3-C: higher texture threshold.
- E4.3-D: lower lightness threshold.

The filtering variants did not show a clear improvement over the
baseline in the comparison subset.

### 5. Selected method

E4 Original was retained as the primary segmentation method based
on the visual comparison and the user's preferred output.

E4.3-A was retained as a comparison method.

### 6. Evaluation results

Both E4 Original and E4.3-A generated predictions for all 22
evaluation images.

| Result | E4 Original | E4.3-A |
|---|---:|---:|
| Images processed | 22 | 22 |
| Mean foreground coverage | 29.63% | 25.67% |
| Standard deviation | 5.12% | 6.04% |
| Median foreground coverage | 29.36% | 24.38% |

Foreground coverage represents the proportion of pixels classified
as foreground. It is not a segmentation accuracy metric.

### 7. Visual comparison and failure analysis

A visual comparison was generated for all 22 evaluation images.

Each comparison includes:
- Original image
- E4 Original segmentation mask
- E4.3-A segmentation mask
- E4.3-A overlay
- Method disagreement

The eight highest-disagreement cases were identified for inspection.

Visualization directory:

`Task2_OpenCV/eval/final_visualizations`

### 8. Quantitative evaluation limitation

Complete pixel-level ground-truth segmentation masks were not
available for the evaluation dataset.

Therefore, IoU, Dice, precision and recall could not be calculated
reliably. Foreground coverage and method disagreement are reported
as descriptive measurements, not substitutes for these metrics.

### 9. Conclusion

The classical segmentation pipeline was implemented and tested.
Multiple filtering and threshold variations were compared.

E4 Original was selected as the final primary method based on
qualitative visual assessment. E4.3-A was retained as a comparison
variant.

The evaluation predictions and visual comparison outputs were
saved for reproducibility and further inspection.