# Egg Segmentation and Video Tracking
### Deep Learning Segmentation, Classical Computer Vision, Evaluation and Video Tracking

## 1. Project Overview

This project focuses on developing and evaluating computer vision techniques for egg segmentation, image analysis, and video-based object tracking.

It combines deep learning-based segmentation, classical image-processing techniques, comparative evaluation, visual failure analysis, and temporal object tracking to create a comprehensive egg-analysis workflow.

The project is organized into four tasks:

| Task | Title | Main objective |
|---|---|---|
| Task 1 | Deep Learning-Based Egg Image Segmentation | Generate egg segmentation masks using the SAM 2.1 model |
| Task 2 | Classical Computer Vision Segmentation Method Development | Develop a traditional image-processing segmentation algorithm |
| Task 3 | Evaluation, Comparison and Failure Analysis | Evaluate and compare classical segmentation configurations |
| Task 4 | Egg Video Tracking | Detect and track eggs across video frames |

The project explores two different approaches to image segmentation:

1. **Deep learning-based segmentation:** Uses the SAM 2.1 Hiera Large checkpoint to generate segmentation proposals and extract egg regions.
2. **Classical computer vision segmentation:** Uses LAB colour-space information, chroma, local texture, and percentile-based thresholding without requiring a trained segmentation model.

The project also extends image analysis into video by detecting eggs in individual frames, associating observations across frames, assigning tracking IDs, and exporting structured tracking information.

The overall objective is to develop a reproducible computer vision workflow that generates visual outputs, structured metadata, experiment records, and quantitative analysis.

---

## 2. Overall Project Objectives

- Develop automated egg segmentation workflows using deep learning and classical image processing.
- Identify egg regions in individual images.
- Generate individual instance masks and combined segmentation masks.
- Extract candidate properties such as area, bounding boxes, aspect ratio, and selection scores.
- Experiment with LAB colour-space transformations and local texture information.
- Investigate the effects of different threshold configurations and filtering operations.
- Compare segmentation outputs across multiple experiments.
- Evaluate segmentation consistency on held-out evaluation images.
- Identify potential segmentation failure patterns through visual inspection.
- Detect and track eggs across video frames.
- Maintain object identities through tracking IDs.
- Visualize object locations, centroids, bounding boxes, and motion trails.
- Export structured CSV files for quantitative analysis.
- Maintain experiment logs, split manifests, model information, and output manifests.
- Validate the completeness and integrity of the final deliverables.

---

# 3. Project Workflow

The project consists of four complementary tasks.

```text
                  EGG COMPUTER VISION PROJECT
                              |
          +-------------------+-------------------+
          |                   |                   |
        TASK 1              TASK 2              TASK 4
          |                   |                   |
   Deep Learning       Classical CV          Video-Based
    Segmentation       Segmentation            Tracking
          |                   |                   |
      SAM 2.1          LAB Colour Space      Video Input
          |                   |                   |
   Segmentation       Chroma Calculation    Frame Extraction
     Proposals               |                   |
          |             Local Texture       Skin-Filtered
   Candidate Filtering       |               Egg Detection
          |             Percentile                |
   Instance Masks        Thresholding          EggTracker
          |                   |                   |
   Combined Masks       Binary Masks         Track Association
          |                   |                   |
     Overlays             Experiment              |
          |               Comparison        Bounding Boxes
          |                   |              and Centroids
          |                 TASK 3                  |
          |                   |              Annotated Video
          |             Evaluation                   |
          |                   |              Tracking CSVs
          |             Coverage Analysis            |
          |                   |                      |
          |             Disagreement Analysis        |
          |                   |                      |
          +-------------------+----------------------+
                              |
                      PROJECT DELIVERABLES
                              |
               Visual Outputs + CSV + Metadata
                 + Models + Experiment Records
```

---

# 4. Task 1 – Deep Learning-Based Egg Image Segmentation

## 4.1 Objective

Task 1 focuses on generating segmentation masks for egg regions in individual images using a deep learning-based segmentation approach.

The workflow uses the SAM 2.1 Hiera Large model checkpoint to generate segmentation proposals. The proposals are processed using candidate filtering and selection logic to identify relevant egg regions.

The final outputs include individual instance masks, combined segmentation masks, annotated overlays, and per-image metadata.

## 4.2 Model Information

The segmentation checkpoint used in the reported release package is:

```text
sam2.1_hiera_large.pt
```

The checkpoint is approximately 0.898 GB.

The model is used to generate segmentation proposals that are subsequently processed by the implemented candidate-selection pipeline.

The workflow does not treat every generated proposal as a final egg segmentation. Candidate filtering and selection are applied before the final outputs are saved.

## 4.3 Processing Workflow

1. Load the input image.
2. Read the image dimensions and prepare the image for inference.
3. Generate segmentation proposals using the SAM 2.1 checkpoint.
4. Apply the implemented candidate filtering and selection logic.
5. Extract properties from the selected candidates.
6. Generate individual instance masks.
7. Combine the selected masks into a single binary mask.
8. Draw segmentation contours and egg labels on the original image.
9. Save the overlay image.
10. Store per-image processing information in JSON metadata.
11. Aggregate processing information into a batch summary.
12. Validate output counts and checkpoint integrity.

