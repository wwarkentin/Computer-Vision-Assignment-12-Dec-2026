# GSBA 594 · Computer vision take-home assignment

This notebook compares pretrained YOLO11n and Faster R-CNN ResNet-50 FPN on the same photos. Part A(i) compares processing time, detected objects and confidence scores. Part A(ii) extracts image size, aspect ratio, mean RGB and brightness.

## Set up the project

1. Put `Computer_Vision_Assignment.ipynb` and this README in your project folder. Create an `images/` folder beside them.
2. Download at least **10 distinct photos from online sources**. Use JPG, JPEG, PNG or WebP files. Choose varied scenes with recognizable objects, such as people, cars, bicycles, pets and furniture. Include different lighting and both sparse and crowded scenes. Record each filename and source URL so you can identify the images you used.
3. Open JupyterLab in the project folder and select a Python kernel. If packages are missing, run the command below in a temporary notebook cell. Remove the temporary cell after setup.

   ```python
   %pip install torch torchvision ultralytics pillow pandas numpy matplotlib
   ```

   If `torch` and `torchvision` fail to import together, install a matched pair in that kernel using the [official PyTorch installer](https://pytorch.org/get-started/locally/). The first model load downloads pretrained weights if they are missing locally.
4. Choose **Restart Kernel and Run All Cells**. Confirm that the notebook prints the expected folder and image count before previewing the photos. If Jupyter is looking in a different folder, set `PROJECT_FOLDER` in the first code cell to the absolute project path. CPU runs work and can take longer. Save the notebook with its outputs after the run finishes.

On Windows, the first code cell sets the Intel oneMKL backend to sequential before importing the numerical libraries. If Jupyter reports that the kernel died, reopen the updated notebook and use **Restart Kernel and Run All Cells**. If it still dies, check the Jupyter terminal for the underlying error.

## Read the results

| Output | Contents |
| --- | --- |
| `results.csv` | One row per image and model with processing time in milliseconds, object count, JSON lists of labels and paired per-detection confidence scores, and mean confidence for that row. An empty pair of lists indicates zero objects and the mean is blank. |
| `model_summary` in the notebook | Image count, mean runtime, total and mean detections, images with detections and mean per-image confidence. |
| Notebook bar charts | Mean processing time, mean object count and mean per-image confidence by model. |
| `image_features.csv` | One row per image with width, height, width-to-height ratio, mean red/green/blue and mean grayscale brightness. |
| Optional notebook output | Pearson brightness–confidence correlation by model, when enough images with varying paired values are available. |

The run uses a shared confidence threshold of 0.50. Timings exclude image decoding, model loading and warm-up. Confidence scores are model estimates and the test set has no ground-truth annotations. The two CSV files are written beside the notebook when it runs.

## Submission checklist

- **Part A(i) · 10 points.** Include a Word table comparing the two models across the images. Use `results.csv` to bring over the image name, model, processing time, detected labels and their matching confidence scores. Object count and mean confidence are useful additional columns. Add 2–3 sentences commenting on the actual comparison.
- **Part A(ii) · 4 points.** In the same Word document, use 2–3 sentences to explain what you extracted, what the results showed and why those features are useful.
- **Part B · 6 points.** Publish the commented notebook with its printed outputs and a README in a **public** GitHub repository. The assignment allows you to omit the actual photos. Put the public repository link in the Word document.
- The PDF permits peer help for review only and requires an acknowledgment if you used it. Review the notebook and write the submitted interpretations from your own run.

## Word interpretation templates

Replace every bracketed item with evidence from your run.

**Part A(i)**

“Across [number] images on [device], [model] averaged [X] ms per image, compared with [Y] ms for [other model]. The models retained [A] and [B] objects at the 0.50 threshold, with mean per-image confidence scores of [C] and [D], respectively. On [filename], [describe one specific difference in labels or confidence from the table].”

**Part A(ii)**

“I extracted width, height, aspect ratio, average RGB values and grayscale brightness from each photo. [Name an image or give a range that illustrates a measured difference from the feature table]. These features could help [describe a specific use, such as flagging low-light images for review or finding photos that do not fit a catalog layout].”

