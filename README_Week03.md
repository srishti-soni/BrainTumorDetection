# Week 03: Exploratory Data Analysis (EDA)

**Project:** Brain Tumor Detection, Classification and MRI Image Segmentation  
**Dataset:** Figshare Brain Tumor Dataset  
**Notebook:** `02_eda.ipynb`

## 1. Overview

Week 03 explores the MRI dataset to understand tumor categories, tumor sizes, image intensity differences and possible annotation problems. It builds on the Week 01 dataset manifest. Week 02 preprocessing is a separate workflow; this analysis reads the original MRI values rather than the normalized images.

## 2. Objectives

1. Count MRI images in each tumor category.
2. Measure tumor mask areas and compare their distributions.
3. Explore MRI intensity variation, by scanner if metadata exists.
4. Identify empty masks and unusually sized tumor regions.
5. Inspect representative MRI slices and annotation overlays.
6. Document manual review and sampling decisions.

## 3. Dataset Information

The original Figshare `.mat` records store data under `cjdata`:

| Field | Meaning |
|---|---|
| `PID` | Patient identifier |
| `image` | MRI image |
| `label` | Tumor class: 1 = Meningioma, 2 = Glioma, 3 = Pituitary |
| `tumorMask` | Binary tumor-region annotation |
| `tumorBorder` | Tumor boundary coordinates |

Week 03 uses `datasets/processed/dataset_manifest.csv` from Week 01 to locate these records.

## 4. Implementation and Important Code

### Step 1: Load the dataset manifest

```python
import os
import pandas as pd

df = pd.read_csv(
    os.path.join(processed_path, "dataset_manifest.csv"),
    dtype={"Patient_ID": "string"}
)
```

- `pd.read_csv()` loads the existing dataset table.
- `os.path.join()` combines folder and file names.
- The `dtype` setting preserves patient IDs as text.

**Purpose:** Reuse Week 01 inventory data without rebuilding it.

### Step 2: Count and plot tumor categories

```python
class_counts = df["Tumor_Type"].value_counts()
class_counts.plot(kind="bar")
```

- `value_counts()` counts images in each tumor category.
- `plot(kind="bar")` shows the counts in a bar chart.

**Purpose:** Identify class-frequency differences.

### Step 3: Calculate tumor mask area

```python
mask = np.array(f["cjdata"]["tumorMask"])
mask_area = np.sum(mask > 0)
```

- The first line reads the segmentation mask from an opened `.mat` file.
- `mask > 0` marks tumor pixels.
- `np.sum()` counts them.

**Purpose:** Measure tumor annotation size in **pixels**, not physical square millimeters.

### Step 4: Plot mask-area distributions

```python
plt.hist(df["Mask_Area"].dropna(), bins=30)
plt.boxplot(mask_data, labels=tumor_types)
```

- The histogram shows how frequently different tumor sizes occur.
- The boxplot compares mask-area distributions between tumor categories.
- `.dropna()` excludes missing measurements.

**Purpose:** Understand tumor-size variation and spot unusual values.

### Step 5: Analyze MRI intensity

```python
image = np.array(f["cjdata"]["image"])
mean_intensity = np.mean(image)
max_intensity = np.max(image)
```

- The MRI is read as an array of intensity values.
- `np.mean()` measures its average intensity.
- `np.max()` finds its highest pixel intensity.

The notebook also plots:

```python
plt.hist(df["Mean_Intensity"].dropna(), bins=30)
```

**Purpose:** Compare overall image-brightness patterns. These measurements use the original image values.

### Step 6: Check scanner information

```python
if scanner_column is not None:
    scanner_data.boxplot(column="Mean_Intensity", by=scanner_column)
else:
    print("Scanner comparison skipped: metadata unavailable.")
```

- Scanner-specific intensity comparisons run only if a usable scanner column is found.
- In the inspected Figshare metadata, scanner information was not available, so the scanner-specific plot is skipped.

**Purpose:** Avoid inventing scanner labels while still reporting the limitation.

### Step 7: Identify empty masks

```python
empty_masks = df[df["Mask_Area"] == 0]
```

This selects records where no pixels are marked as tumor. They require review; an empty mask is not automatically proof of a bad image.

### Step 8: Find unusual tumor sizes using IQR

```python
Q1 = areas.quantile(0.25)
Q3 = areas.quantile(0.75)
IQR = Q3 - Q1
lower_limit = max(0, Q1 - 1.5 * IQR)
upper_limit = Q3 + 1.5 * IQR
```

- `Q1` and `Q3` mark the 25th and 75th percentiles.
- `IQR` is the range of the middle half of the data.
- Values outside the limits are flagged as possible outliers.

**Purpose:** Select unusually small or large tumor masks for inspection, not automatic exclusion.

### Step 9: Display MRI and mask overlays

```python
plt.imshow(image, cmap="gray")
plt.imshow(
    np.ma.masked_where(mask <= 0, mask),
    cmap="Reds",
    alpha=0.5
)
```

- The MRI is shown in grayscale.
- Background mask pixels are hidden.
- Tumor pixels appear as a semi-transparent red overlay.

**Purpose:** Visually inspect whether the annotation appears to match the MRI image.

### Step 10: Record manual review and sampling decisions

```python
review_df["Review_Status"] = "Not Reviewed"
review_df["Review_Notes"] = ""
review_df["Sampling_Decision"] = "Pending"
```

These fields let you record whether an image was reviewed, what was observed, and whether it should be kept or excluded. Decisions must be entered after actual inspection.

## 5. Visualizations

The notebook displays:

1. Tumor class-count bar chart.
2. Mask-area histogram.
3. Mask-area boxplot by tumor type.
4. MRI mean-intensity histogram.
5. Selected original MRI images with mask overlays.
6. Scanner-wise intensity boxplot **only if scanner metadata exists**.

## 6. Output Files

All output CSVs are saved under `datasets/processed/`.

| File | Contents |
|---|---|
| `week03_eda_manifest.csv` | Image metadata with mask-area and intensity measurements |
| `week03_class_counts.csv` | Counts for each tumor category |
| `week03_review.csv` | Outlier and empty-mask review candidates, notes and sampling decisions |

## 7. Verification and Limitations

- The code identifies potential outliers and empty masks, but does not establish that they are errors.
- Manual review and final sampling decisions are **not complete** until the review CSV has been checked and updated.
- The notebook displays selected examples rather than every image.
- Scanner-specific comparison is unavailable without reliable scanner metadata.
- Re-running the original review-file creation cell can overwrite manually entered decisions. Preserve completed reviews before rerunning it.

## 8. Conclusion

Week 03 provides a clearer picture of the distribution and quality of the MRI dataset. Class counts, mask sizes, intensity measurements and image overlays help identify possible issues and support informed sampling decisions before later model development.

**Current status:** The EDA code and review-file structure are prepared. Actual manual review and sampling decisions remain to be completed and documented.