## 4.4 Candidate Properties

The segmentation implementation records the following candidate information:

| Property | Description |
|---|---|
| `instance_id` | Candidate identifier within the image |
| `area` | Area of the candidate segmentation mask |
| `bbox` | Bounding-box coordinates |
| `aspect_ratio` | Ratio describing candidate geometry |
| `fill_ratio` | Measure of the filled mask region |
| `brightness` | Candidate brightness measurement |
| `predicted_iou` | Model-provided predicted IoU |
| `stability` | Candidate mask stability value |
| `selection_score` | Candidate selection score |

The per-image metadata also includes:

- Dataset partition.
- Input filename.
- Processing status.
- Image width and height.
- Number of SAM proposals.
- Number of filtered candidates.
- Inference time.
- Candidate metadata.
- Error information, when applicable.

## 4.5 Generated Outputs

### Individual instance masks

Each selected egg candidate is saved as a separate binary mask.

Example:

```text
egg_instance_1.png
egg_instance_2.png
egg_instance_3.png
```

These masks allow individual segmentation regions to be examined independently.

### Combined segmentation mask

All selected candidate masks are combined into a single binary image.

```text
combined_mask.png
```

The combined mask represents the union of the selected candidate regions.

### Segmentation overlay

The original image is annotated with segmentation contours and candidate labels.

```text
overlay.png
```

The implementation uses contour drawing and labels such as `Egg 1`, `Egg 2`, and so on.

### Per-image metadata

A JSON file is saved for every processed image. It records the processing status, image dimensions, proposal count, candidate count, inference time, and candidate properties.

## 4.6 Dataset Processing Results

The reported Task 1 release package contains:

| Dataset split | Images processed |
|---|---:|
| Development | 88 |
| Evaluation | 22 |
| **Total** | **110** |

### Output validation

| Validation item | Expected/reported result |
|---|---:|
| Development image folders | 88 |
| Development overlays | 88 |
| Development combined masks | 88 |
| Development metadata files | 88 |
| Evaluation image folders | 22 |
| Evaluation overlays | 22 |
| Evaluation combined masks | 22 |
| Evaluation metadata files | 22 |
| Total image records | 110 |
| Processing status | 110 completed |
| Checkpoint size | Approximately 0.898 GB |
| Checkpoint checksum | Match |
| ZIP archive integrity | PASS |

These checks confirm the reported completeness and integrity of the release package. They do not independently establish segmentation accuracy.

---

# 5. Task 2 – Classical Computer Vision Segmentation Method Development

## 5.1 Objective

Task 2 focuses on developing a classical computer vision-based segmentation algorithm for identifying egg regions in images.

Unlike the deep learning-based segmentation workflow in Task 1, this method uses traditional image-processing operations rather than relying on a trained deep learning segmentation model.

The implementation uses OpenCV and NumPy-based operations.

The method examines multiple image characteristics:

1. Colour information.
2. Local image texture.
3. Pixel lightness.
4. Image-dependent percentile thresholds.

The final selected method is **E4 Original**, with **E4.3-A** retained as an alternative comparison configuration.

## 5.2 Dataset Description

The classical segmentation dataset contains 110 RGB images with a resolution of 640 × 640 pixels.

The original dataset organization is:

| Dataset directory | Image count |
|---|---:|
| Train/Egg | 75 |
| Valid/Egg | 22 |
| Test/Egg | 11 |
| Train/Unlabeled | 2 |
| **Total** | **110** |

The two unlabeled images were excluded from the development and evaluation split.

Therefore, 108 images were used in the classical segmentation workflow.

## 5.3 Development and Evaluation Split

The dataset was organized into two subsets:

| Split | Number of images | Approximate proportion |
|---|---:|---:|
| Development | 86 | 79.6% |
| Evaluation | 22 | 20.4% |
| **Total** | **108** | **100%** |

A fixed split manifest is maintained:

```text
split_manifest.csv
```

The manifest records the assigned split for each image and acts as the source of truth for subsequent experiments.

The development set was used for method development, parameter exploration, and experiment comparison.

The evaluation set was retained for final comparison of the selected configurations.

## 5.4 Classical Segmentation Methodology

### E4 Original – Primary Method

The E4 Original method combines LAB colour-space information with local texture measurements.

Rather than relying on a single intensity threshold, it examines multiple characteristics of each pixel to generate a foreground mask.

The main processing stages are:

1. Load the input image.
2. Convert the image into LAB colour space.
3. Calculate chroma information.
4. Estimate local grayscale texture.
5. Calculate percentile-based thresholds.
6. Apply combined threshold conditions.
7. Generate the binary segmentation mask.

### 5.4.1 LAB Colour-Space Transformation

The input RGB image is converted into LAB colour space.

LAB consists of three channels:

- **L:** Lightness.
- **A:** Green-to-red colour information.
- **B:** Blue-to-yellow colour information.

