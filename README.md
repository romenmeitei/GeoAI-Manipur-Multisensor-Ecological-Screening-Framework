# GeoAI-Manipur
## Multisensor Ecological Screening Framework for Hill-Slope Disturbance and Candidate Cultivation Hotspot Detection Using Google Earth Engine and Google Colab

---

## Overview

This repository contains a reproducible Google Earth Engine (GEE) and Google Colab workflow for large-scale ecological screening of candidate hill-slope forest-clearing and seasonal cultivation hotspots in Manipur, Northeast India.

The framework integrates:
- Sentinel-2 optical remote sensing
- Sentinel-1 SAR backscatter and texture analysis
- Terrain filtering
- Seasonal phenology
- Dynamic World land-cover masking
- Ecological disturbance scoring
- Sensitivity analysis
- District-level hotspot trend analysis
- Supervised Random Forest classification

The workflow is designed as a **screening-level geospatial intelligence framework** and does not directly confirm crop identity. The outputs represent ecologically plausible disturbance hotspots requiring validation using official datasets, drone surveys, or field verification.

---

# Key Features

- Multi-season ecological disturbance detection
- Forest-to-clearing transition analysis
- Hill-slope constrained screening
- SAR-based texture analysis
- Sensitivity-analysis framework
- District-wise temporal trend reconstruction (2017–2024)
- Comparison against official district-level estimates
- Supervised Random Forest classification pipeline
- Publication-quality figures and maps
- Fully executable in Google Colab

---

# Workflow Architecture

```text
Sentinel-2 + Sentinel-1 + DEM + Dynamic World
                    ↓
      Seasonal ecological composites
                    ↓
    Vegetation / bare-soil disturbance
                    ↓
    Terrain + forest prerequisite filtering
                    ↓
      Ecological hotspot scoring model
                    ↓
      District-wise hotspot aggregation
                    ↓
        Sensitivity-analysis framework
                    ↓
     Supervised Random Forest refinement
                    ↓
      Publication-quality visualization
