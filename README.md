# Hands-on-session-for-ML-for-Ocean-Modelling-Workshop-2026-OSSE
Practical session for ML for Ocean Modelling Workshop 2026. Observational System Simulation Experiences in the Atlantic Ocean for enhanced surface ocean 𝑝𝐶𝑂2 reconstructions. 

Before the practical session

Please complete the following steps before you start.

### 1. Install Python

We recommend installing Miniconda:
https://www.anaconda.com/docs/getting-started/miniconda/main

#### 2. Create the workshop environment

Option1: Open a terminal and run:

`conda create -n ml_ocean python=3.11
conda activate ml_ocean`

You can either install the required packages individually:

`pip install numpy pandas matplotlib scipy
pip install scikit-learn
pip install torch torchvision
pip install cartopy
pip install jupyterlab
pip install tqdm`

Option 2 (recommended): Use the provided `environment.yml` file to create a dedicated Conda environment:

`conda env create -f environment.yml
conda activate ml_ocean`

This will automatically install all required dependencies with compatible versions.


Make sure that `Jupyter Notebook` or `JupyterLab` is installed, as the workshop materials will be provided as a Jupyter notebook.

### 3. Download the workshop data

Download the workshop files from:

`https://zenodo.org/records/20847407`

Download and extract the data archive into the same directory where the workshop notebook will be located. The GitHub repository containing the notebook and supporting materials will be shared closer to the workshop date or made available at the start of the hands-on session.

### 4. Test your installation

Run on Jupyter Notebook:

`import torch
import numpy as np
import pandas as pd
import matplotlib
import sklearn
import cartopy`

`print("Installation successful")`

If this runs without errors, your environment is ready.

### Recommended background

Participants should be comfortable with:
•	Basic Python
•	Running Jupyter notebooks
•	Basic oceanography concepts
No prior machine learning experience is required.