Separating lightness from colour information allows the algorithm to examine chromatic characteristics without depending exclusively on RGB intensity values.

### 5.4.2 Chroma Calculation

Chroma is calculated using the A and B channels:

```python
chroma = sqrt((A - 128)^2 + (B - 128)^2)
```

This measures the distance from the neutral chromatic centre.

Lower chroma values indicate pixels closer to the neutral colour region, while higher values indicate stronger chromatic information.

The E4 Original configuration uses the 45th percentile of the chroma distribution as its threshold.

### 5.4.3 Local Texture Estimation

Local texture is estimated from grayscale image information.

The implementation uses a 9 × 9 neighbourhood to calculate local variation.

A local standard-deviation-style measurement is obtained using the local mean and squared mean:

```python
texture = sqrt(max(mean_squared - mean^2, 0))
```

This helps distinguish relatively smooth regions from areas containing stronger local intensity variations.

The E4 Original configuration uses the 65th percentile of the texture distribution.

### 5.4.4 Lightness Thresholding

The LAB lightness channel is also considered.

The lightness threshold is calculated using the 15th percentile.

This condition helps exclude pixels that fall below the selected lower lightness threshold.

### 5.4.5 Final E4 Original Segmentation Conditions

The final foreground mask combines three conditions:

| Feature | Threshold | Selection condition |
|---|---:|---|
| Chroma | 45th percentile | Chroma ≤ threshold |
| Local texture | 65th percentile | Texture ≤ threshold |
| Lightness | 15th percentile | Lightness ≥ threshold |

Conceptually:

```python
Foreground = (
    ChromaCondition
    AND TextureCondition
    AND LightnessCondition
)
```

The resulting output is a binary segmentation mask representing the pixels selected by the combined conditions.

The thresholds are calculated from the image being processed. Therefore, the method uses image-dependent percentile thresholds rather than one fixed absolute threshold for every image.

## 5.5 Experiment Development

Multiple experiments were conducted to investigate the influence of filtering operations and threshold configurations.

The available experiment artifacts include:

- E1
- E2
- E3
- E4
- E4.1
- E5

The initial experiments established the E4 family of configurations. E4 Original was subsequently used as the primary baseline for further comparisons.

### E4.2 – Filtering Comparison

Two filtering variations were compared against the E4 Original baseline.

**E4.2 Median**

A median filtering operation was evaluated to examine its effect on segmentation consistency and local noise.

**E4.2 Opening**

A morphological opening operation was evaluated to examine its effect on small foreground regions and mask structure.

Recorded comparison results:

| Method | Mean foreground coverage | Standard deviation |
|---|---:|---:|
| E4.2 Median | 30.45% | 4.77% |
| E4.2 Opening | 29.73% | 4.86% |
| E4 Original | 30.55% | 4.67% |

These measurements were obtained from a 12-image comparison.

The filtering variations did not demonstrate a clear improvement over the E4 Original baseline based on the available comparison. E4 Original was therefore retained.

**Note:** Foreground coverage measures the percentage of pixels selected by the algorithm. It does not directly measure segmentation accuracy.

### E4.3 – Threshold Sensitivity Experiments

The next experiment stage investigated how changing individual threshold parameters affects the segmentation output.

E4 Original was used as the baseline.

The following variations were tested:

| Experiment | Parameter modification | Other settings |
|---|---|---|
| E4.3-A | Chroma percentile = 35 | Texture = 65, Lightness = 15 |
| E4.3-B | Chroma percentile = 55 | Texture = 65, Lightness = 15 |
| E4.3-C | Texture percentile = 75 | Chroma = 45, Lightness = 15 |
| E4.3-D | Lightness percentile = 10 | Chroma = 45, Texture = 65 |

Recorded results:

| Experiment | Mean foreground coverage | Standard deviation |
|---|---:|---:|
| E4.3-A | 26.79% | 3.19% |
| E4.3-B | 36.45% | 4.91% |
| E4.3-C | 35.42% | 5.04% |
| E4.3-D | 32.79% | 4.77% |
| E4 Baseline | 31.72% | 5.17% |

### Experiment observations

- E4.3-A applies a more restrictive chroma threshold.
- E4.3-B permits a larger chroma range.
- E4.3-C changes the local texture selection range.
- E4.3-D modifies the minimum lightness selection threshold.

The experiments demonstrate that modifying individual threshold parameters changes the amount of foreground selected.

E4.3-A was retained as an alternative configuration for further visual comparison.

## 5.6 Final Method Selection

The final configurations selected for the classical segmentation workflow are:

| Role | Selected method |
|---|---|
| Primary segmentation method | E4 Original |
| Comparison method | E4.3-A |

E4 Original was selected based on qualitative visual comparison of its segmentation outputs.

E4.3-A was retained as a comparison method because its different threshold configuration produces visibly different foreground coverage.

The selection was not based only on the percentage of foreground pixels. Visual inspection and the behaviour of the generated masks were also considered.

---

# 6. Task 3 – Evaluation, Comparison and Failure Analysis

## 6.1 Objective

Task 3 evaluates the segmentation outputs generated by the selected classical computer vision methods.

