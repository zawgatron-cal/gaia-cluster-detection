# Stellar Cluster Detection with Gaia DR2

This project analyzes a subset of the [Gaia DR2](https://www.cosmos.esa.int/gaia) dataset to identify and visualize stellar clusters in the Milky Way. Using astrometric and photometric data, the workflow includes data cleaning, derived feature calculation, clustering with DBSCAN and HDBSCAN, and HR diagram verification for detected clusters.  

---

## Table of Contents

- [Overview](#overview)  
- [Dataset](#dataset)  
- [Processing Pipeline](#processing-pipeline)  
- [Clustering Methods](#clustering-methods)  
- [Visualization](#visualization)  
- [Requirements](#requirements)  
- [Usage](#usage)  
- [Future Work](#future-work)  

---

## Overview

The goal of this project is to detect stellar clusters in a subset of Gaia DR2 containing ~257k sources. The analysis leverages positional, parallax, proper motion, and photometric data to group stars using unsupervised clustering algorithms and verify the physical plausibility of clusters through Hertzsprung-Russell (HR) diagrams.

Key features:  

- Astrometric filtering (distance, parallax, proper motion)  
- Photometric filtering (BP-RP color, G magnitude)  
- Clustering using DBSCAN and HDBSCAN  
- Cluster characterization (size, distance dispersion, proper motion dispersion, color, magnitude)  
- HR diagram verification  

---

## Dataset

The dataset used is `257k-gaiadr2-sources-with-photometry.csv` and contains 36 columns including:  

- **Astrometry:** RA, Dec, parallax, proper motion in RA/Dec  
- **Photometry:** Gaia G, BP, RP magnitudes, 2MASS JHK, Tycho-2, PPMXL  
- **Cross-matches:** WISE, GSC2.3, Tycho-2, PPMXL  

---

## Processing Pipeline

1. **Initial Cleaning**  
   - Remove rows with missing critical data (`ra`, `dec`, `parallax`, `pmra`, `pmdec`)  
   - Filter out negative parallaxes  

2. **Derived Features**  
   - **Distance (pc):** `distance_pc = 1000 / parallax`  
   - **Color Index:** `bp_rp = phot_bp_mean_mag - phot_rp_mean_mag`  

3. **Filtering Stars**  
   - Distance < 2000 pc  
   - BP-RP color between -0.5 and 4  
   - Gaia G magnitude between 5 and 20  

---

## Clustering Methods

Two unsupervised clustering algorithms were used to detect stellar clusters:

- **DBSCAN**  
  - Scaled features: RA, Dec, parallax, PMRA, PMDEC  
  - Parameters: `eps=0.4`, `min_samples=10`  

- **HDBSCAN**  
  - Parameters: `min_cluster_size=20`, `min_samples=10`  
  - Provides a hierarchy of clusters and better handles varying densities  

Cluster statistics computed include:  

- Number of stars  
- Standard deviation of distance, proper motions, color, and G magnitude  

---

## Visualization

Key visualizations:  

1. **Sky distribution** of stars in RA-Dec coordinates  
2. **Distance histogram** of all stars  
3. **Proper motion scatter** (PMRA vs PMDEC)  
4. **Preliminary HR diagram** of the entire dataset  
5. **HR diagrams for individual clusters** to verify consistency  

Example code snippet for plotting HR diagrams of selected clusters:

```python
plot_hr_subplots(df, clusters=[19, 23, 22, 2, 6, 5, 12, 15, 10, 21, 1, 9, 8])
