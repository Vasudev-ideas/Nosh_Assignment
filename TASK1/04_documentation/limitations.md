# Limitations and reproducibility notes

1. The checkpoint is a pretrained SAM 2.1 Hiera Large model.
   It was not fine-tuned on this dataset.

2. The masks are automatically generated candidates/pseudo-labels.
   They are not confirmed ground truth.

3. The original inference script was not found during the
   project-file inspection. The YAML configuration is included,
   but a complete original-code reproduction cannot be claimed.

4. The progress.json inspected under stage1_resumable_v2 records
   only one image for that separate run. It is not used as proof
   of completion for recovery_v1.

5. The packaging environment file records the environment at
   packaging time, not necessarily the original inference
   environment.

6. The package preserves the saved recovery_v1 outputs. It does
   not rerun or modify the segmentation process.