The evaluation focuses on:

- Generating predictions for held-out evaluation images.
- Measuring foreground coverage.
- Comparing E4 Original and E4.3-A.
- Calculating pixel-level method disagreement.
- Saving visual comparison images.
- Identifying cases where the methods produce substantially different masks.
- Examining potential segmentation failure patterns.

## 6.2 Evaluation Dataset

A total of 22 images were included in the evaluation split.

Both selected configurations were applied to all 22 images.

| Method | Evaluation images processed |
|---|---:|
| E4 Original | 22 |
| E4.3-A | 22 |

The generated masks are stored separately to preserve the outputs of each method.

## 6.3 Foreground Coverage

Foreground coverage represents the proportion of image pixels classified as foreground in a predicted segmentation mask.

The calculation is:

```text
Foreground Coverage =
    Foreground Pixels / Total Image Pixels
```

It is expressed as a percentage.

Coverage helps describe how much of the image is selected by a segmentation method.

However, coverage does not determine whether the selected pixels correctly match the actual egg region.

## 6.4 Evaluation Coverage Results

The following results were obtained from the 22 evaluation images.

| Measurement | E4 Original | E4.3-A |
|---|---:|---:|
| Number of images | 22 | 22 |
| Mean coverage | 29.63% | 25.67% |
| Standard deviation | 5.12% | 6.04% |
| Minimum coverage | 21.46% | 18.11% |
| Median coverage | 29.36% | 24.38% |
| Maximum coverage | 41.29% | 41.29% |

### Interpretation

E4 Original produced a mean foreground coverage of 29.63%, while E4.3-A produced a mean coverage of 25.67%.

The lower coverage of E4.3-A indicates that it selected fewer foreground pixels on average.

This difference demonstrates the effect of the modified chroma threshold.

However, lower coverage does not necessarily indicate better segmentation. A smaller mask may exclude unwanted background pixels, but it may also exclude valid parts of the egg.

Therefore, both configurations were also compared visually.

## 6.5 Method Disagreement Analysis

### Objective

Method disagreement analysis identifies evaluation images where E4 Original and E4.3-A produce different foreground masks.

For each evaluation image, the binary predictions were compared pixel by pixel.

The disagreement ratio is calculated as:

```text
Disagreement =
    Number of Differing Pixels / Total Image Pixels
```

A higher disagreement value indicates that the methods classify a larger proportion of image pixels differently.

This measurement helps identify cases requiring closer visual inspection. It does not establish which method is correct.

### Highest-Disagreement Cases

The following eight images showed the largest disagreement values in the recorded comparison:

| Image index | E4 coverage | E4.3-A coverage | Disagreement |
|---:|---:|---:|---:|
| 19 | 37.60% | 28.14% | 9.45% |
| 16 | 28.76% | 21.01% | 7.74% |
| 11 | 25.78% | 18.72% | 7.07% |
| 0 | 30.89% | 24.12% | 6.77% |
| 18 | 28.85% | 22.61% | 6.23% |
| 20 | 24.09% | 18.11% | 5.98% |
| 4 | 30.20% | 24.65% | 5.55% |
| 9 | 34.01% | 28.77% | 5.24% |

The largest disagreement was approximately 9.45% for image index 19.

This analysis highlights the images where changing the chroma threshold had the greatest impact on the segmentation result.

## 6.6 Visual Comparison

A visual comparison was generated for every evaluation image.

Each visualization contains:

1. Original input image.
2. E4 Original segmentation mask.
3. E4.3-A segmentation mask.
4. E4.3-A overlay.
5. Method disagreement measurement.

All 22 comparison visualizations were successfully saved.

Output directory:

```text
evaluation/final_visualizations/
```

These visualizations support direct inspection of how the two segmentation configurations behave on the same input image.

## 6.7 Qualitative Failure Analysis

The visual comparison supports inspection of the following possible segmentation issues:

| Potential issue | Description |
|---|---|
| Background leakage | Background pixels are included in the foreground mask |
| Under-segmentation | Some visible egg regions are excluded |
| Internal holes | Parts of the foreground region remain unselected |
| Boundary loss | The predicted mask does not cover the complete visible boundary |
| Object merging | Nearby foreground regions may become connected |

These categories describe possible failure patterns to inspect in the masks. They should not be interpreted as measured false-positive or false-negative counts because complete reference masks are unavailable.

## 6.8 Ground-Truth Annotation Limitation

The dataset used for this workflow did not contain complete pixel-level segmentation annotations.

The available annotation export was insufficient for evaluating all 22 evaluation images.

Consequently, the following standard segmentation metrics could not be calculated reliably:

- Intersection over Union (IoU).
- Dice Similarity Coefficient.
- Pixel-level Precision.
- Pixel-level Recall.

These metrics require predicted masks to be compared with corresponding ground-truth masks.

Without complete reference masks, the values cannot be established reliably.

Instead, the current evaluation reports:

- Foreground coverage.
- Foreground coverage variation.
- Pixel-level disagreement between the two methods.
- Qualitative visual comparisons.

