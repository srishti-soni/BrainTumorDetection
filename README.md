# Brain Tumor MRI Project: Week 01 and Week 02

**Project:** Brain Tumor Detection, Classification and MRI Image Segmentation  
**Dataset used for these weeks:** Figshare Brain Tumor Dataset (original `.mat` MRI files)  
**Environment:** Python and Jupyter Notebook on Windows

## Project overview

The first two weeks prepare MRI data for later model development:

- **Week 01:** Inventory MRI scans, tumor labels and segmentation masks; verify patient identifiers and annotation coverage; record image-mask checks and exclusions; export an audit by tumor category.
- **Week 02:** Group slices by patient, create reproducible patient-disjoint training/validation/test splits, resize and normalize scans, apply paired image-mask augmentation, and save preprocessing outputs.

The original Figshare `.mat` files used in this workflow contain a `cjdata` structure with `PID`, `image`, `label`, `tumorBorder`, and `tumorMask`. The mask is stored *inside the same `.mat` file* as the MRI image, not in a separate PNG.

## Project folders

```text
Project/
├── Data/                             # Original extracted Figshare .mat folders
├── datasets/
│   ├── raw/                         # Optional raw-data organization
│   └── processed/
│       ├── dataset_manifest.csv     # Week 01
│       ├── excluded_scans.csv       # Week 01
│       ├── dataset_audit.csv        # Week 01
│       ├── train_manifest.csv       # Week 02
│       ├── val_manifest.csv         # Week 02
│       ├── test_manifest.csv        # Week 02
│       └── week02_before_after.png  # Week 02
├── models/
│   ├── classification/
│   ├── segmentation/
│   └── scalers/
│       └── normalization.json       # Week 02
├── notebooks/
│   ├── 01_data_understanding.ipynb  # Week 01
│   ├── 02_eda.ipynb
│   ├── 03_data_preprocessing.ipynb  # Week 02
│   ├── 04_feature_engineering.ipynb
│   ├── 05_model_training.ipynb
│   └── 06_model_evaluation.ipynb
├── dashboard/
│   └── app/
│       └── streamlit_app.py
├── requirements.txt
└── README.md
```

The example notebooks use these Windows paths:

- Original MRI files: `C:\zX\X\8\Project\Data`
- Processed outputs: `C:\zX\X\8\Project\datasets\processed`
- Normalization settings: `C:\zX\X\8\Project\models\scalers`

Update these paths in the notebooks if your folders are elsewhere. Keep the original `.mat` files unchanged.

## Setup

Open **Anaconda Prompt** or a terminal configured for your Python environment, then install the required packages:

```powershell
python -m pip install numpy pandas matplotlib h5py Pillow scikit-learn notebook
```

Start Jupyter:

```powershell
jupyter notebook
```

Open the notebooks in this order:

1. `notebooks/01_data_understanding.ipynb`
2. `notebooks/03_data_preprocessing.ipynb`

The notebooks are separate. **Week 02 reads the CSV saved by Week 01**, so it does not need variables from the Week 01 notebook session.

## Week 01: Dataset inventory and audit

### Objective

Inventory MRI images, tumor labels and masks; verify patient IDs and mask coverage; produce a manifest with image path, patient ID, tumor type, slice count and mask path; inspect image-mask alignment and record exclusions.

### Workflow

1. Find the extracted Figshare folders named `brainTumorDataPublic_*` and collect their `.mat` files.
2. Read each file with `h5py` and access `cjdata`.
3. Extract `PID` (patient identifier) and `label` (tumor category).
4. Read `image` and `tumorMask`; check that both exist, are readable, contain finite values, and have matching dimensions. Check whether the tumor mask contains positive pixels.
5. Count image records per `Patient_ID` to obtain `Slice_Count` **within the loaded subset(s)**.
6. Display sample MRI-mask overlays for manual visual review.
7. Record audit status and reasons for exclusion; summarize counts per tumor type.
8. Save the three Week 01 CSV reports.

### Tumor labels

| `cjdata.label` | Tumor type |
|---|---|
| 1 | Meningioma |
| 2 | Glioma |
| 3 | Pituitary |

### Week 01 output files

