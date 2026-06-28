# Machine Learning for Ocean Modelling Workshop 2026

## Hands-on Session: Observing System Simulation Experiments (OSSEs) for Enhanced Surface Ocean *p*CO₂ Reconstructions

This repository contains the materials for the hands-on session of the **Machine Learning for Ocean Modelling Workshop 2026**.

Participants will learn how to build and train a simple Feed-Forward Neural Network (FFNN) using PyTorch to reconstruct surface ocean *p*CO₂ and investigate how different observing systems influence reconstruction skill.

---

# Before the Practical Session

Please complete the following steps **before attending the workshop**.

## 1. Install Python

We recommend installing **Miniconda**:

https://www.anaconda.com/docs/getting-started/miniconda/main

---

## 2. Create the Workshop Environment

### Option 1 (Recommended)

Use the provided `environment.yml` file to create the workshop environment:

```bash
conda env create -f environment.yml
conda activate ml_ocean
```

This will automatically install all required packages with compatible versions.

### Option 2

Create a new Conda environment manually:

```bash
conda create -n ml_ocean python=3.11
conda activate ml_ocean
```

Then install the required packages:

```bash
pip install numpy pandas matplotlib scipy
pip install scikit-learn
pip install torch torchvision
pip install cartopy
pip install jupyterlab
pip install tqdm
```

> **Note:** Make sure that **Jupyter Notebook** or **JupyterLab** is installed, as the workshop materials are provided as Jupyter notebooks.

---

## 3. Download the Workshop Data

Download the workshop dataset from Zenodo:

https://zenodo.org/records/20847407

Download and extract the archive into the same directory where the workshop notebook will be located.

---

## 4. Test Your Installation

Open Jupyter Notebook or JupyterLab and run:

```python
import torch
import numpy as np
import pandas as pd
import matplotlib
import sklearn
import cartopy

print("Installation successful")
```

If no errors are returned, your environment is ready.

---

# Recommended Background

Participants should be familiar with:

* Basic Python programming
* Running Jupyter notebooks
* Basic oceanography concepts

**No prior machine learning experience is required.**

---


# Contact

If you encounter any issues with the installation, please open a GitHub Issue or contact the workshop organisers before the practical session.