These measurements provide descriptive information about the segmentation outputs but are not substitutes for ground-truth-based accuracy metrics.

---

# 7. Task 4 – Egg Video Tracking

## 7.1 Objective

Task 4 focuses on detecting and tracking eggs across video frames.

The implementation uses a skin-filtered egg detection function and an `EggTracker` instance to associate detected objects across consecutive frames.

The system assigns tracking IDs to detected eggs and records their position, bounding-box dimensions, and area over time.

The final output includes:

- An annotated H.264 video.
- A frame-level tracking CSV.
- A per-egg summary CSV.
- An intermediate annotated MP4V video.

## 7.2 Input and Dependencies

The tracking implementation expects the following pre-existing project components:

| Component | Purpose |
|---|---|
| `CONVERTED_VIDEO` | Path to the input video |
| `TRACK_DIR` | Directory for tracking outputs |
| `detect_video_eggs_skinfiltered(frame)` | Detects eggs in an individual video frame |
| `EggTracker()` | Maintains and updates object tracks |
| `ROI_X1`, `ROI_Y1`, `ROI_X2`, `ROI_Y2` | Coordinates defining the region of interest |

The implementation also uses:

- Python.
- OpenCV.
- CSV handling.
- `pathlib`.
- `subprocess`.
- FFmpeg.
- FFmpeg's `libx264` encoder.

The detector implementation, tracker association algorithm, tracker parameters, and ROI coordinate values are external to the supplied code excerpt and should be documented from the actual project configuration.

## 7.3 Video Processing Workflow

1. Check that the input video exists and the detector function is available.
2. Open the input video using OpenCV.
3. Read the frame rate, width, height, and expected frame count.
4. Initialize an intermediate MP4V video writer.
5. Create a fresh `EggTracker` instance.
6. Read video frames sequentially.
7. Apply the skin-filtered egg detector to the current frame.
8. Pass the detections to `tracker.update(detections)`.
9. Draw the configured region of interest.
10. Select tracks whose `missed` value is zero.
11. Draw bounding boxes, centroids, tracking IDs, and available motion trails.
12. Record the frame index, timestamp, egg ID, centroid, bounding box, and area.
13. Write the annotated frame to the intermediate video.
14. Export the frame-level and per-egg summary CSV files.
15. Convert the intermediate MP4V video into an H.264 MP4 file using FFmpeg.

## 7.4 Video Annotations

The annotated video contains:

| Annotation | Purpose |
|---|---|
| Region of Interest | Displays the configured processing region |
| Bounding box | Shows the detected egg's spatial extent |
| Centroid | Shows the centre point of the tracked object |
| Egg ID | Displays the tracking identifier |
| Motion trail | Shows available trajectory history |
| Frame number | Identifies the current video frame |
| Detector count | Displays the number of detections in the current frame |

The final video is encoded using H.264. The FFmpeg conversion removes audio and enables fast-start MP4 playback.

## 7.5 Frame-Level Tracking CSV

Output file:

```text
egg_tracking_skinfiltered_v2_frames.csv
```

The frame-level CSV stores observations of active tracks.

### CSV column definitions

| Column | Description |
|---|---|
| `frame` | Video frame index |
| `timestamp_seconds` | Timestamp calculated from frame index and FPS |
| `egg_id` | Tracking ID assigned to the detected egg |
| `center_x` | Horizontal centroid coordinate |
| `center_y` | Vertical centroid coordinate |
| `bbox_x` | Bounding-box top-left X coordinate |
| `bbox_y` | Bounding-box top-left Y coordinate |
| `bbox_width` | Bounding-box width |
| `bbox_height` | Bounding-box height |
| `area` | Recorded area of the detected object |

Example:

```csv
frame,timestamp_seconds,egg_id,center_x,center_y,bbox_x,bbox_y,bbox_width,bbox_height,area
339,14.125,5,69,204,25,165,88,78,4687.5
340,14.167,5,69,204,25,165,88,78,4689.0
341,14.208,5,69,204,25,165,88,78,4687.5
```

## 7.6 Per-Egg Summary CSV

Output file:

```text
egg_tracking_skinfiltered_v2_summary.csv
```

The summary contains one record per represented tracking ID.

| Column | Description |
|---|---|
| `egg_id` | Unique tracking identifier |
| `first_seen_seconds` | First recorded timestamp for that ID |
| `last_seen_seconds` | Last recorded timestamp for that ID |
| `frames_detected` | Number of recorded active-frame observations |

The summary is derived from the frame-level tracking records.

`frames_detected` represents the number of recorded observations for an ID. It does not necessarily indicate uninterrupted visibility across the entire time interval.

## 7.7 Tracking Dataset Results

The uploaded frame-level tracking CSV was structurally inspected.

| Measurement | Observed result |
|---|---:|
| Total tracking records | 1,441 |
| Unique Egg IDs | 34 |
| First recorded frame | 240 |
| Last recorded frame | 1,004 |
| First recorded timestamp | 10.000 seconds |
| Last recorded timestamp | 41.833 seconds |
| Missing values | 0 |
| Duplicate frame–Egg ID combinations | 0 |

