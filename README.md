# Short Scripts & Data Utilities

## 📌 Overview
This repository serves as a collection of standalone Python scripts and utilities developed for various data processing tasks, primarily focusing on materials science data parsing and file-system management.

## 🛠️ Included Scripts

### 1. SEM Reader (`SEM Reader.py`)
- **Purpose:** Parses and extracts data from Scanning Electron Microscope (SEM) output files.
- **Use Case:** Automating the extraction of elemental composition or imaging metadata from raw SEM output text/data formats so it can be easily ingested into larger data pipelines.

### 2. XRF Reader (`XRF Reader.py`)
- **Purpose:** Reads and processes X-Ray Fluorescence (XRF) spectroscopy files.
- **Use Case:** Normalizing elemental abundance data from geological or material samples into structured formats (like pandas DataFrames or CSVs) for machine learning, clustering, or statistical modeling.

### 3. Duplicate Scanner (`Duplicate Scanner Completed.py`)
- **Purpose:** Scans local directories to identify and handle duplicate files.
- **Use Case:** Helps in dataset cleaning and storage optimization by hashing files and flagging exact copies, ensuring clean datasets before model training.

## 🚀 Usage
Each script functions autonomously. You can run them via the standard Python interpreter. For example:
```bash
python "SEM Reader.py"
```
*(Note: Common data science dependencies like `pandas` or `numpy` may be required depending on the script).*
