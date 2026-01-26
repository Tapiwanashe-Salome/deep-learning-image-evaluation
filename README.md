**PROJECT OVERVIEW**  
This project evaluates deep learning and unsupervised learning techniques on an image dataset to distinguish between genuine and phishing websites using screenshot images. The solution uses MobileNetV2 feature embeddings extracted from images, followed by PCA, K-Means clustering, and an Autoencoder for anomaly detection.

**Objective**  
To build and evaluate an image-based detection model that can help identify phishing websites by:
- extracting meaningful image features using a pretrained CNN (MobileNetV2),
- exploring clustering and anomaly detection methods,
- documenting results clearly through analysis and plots.

**KEY STEPS AND TECHNIQUES**

**1. Data Preparation**
- Loaded and prepared a labelled image dataset with two classes: `genuine_site_0` and `phishing_site_1`
- Applied consistent preprocessing (resizing, normalisation) to ensure model compatibility and stable results.

**2. Feature Extraction (Transfer Learning)**
- Extracted feature embeddings using MobileNetV2 (pretrained).
- Converted each image into a fixed-length feature vector for downstream analysis.

**3. Dimensionality Reduction (PCA)**
- Applied PCA (2 components) for visualisation of separability.
- Applied PCA (50 components) to reduce dimensionality while preserving variance for clustering experiments.

**4. Clustering (K-Means)**
- Performed K-Means clustering with:
  - `k = 2` (genuine vs phishing grouping)
  - `k > 2` (exploring sub-group patterns in the dataset)
- Analysed cluster structure and separability based on extracted embeddings.

**5. Anomaly Detection (Autoencoder)**
- Trained an Autoencoder using genuine images only.
- Used reconstruction error to flag anomalies (phishing candidates) and evaluate whether phishing images behave as outliers.

**6. Association Rule Mining (Apriori)** 
- Applied Apriori to explore feature co-occurrence patterns and interpretability signals (where relevant to the dataset representation).

**Results (Summary)**
- PCA visualisation provided an interpretable view of the embedding space and how the two classes separate.
- K-Means clustering showed how embeddings group genuine and phishing screenshots under different k-values.
- Autoencoder reconstruction error provided a practical anomaly score for identifying suspicious images.

> Note: This repo focuses on demonstrating the full workflow (preprocessing → embeddings → clustering/anomaly detection) rather than deploying a production classifier.

**Dataset (Not Included)**
The full dataset is ~218MB and is **not included** in this repository.