These figures describe the exported tracking dataset. They should not be interpreted as tracking precision, recall, IDF1, HOTA, or another tracking-accuracy metric.

## 7.8 Generated Tracking Files

| File | Purpose |
|---|---|
| `egg_tracking_skinfiltered_v2_intermediate.mp4` | Intermediate annotated MP4V video |
| `egg_tracking_skinfiltered_v2.mp4` | Final H.264 annotated tracking video |
| `egg_tracking_skinfiltered_v2_frames.csv` | Frame-level tracking observations |
| `egg_tracking_skinfiltered_v2_summary.csv` | Per-egg tracking summary |

---

# 8. Overall Technologies Used

The project uses the following technologies and tools.

| Technology | Application |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing, segmentation operations, video handling and visualization |
| NumPy | Numerical operations and image-array processing |
| Pandas | Experiment records, CSV processing and analysis |
| Matplotlib | Visualization and comparison |
| SAM 2.1 | Deep learning-based segmentation proposals |
| FFmpeg | H.264 video conversion |
| Google Colab | Development and execution environment |
| Google Drive | Dataset and output storage |

The classical segmentation workflow uses traditional image-processing operations and does not require a trained segmentation model or GPU-based inference.

The deep learning-based Task 1 workflow uses the reported SAM 2.1 checkpoint.

---

# 9. Repository Structure

The following structure consolidates the reported outputs from all four tasks. Directory names can be adapted to match the actual repository.

```text
Egg-Segmentation-and-Video-Tracking/
│
├── README.md
│
├── requirements.txt
│
├── Task1_Deep_Learning_Segmentation/
│   │
│   ├── 02_results/
│   │   ├── development/
│   │   │   ├── [image_id]/
│   │   │   │   ├── egg_instance_1.png
│   │   │   │   ├── combined_mask.png
│   │   │   │   ├── overlay.png
│   │   │   │   └── metadata.json
│   │   │   └── ...
│   │   │
│   │   └── evaluation/
│   │       ├── [image_id]/
│   │       │   ├── egg_instance_1.png
│   │       │   ├── combined_mask.png
│   │       │   ├── overlay.png
│   │       │   └── metadata.json
│   │       └── ...
│   │
│   ├── 03_model/
│   │   ├── sam2.1_hiera_large.pt
│   │   ├── model_info.json
│   │   └── checkpoint_sha256.txt
│   │
│   └── 04_documentation/
│       ├── experiment_summary.json
│       ├── limitations.md
│       ├── output_counts.json
│       ├── output_manifest.csv
│       └── packaging_environment.txt
│
├── Task2_Task3_Classical_Segmentation/
│   │
│   ├── split_manifest.csv
│   │
│   ├── Task2_Task3_Final_Report.md
│   │
│   ├── experiments/
│   │   ├── Final_Experiment_Log.csv
│   │   ├── E41_development_results.csv
│   │   ├── E41_experiment_log.csv
│   │   ├── E42_comparison.csv
│   │   ├── E43A_full_development_results.csv
│   │   ├── E43_threshold_experiments.csv
│   │   ├── E4_E5_experiment_log.csv
│   │   ├── evaluation_disagreement.csv
│   │   ├── final_eval_comparison.csv
│   │   └── initial_experiment_log.csv
│   │
│   ├── development/
│   │   ├── E4_original/
│   │   │   └── 86 prediction masks
│   │   └── E43A/
│   │       └── 86 prediction masks
│   │
│   └── evaluation/
│       ├── E4_original/
│       │   └── 22 prediction masks
│       ├── E43A/
│       │   └── 22 prediction masks
│       └── final_visualizations/
│           └── 22 comparison images
│
└── Task4_Egg_Video_Tracking/
    │
    ├── egg_tracking_skinfiltered_v2_intermediate.mp4
    ├── egg_tracking_skinfiltered_v2.mp4
    ├── egg_tracking_skinfiltered_v2_frames.csv
    └── egg_tracking_skinfiltered_v2_summary.csv
```

This is a consolidated documentation structure. The actual submission may use different folder names or keep the Task 1, Task 2/3, and Task 4 packages separately.

---

# 10. Installation and Environment

## 10.1 Create a Python Environment

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

## 10.2 Install Dependencies

```bash
pip install -r requirements.txt
```

The exact dependency versions should be taken from the environment used for the actual experiments.

## 10.3 FFmpeg

FFmpeg must be installed separately and available through the system PATH for the final video conversion.

Verify the installation:

```bash
ffmpeg -version
```

The Task 4 implementation uses FFmpeg's `libx264` encoder to create the final H.264 video.

## 10.4 Model Checkpoint

For Task 1, make sure the SAM 2.1 checkpoint is available at the configured path:

```text
sam2.1_hiera_large.pt
```

The checkpoint should be verified against the recorded SHA-256 checksum before execution.

---

# 11. Evaluation and Validation Summary

The project includes different types of validation for segmentation, classical image processing, and video tracking.

## 11.1 Task 1 – Deep Learning Segmentation