- **`dataset_manifest.csv`:** Image path, patient ID, tumor type, slice count, `.mat` mask path, `cjdata/tumorMask` field, mask availability, automated alignment status, visual status, audit status, and exclusion reason.
- **`excluded_scans.csv`:** Records marked `Excluded` and their reasons.
- **`dataset_audit.csv`:** Total images, available masks, confirmed usable images, excluded images, pending-review images and usable percentage for each tumor category.

### Audit status meanings

- **Matched:** Automated image-mask checks passed. This does **not** prove anatomical alignment.
- **Usable:** Automated checks passed and the image-mask overlay was marked visually correct.
- **Needs Review:** Automated checks passed, but visual review has not been completed.
- **Excluded:** A required check failed or visual alignment was marked incorrect.

The current simplified Week 01 notebook reviews **up to five sample images**, so other automatically matched records remain `Needs Review`. Do not describe all matched images as confirmed usable. If you need dataset-wide visual verification, extend the review to the remaining images and save their review decisions.

### Completeness check

The original full Figshare release is organized into four subsets totaling **3,064 MRI slices**. If your inventory contains only one extracted folder (for example `brainTumorDataPublic_767-1532`), counts are for that subset only. Verify that all intended original subsets are present and avoid mixing in your earlier JPG/PNG dataset or its `DATA.json`.

## Week 02: Patient-disjoint preprocessing

### Objective

Create patient-disjoint splits and a reproducible resizing, intensity-normalization and augmentation workflow, then save split manifests and before/after image grids.

### Workflow

1. Load `datasets/processed/dataset_manifest.csv` in the **separate Week 02 notebook**.
2. Check patient IDs, duplicate paths and Week 01 automated alignment results. The current code excludes known visually incorrect records, but may include records still awaiting visual review.
3. Group records by `Patient_ID` and use `GroupShuffleSplit` with `random_state=42` to assign patients to approximately **70% training, 15% validation and 15% testing**. These are percentages of *patients*, not necessarily of images.
4. Verify that no patient ID occurs in more than one split.
5. Save `train_manifest.csv`, `val_manifest.csv` and `test_manifest.csv`.
6. Read each MRI and mask from `cjdata`, transpose both consistently, and resize to **224 × 224** pixels: bilinear interpolation for the MRI, nearest-neighbor for the binary mask.
7. Calculate training-set pixel mean and standard deviation **from training scans only**. Save them to `models/scalers/normalization.json`.
8. Normalize scans with `(image - train_mean) / train_std`. Never normalize the segmentation mask.
9. Optionally augment **training** image-mask pairs with matching flips and 90-degree rotations; do not augment validation or test samples.
10. Display and save original-versus-processed image/mask grids to `week02_before_after.png`.

### Week 02 output files

- **`train_manifest.csv`**, **`val_manifest.csv`**, **`test_manifest.csv`**: Original manifest rows assigned to each split.
- **`normalization.json`**: Training-derived mean and standard deviation for reuse at inference time.
- **`week02_before_after.png`**: Sample original and processed MRI/mask grids.

### Verification and limitations

- Patient IDs must be genuine and consistent across **all included Figshare subsets** before splitting. A split based on only part of the source collection cannot guarantee separation from subsequently added slices.
- The same spatial transformation must be applied to each MRI and its mask.
- Binary masks should contain only `0` and `1` after resizing.
- Only training images are used to fit normalization statistics; validation/test data reuse those values.
- In the simplified Week 02 code, `np.random.seed(42)` makes the **example augmentation sequence** reproducible when executed in the same order. For reproducible per-image augmentation across different execution orders, use a fixed per-image seed.
- The simplified normalization block gathers all training pixels into a Python list. It is easy to read but can use substantial RAM. A running-sum calculation is more memory-efficient for the full dataset.
- The final checks shown in the simplified notebook validate a sample's shape and values, not every processed image.
- Geometric augmentation choices should be reviewed for MRI orientation suitability before model training.

## Project status

This README documents the **implemented Week 01 and Week 02 code workflows** and expected output files. It does **not** claim that the full dataset was processed, that all visual reviews were completed, or that model training has occurred. Confirm completion using the CSV counts, patient-overlap checks, saved files and visual review records from your own notebook runs.
