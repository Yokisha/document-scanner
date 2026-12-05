# 📄 Document Scanner & Image Enhancement

A Python-based document scanning tool built with **OpenCV and NumPy** that automatically detects document boundaries, corrects perspective distortion, and enhances images to produce clean, high-quality digital scans.

Whether you're scanning handwritten notes, printed documents, forms, tables, or photographed pages, this tool provides multiple image-processing techniques to help you achieve the best possible result.

It also includes a printer-friendly conversion utility that removes unnecessary background colors while preserving text and important visual details, helping reduce printer ink consumption.

## ✨ Features

### 📸 Intelligent Document Scanning
- **Automatic Document Detection:** Detects document boundaries using edge detection and contour analysis.
- **Perspective Correction:** Uses four-point perspective transformation to straighten tilted or distorted documents.
- **Multiple Processing Variants:** Generates seven different image versions to accommodate different document types and quality requirements.
- **Image Enhancement:** Applies noise reduction, contrast enhancement, CLAHE, and sharpening.
- **Smart Variant Selection:** Automatically selects the most suitable output based on image quality scoring.
- **Custom Recommendations:** Use `--prefer` to choose which processing variant becomes the recommended output.
- **Document Profiles:** Optimize automatic selection for text-heavy documents or structured tables.
- **Robust Fallback Mechanism:** Prevents blank or unusable scans by falling back to full-frame processing when document detection is unreliable.

### 🖨️ Printer-Friendly Conversion
- Removes unnecessary background colors to reduce ink consumption.
- Preserves text, diagrams, and important document details.
- Supports multiple background-removal techniques.
- Generates color, grayscale, enhanced, text-optimized, and black-and-white versions.
- Estimates potential ink savings.
- Provides customizable threshold settings.

### 🛠️ Additional Capabilities
- Configurable output directories.
- Debug mode with intermediate processing images.
- Command-line interface with flexible arguments.
- Comprehensive error handling.
- Organized output folders with timestamp-based naming.

---

## 📦 Installation

### Requirements

- Python 3.7+
- OpenCV
- NumPy

### 1. Clone the repository

```bash
git clone https://github.com/LiteObject/doc-scanner.git
cd doc-scanner
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install opencv-python numpy
```

---

## 🚀 Usage

### 1. Document Scanner

The simplest way to scan a document is:

```bash
python scanner.py input_image.jpg
```

The scanner automatically detects the document, corrects its perspective, generates multiple enhanced versions, and saves the results in an organized output directory.

### 2. Advanced Scanning Options

**Specify an output directory**

```bash
python scanner.py document.jpg --output ./my_scans
```

**Enable debug mode**

```bash
python scanner.py document.jpg --debug
```

**Adjust document detection thresholds**

```bash
python scanner.py document.jpg --min-area 1500 --fallback-min-area 600 --min-area-frac 0.05
```

**Choose a recommended processing variant**

Use the combined optimized version (default):

```bash
python scanner.py document.jpg --prefer combined
```

Use enhanced grayscale:

```bash
python scanner.py document.jpg --prefer grayscale
```

Use the original perspective-corrected image:

```bash
python scanner.py document.jpg --prefer original
```

Let the scanner automatically select the best version:

```bash
python scanner.py document.jpg --prefer auto
```

**Optimize automatic selection for document type**

For tables and structured documents:

```bash
python scanner.py document.jpg --prefer auto --doc-type table
```

For text-heavy documents:

```bash
python scanner.py document.jpg --prefer auto --doc-type text
```

---

## 🖨️ Printer-Friendly Document Conversion

The `make_printable.py` script removes unnecessary background colors while retaining important document content.

This is particularly useful for printing colored PDFs, photographed notes, forms, and documents with shaded backgrounds.

### Basic Usage

```bash
python make_printable.py document.jpg
```

### Available Processing Methods

| Method | Description |
|---|---|
| `auto` | Automatically determines background removal settings |
| `light` | Removes lighter backgrounds while preserving more details |
| `aggressive` | Removes more background colors for maximum ink savings |
| `adaptive` | Handles uneven lighting and shaded backgrounds |
| `color` | Uses HSV color-based background removal |
| `custom` | Applies a user-defined threshold |