| Validation item | Result |
|---|---:|
| Development images | 88 |
| Evaluation images | 22 |
| Total image records | 110 |
| Development overlays | 88 |
| Development combined masks | 88 |
| Development metadata | 88 |
| Evaluation overlays | 22 |
| Evaluation combined masks | 22 |
| Evaluation metadata | 22 |
| Completed processing records | 110 |
| Checkpoint checksum | Match |
| ZIP integrity | PASS |

## 11.2 Task 2 – Classical Segmentation Development

| Measurement | Result |
|---|---:|
| Original dataset images | 110 |
| Unlabeled images excluded | 2 |
| Images used | 108 |
| Development images | 86 |
| Evaluation images | 22 |
| Primary method | E4 Original |
| Comparison method | E4.3-A |

## 11.3 Task 3 – Evaluation and Comparison

| Measurement | Result |
|---|---:|
| Evaluation images | 22 |
| E4 Original predictions | 22 |
| E4.3-A predictions | 22 |
| Comparison visualizations | 22 |
| E4 Original mean coverage | 29.63% |
| E4.3-A mean coverage | 25.67% |
| Highest recorded disagreement | 9.45% |
| Ground-truth-based IoU/Dice | Not available |
| Final submission validation | PASSED |

## 11.4 Task 4 – Video Tracking

| Measurement | Result |
|---|---:|
| Frame-level tracking records | 1,441 |
| Unique Egg IDs | 34 |
| First recorded frame | 240 |
| Last recorded frame | 1,004 |
| First recorded timestamp | 10.000 seconds |
| Last recorded timestamp | 41.833 seconds |
| Missing CSV values | 0 |
| Duplicate frame–ID pairs | 0 |

---

# 12. Quality Assurance and Reproducibility

Quality assurance is important because successful output generation does not automatically guarantee correct segmentation or tracking.

## Task 1 checks

- Confirm that the segmentation checkpoint exists.
- Verify its SHA-256 checksum.
- Confirm that development and evaluation output folders are present.
- Check the number of individual masks, combined masks, overlays, and metadata files.
- Verify that metadata files contain valid processing information.
- Inspect sample overlays for missing regions, incorrect boundaries, and merged objects.
- Check the experiment summary and output manifest.
- Test the integrity of the final ZIP archive.

## Task 2 checks

- Verify that the split manifest contains the expected image assignments.
- Confirm that the two unlabeled images are excluded from the 108-image classical workflow.
- Verify the 86-image development and 22-image evaluation split.
- Confirm that the selected E4 Original and E4.3-A configurations are applied consistently.
- Check that prediction masks are generated for the expected images.
- Retain experiment logs and threshold configurations.
- Verify that foreground coverage calculations use consistent image dimensions.

## Task 3 checks

- Confirm that both methods were evaluated on the same 22 images.
- Verify that the prediction masks are stored separately.
- Check the coverage and disagreement calculations.
- Confirm that all 22 comparison visualizations are present.
- Inspect the highest-disagreement cases.
- Clearly distinguish descriptive coverage measurements from ground-truth-based accuracy metrics.
- Retain the final evaluation comparison and disagreement CSV files.

## Task 4 checks

- Confirm that the input video can be opened.
- Check the frame rate and video dimensions.
- Confirm that the intermediate and final videos are generated.
- Verify that FFmpeg completes successfully.
- Play the final video and inspect ROI placement, bounding boxes, IDs, centroids, and motion trails.
- Check the CSV headers and data types.
- Verify timestamps and frame indices.
- Check for missing values and duplicate frame–ID pairs.
- Compare frame-level observations with the per-egg summary.

---

# 13. Limitations

## 13.1 Deep Learning Segmentation

- A completed processing status does not guarantee that every segmentation mask is visually correct.
- Candidate filtering can influence which regions are retained.
- Segmentation boundaries should be checked for leakage, missing regions, and merged objects.
- Numerical segmentation metrics should only be reported when supported by the actual evaluation results.
- The model configuration, preprocessing, and inference settings should be retained for reproducibility.

## 13.2 Classical Segmentation

- The algorithm relies on image colour, texture, and lightness characteristics.
- Different backgrounds and illumination conditions can influence the image-dependent thresholds.
- Threshold changes can substantially alter foreground coverage.
- A larger or smaller foreground mask does not necessarily represent a more accurate segmentation.
- Visual inspection is important when selecting a final configuration.

## 13.3 Evaluation

- Complete pixel-level ground-truth annotations were unavailable for all 22 evaluation images.
- IoU, Dice, pixel precision, and pixel recall could not be calculated reliably.
- Foreground coverage describes mask size, not segmentation correctness.
- Method disagreement identifies differences between predictions but does not establish which prediction is correct.
- The qualitative failure categories are inspection targets, not measured error counts.

## 13.4 Video Tracking

- The detector and tracker are separate project components and should be documented independently.
- Tracker IDs are initialized for each processing run and should not automatically be treated as persistent across separate runs.
- Only tracks with `missed == 0` are drawn and recorded in the supplied implementation.
- Timestamp calculation uses `frame_index / FPS` and assumes a valid, non-zero frame rate.
- Occlusion, overlapping eggs, false detections, and object appearance changes may affect tracking.
- The recorded duration of a track does not necessarily represent uninterrupted visibility.
- The final annotated video should be visually reviewed before making claims about tracking quality.

