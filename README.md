# Jordanian Official Gazette Pipeline — Part 2: OCR & Advanced Arabic NLP Preprocessing

An advanced, end-to-end data engineering and natural language processing pipeline designed to transform scanned legal documents from the Jordanian Official Gazette into highly structured, clean, and normalized text. This repository establishes the foundational data purity required for downstream **Semantic Generation and Classification** models.

---

## 🚀 Pipeline Architecture & Core Modules

The repository is organized into two distinct, high-performance execution blocks:

### 1. Document Restructuring & Intelligent OCR (`OpenCV&OCR.ipynb`)
This module leverages **Computer Vision** and advanced OCR engines to handle severe optical anomalies inherent in archived legal printouts.
* **Morphological Dilation Processing:** Implements tailored `OpenCV` dilation operations to reconstruct thin Arabic fonts, fix broken typography contours, and prevent character fragmentation.
* **Automated Spatial Deskewing:** Dynamically evaluates page orientation using Tesseract’s Orientation and Script Detection (`OSD`). Automatically applies precise affine rotations (-90°, -180°, -270°) to standardize skewed scans.
* **Adaptive Contrast & Shadow Mitigation:** Prepares image matrices using local binarization techniques (Otsu's Thresholding) to eliminate scan shadows and digital artifacts.
* **Layout-Optimized Extraction:** Configured with Page Segmentation Mode 6 (`--psm 6`) to maximize character recognition accuracy across dense, multi-column Arabic legal scripts.

### 2. Deep Text Cleaning & Arabic NLP Normalization (`Preprocessing.ipynb`)
A domain-specific **Natural Language Processing (NLP)** sanitization pipeline constructed via Regular Expressions (`Regex`) to isolate core legal semantics.
* **Strict Orthographic Normalization:** Unifies character variations to stabilize vocabulary tokenization (e.g., standardizing Alef mutations, mapping Yaa, and normalizing Ta Marbuta). Strips all diacritics (Tashkeel) and elongation kashidas.
* **Entity-Preserving Filtering:** Strips technical noise and administrative vocabulary specific to the Gazette, while strictly preserving critical legal entities and relational roles (e.g., `المستدعي`, `ضده`, `المتهم`) to empower subsequent sequence learning.
* **OCR Artifact Erasure:** Eradicates common optical character recognition errors, including isolated single-letter noise, redundant repeated characters, and uncharacteristically long tokens.
* **Data Quality Assessment:** Includes an empirical validation script that calculates analytical scores to scientifically compare alternative OCR engine outputs.

---

## 💻 Tech Stack & Tools
* **Languages:** Python 3
* **Libraries:** OpenCV (`cv2`), PyTesseract, Pandas, NumPy, pdf2image, Regex (`re`), tqdm
* **Environments:** Google Colab (Local Runtime Execution) & Jupyter Notebooks