### Examples

**Aggressive background removal**

```bash
python make_printable.py document.jpg --method aggressive
```

**For uneven lighting**

```bash
python make_printable.py document.jpg --method adaptive
```

**For strongly colored backgrounds**

```bash
python make_printable.py document.jpg --method color
```

**Custom threshold**

```bash
python make_printable.py document.jpg --method custom --threshold 210
```

**Skip image enhancement**

```bash
python make_printable.py document.jpg --no-enhance
```

**Enable debug mode**

```bash
python make_printable.py document.jpg --debug
```

**Specify output directory**

```bash
python make_printable.py document.jpg --output ./printable_docs
```

---

## ⚙️ Command-Line Arguments

### `scanner.py`

| Argument | Description | Default |
|---|---|---|
| `input_file` | Input image path (required) | — |
| `--output`, `-o` | Output directory | Default output directory |
| `--debug` | Save intermediate processing images | Disabled |
| `--min-area` | Minimum contour area in resized pixels | `1000` |
| `--fallback-min-area` | Minimum area for fallback quadrilateral | `500` |
| `--min-area-frac` | Minimum document area as a fraction of the resized image | `0.04` |
| `--prefer` | Select recommended processing variant | `combined` |
| `--doc-type` | Profile for automatic selection | `auto` |
| `--help`, `-h` | Display available arguments | — |

**Available `--prefer` options:**

`combined`, `grayscale`, `original`, `otsu`, `adaptive-mean`, `adaptive-gaussian`, `niblack`, `auto`

**Available `--doc-type` options:**

- `auto` – Automatic document classification.
- `table` – Favors crisp black-and-white results and structured edges.
- `text` – Favors smoother grayscale results.

### `make_printable.py`

| Argument | Description |
|---|---|
| `input_file` | Input image path (required) |
| `--output`, `-o` | Custom output directory |
| `--method`, `-m` | Background removal method |
| `--threshold`, `-t` | Custom threshold (0–255) |
| `--no-enhance` | Skip image enhancement |
| `--debug` | Save intermediate images and comparisons |

---

## 📁 Project Output Structure

### Document Scanner

```text
output_directory/
└── scanned_output_YYYYMMDD_HHMMSS/
    ├── RECOMMENDED_scanned_document.jpg
    ├── GRAYSCALE_enhanced.jpg
    │
    ├── quality_comparison/
    │   ├── 00_original_perspective_corrected.jpg
    │   ├── 01_enhanced_grayscale.jpg
    │   ├── 02_otsu_threshold.jpg
    │   ├── 03_adaptive_mean.jpg
    │   ├── 04_adaptive_gaussian.jpg
    │   ├── 05_niblack_local.jpg
    │   ├── 06_combined_optimized.jpg
    │   └── README.txt
    │
    └── debug_processing/
        ├── debug_01_resized.jpg
        ├── debug_02_gray.jpg
        ├── debug_03_edges.jpg
        ├── debug_04_warped.jpg
        ├── debug_detected_contour.jpg
        ├── debug_alt_edges_*.jpg
        └── debug_region_info.txt
```

The `debug_processing/` directory is generated only when debug mode is enabled.

### Printer-Friendly Conversion

```text
output_directory/
└── printable_YYYYMMDD_HHMMSS/
    ├── PRINTABLE_document.jpg
    │
    ├── versions/
    │   ├── 01_document_background_removed.jpg
    │   ├── 02_document_enhanced.jpg
    │   ├── 03_document_text_optimized.jpg
    │   ├── 04_document_black_white.jpg
    │   └── 05_document_grayscale.jpg
    │
    ├── debug/
    │   ├── original.jpg
    │   ├── mask.jpg
    │   └── before_after_comparison.jpg
    │
    └── README.txt
```

---

## 🧠 Image Processing Pipeline

The document scanner follows a multi-stage computer vision pipeline.

<details>
<summary><strong>1. Image Preprocessing</strong></summary>

- Resize the input image for efficient processing.
- Convert the image to grayscale.
- Apply Gaussian blur to reduce noise.

</details>

<details>
<summary><strong>2. Edge Detection</strong></summary>