---

# 14. Future Improvements

Potential improvements for the overall project include:

1. Add complete pixel-level ground-truth masks for the evaluation dataset.
2. Calculate Dice and IoU for the deep learning and classical segmentation outputs when compatible reference masks are available.
3. Compare deep learning-based and classical segmentation using the same evaluation images and reference annotations.
4. Investigate the effects of illumination, background colour, and image quality on classical segmentation.
5. Explore additional filtering and morphological operations.
6. Maintain a centralized experiment configuration file.
7. Improve candidate selection and post-processing.
8. Document the detector's filtering rules and confidence thresholds.
9. Document the EggTracker association algorithm and parameters.
10. Add tracking evaluation using suitable annotated video ground truth.
11. Analyze ID switches, missed detections, and false-positive tracks.
12. Add trajectory visualizations and object-level movement analysis.
13. Retain software versions, runtime configurations, and model checksums.
14. Automate output validation and final package generation.

---

# 15. Final Project Deliverables

| Task | Deliverable | Description |
|---|---|---|
| Task 1 | SAM 2.1 checkpoint | Deep learning segmentation model |
| Task 1 | Individual instance masks | Separate masks for selected candidates |
| Task 1 | Combined masks | Combined binary segmentation outputs |
| Task 1 | Overlay images | Visualized contours and candidate labels |
| Task 1 | JSON metadata | Candidate properties and processing information |
| Task 1 | Experiment summary | Batch processing summary |
| Task 1 | Output manifest | Inventory of generated outputs |
| Task 2 | Split manifest | Fixed development/evaluation allocation |
| Task 2 | Experiment logs | Records of classical segmentation experiments |
| Task 2 | E4 Original masks | Primary classical segmentation predictions |
| Task 2 | E4.3-A masks | Alternative comparison predictions |
| Task 3 | Evaluation predictions | Outputs for both methods on 22 images |
| Task 3 | Coverage comparison | Foreground coverage measurements |
| Task 3 | Disagreement CSV | Pixel-level method disagreement results |
| Task 3 | Visualizations | 22 method comparison images |
| Task 3 | Final evaluation report | Evaluation observations and limitations |
| Task 4 | Annotated MP4 | H.264 egg tracking video |
| Task 4 | Intermediate MP4 | Intermediate MP4V tracking video |
| Task 4 | Frame-level CSV | Object observations across video frames |
| Task 4 | Per-egg summary CSV | First/last observations and frame counts |

---

# 16. Conclusion

This project presents a multi-stage computer vision workflow for egg image segmentation, classical image-processing development, evaluation, failure analysis, and video tracking.

Task 1 implements deep learning-based segmentation using the SAM 2.1 Hiera Large checkpoint. It generates individual instance masks, combined masks, visual overlays, and metadata for development and evaluation images. The reported release package contains 110 completed image records, a checkpoint with a matching checksum, and an archive that passed its integrity check.

Task 2 develops a classical segmentation algorithm using LAB colour-space information, chroma calculation, local texture estimation, and percentile-based thresholding. Multiple experiments investigate filtering operations and threshold sensitivity. E4 Original is selected as the primary method, while E4.3-A is retained for comparison.

Task 3 evaluates both classical configurations on 22 held-out evaluation images. It measures foreground coverage, calculates method disagreement, generates visual comparisons, and identifies potential segmentation failure patterns. Since complete pixel-level ground-truth masks were unavailable, standard accuracy metrics such as IoU and Dice are not reported.

Task 4 extends the computer vision workflow to video. A skin-filtered detector and EggTracker component are used to identify and associate eggs across frames. The system generates an annotated H.264 video, frame-level tracking records, and a per-egg summary. The inspected CSV contains 1,441 records across 34 unique tracking IDs.

Together, the four tasks demonstrate the application of deep learning, classical image processing, comparative experimentation, visual evaluation, and temporal object tracking within an integrated egg-analysis project.

The project preserves its generated masks, overlays, metadata, experiment records, evaluation visualizations, video outputs, and CSV files to support reproducibility, technical review, and future development.

---

## Project Summary

| Category | Final result |
|---|---|
| Total tasks | 4 |
| Deep learning segmentation | SAM 2.1 Hiera Large |
| Classical segmentation | E4 Original |
| Alternative classical method | E4.3-A |
| Classical dataset used | 108 images |
| Classical development split | 86 images |
| Classical evaluation split | 22 images |
| Task 1 processed records | 110 |
| Task 3 comparison visualizations | 22 |
| Task 4 tracking records | 1,441 |
| Task 4 unique tracking IDs | 34 |
| Main technologies | Python, OpenCV, NumPy, Pandas, Matplotlib, SAM 2.1, FFmpeg |

**Primary classical segmentation method:** E4 Original

**Alternative comparison method:** E4.3-A

**Overall project focus:** Egg segmentation, classical computer vision, evaluation, failure analysis, and video tracking.