- Apply Canny edge detection.
- Evaluate multiple threshold combinations.
- Generate alternative edge maps to improve boundary detection.

</details>

<details>
<summary><strong>3. Contour Detection</strong></summary>

- Identify contours in the processed image.
- Analyze contour areas and shapes.
- Search for quadrilateral document boundaries.

</details>

<details>
<summary><strong>4. Perspective Correction</strong></summary>

- Identify the four document corner points.
- Calculate the perspective transformation matrix.
- Warp the image into a properly aligned rectangular document.

</details>

<details>
<summary><strong>5. Image Enhancement</strong></summary>

Apply several enhancement techniques:

- Non-Local Means Denoising.
- CLAHE (Contrast Limited Adaptive Histogram Equalization).
- Unsharp Masking for image sharpening.

</details>

<details>
<summary><strong>6. Thresholding and Quality Variants</strong></summary>

Generate multiple versions using:

- Otsu Thresholding.
- Adaptive Mean Thresholding.
- Adaptive Gaussian Thresholding.
- Niblack-like Local Thresholding.
- Enhanced Grayscale Processing.

</details>

<details>
<summary><strong>7. Post-processing</strong></summary>

- Apply morphological operations.
- Clean up image noise.
- Evaluate candidate outputs.
- Select the recommended version.

</details>

---

## 🛡️ Robust Document Detection

A common problem in document scanning is incorrect contour detection, which can result in blank or nearly blank output images.

This project addresses that problem using a **full-frame fallback mechanism**.

If the detected document boundary covers less than the configured fraction of the resized image, the scanner skips perspective correction and processes the original full image instead.

The default minimum area fraction is `0.04` (4%).

You can adjust this behavior:

```bash
python scanner.py document.jpg --min-area-frac 0.08
```

This helps avoid processing tiny or noisy contours as valid documents.

---

## 🔍 Debug Mode

Debug mode helps understand how the scanner processes an image internally.

Enable it using:

```bash
python scanner.py document.jpg --debug
```

The scanner saves:

- Resized input image.
- Grayscale image.
- Initial edge detection result.
- Alternative Canny edge maps.
- Detected contour visualization.
- Perspective-corrected image or full-frame fallback.
- Region statistics and detection information.

These intermediate files are useful for diagnosing detection failures and tuning processing parameters.

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Computer vision and image processing |
| NumPy | Numerical operations and image array manipulation |
| Argparse | Command-line argument handling |
| Gaussian Blur | Noise reduction |
| Canny Edge Detection | Document boundary detection |
| Contour Analysis | Document region identification |
| Homography | Perspective transformation |
| CLAHE | Local contrast enhancement |
| Adaptive Thresholding | Text and background separation |
| Morphological Operations | Image cleanup |

---

## 🐛 Troubleshooting

| Issue | Possible Solution |
|---|---|
| No contours found | Improve lighting and document edge visibility |
| No rectangular contour detected | Use a contrasting background and ensure document boundaries are visible |
| Blank or nearly blank output | Increase `--min-area-frac` to use full-frame processing more often |
| Recommended output looks too harsh | Try `--prefer grayscale` |
| Poor text visibility | Try adaptive thresholding or enhanced grayscale |
| Uneven background lighting | Use `make_printable.py --method adaptive` |
| File permission errors | Check write permissions for the output directory |

### Tips for Better Scans

- Use uniform lighting.
- Avoid shadows and reflections.
- Place documents on a contrasting surface.
- Keep the camera parallel to the document when possible.
- Ensure all four document corners are visible.
- Avoid excessive glare and motion blur.

---

## 📜 License

This project is open source. Please refer to the repository's `LICENSE` file for the applicable licensing terms.

---

## 🚀 Future Enhancements

Potential improvements include:

- Batch processing for multiple documents.
- Graphical user interface (GUI).
- PDF and TIFF export support.
- Multi-page PDF generation.
- Mobile-friendly document scanning.
- Additional image enhancement algorithms.
- Configuration file support.
- Performance optimizations for high-resolution images.

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome!

If you have ideas for improving document detection, image enhancement, or printer-friendly conversion, feel free to open an issue or submit a pull request.

---

**Built with Python, OpenCV, and NumPy.**