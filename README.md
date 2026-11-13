# Data_Mining_Final_Project
Data Mining final project UNCC

# Wellness Grocery Inventory Analysis

**Group:** Debug Divas  
**Course:** ITCS 3162 – Introduction to Data Mining

## 1. Contribution Log

### Week 2 – Data Understanding & Profiling

| Member Name | Key Responsibilities | Deliverables/Nodes Owned | Percentage Effort |
|---|---|---|---|
| Will Slate | Data understanding and exploratory data analysis | CSV Reader, Statistics, Column Filter, Histogram, Box Plot, Linear Correlation, Bar Chart | 70% |
| Lily Farris | Project documentation and organization | README and contribution log | 15% |
| Shreya | Team collaboration and project planning | Week 2 review and planning | 7.5% |
| Ryan | Team collaboration and project planning | Week 2 review and planning | 7.5% |

### Week 3 – Critical Thinking & Data Investigation

| Member Name | Key Responsibilities | Deliverables/Nodes Owned | Percentage Effort |
|---|---|---|---|
| Shreya | Data investigation, feature selection, and outlier analysis | Column definitions, correlation analysis, Scatter Plot Matrix, outlier analysis, KNIME annotations, analytical report | 70% |
| Lily Farris | Project coordination and documentation | README updates, contribution log, deliverable review | 15% |
| Will Slate | KNIME workflow support | Workflow review and technical assistance | 7.5% |
| Ryan | Team collaboration and project planning | Results review and Week 4 planning | 7.5% |


### Week 4 – PCA & k-Means Clustering

| Member Name | Key Responsibilities | Deliverables/Nodes Owned | Percentage Effort |
|---|---|---|---|
| Lily Farris | Led Week 4 and built the KNIME clustering workflow | Min-Max normalization, PCA and PCA Compute, Python Script and elbow plot, k-Means clustering, colored PCA scatter plot, and workflow annotations | 70% |
| Will Slate | KNIME workflow support (planned) | Troubleshooting and workflow review | 15% |
| Shreya | Documentation support (planned) | Review of annotations and written explanations | 7.5% |
| Ryan | Analysis support (planned) | Review of clustering results | 7.5% |

## 2. Version Control & Infrastructure

**Primary Communication Platform:** Group Chat

**Weekly Sync Time:** Tuesday @ 1 PM

**GitHub Repository:** https://github.com/lilyfarris/Date_Mining_Final_Project

## 3. Workflow Documentation

### KNIME Workflow Overview

Our project uses KNIME to analyze the nutritional composition of grocery inventory items and identify patterns that can help evaluate the store's wellness-focused inventory.

### Week 2 – Data Understanding & Profiling

During Week 2, our group performed exploratory data analysis on the grocery inventory dataset using KNIME. We used statistics, histograms, and box plots to examine nutritional distributions. We also created a correlation matrix to explore relationships between nutritional features.

### Week 3 – Critical Thinking & Data Investigation

During Week 3, our group investigated the nutritional features in the grocery inventory dataset. We analyzed correlations between features and selected Total Lipid, Sugar Total, and Protein as three useful variables for future clustering.

We created a Scatter Plot Matrix to visualize relationships between the selected features and used box plots to identify nutritional outliers. We also examined whether these unusual values were potential labeling errors or legitimate nutritional differences between products.

### Week 4 – PCA & k-Means Clustering

We used Min-Max normalization to scale Total Lipid, Sugar Total, and Protein from 0 to 1. We ran PCA and plotted PC1 against PC2. Together, the first two components explain about 80.3% of the total variance, based on the rounded eigenvalues from PCA Compute.

We used a Python Script node in KNIME to run k-Means with 2 through 10 clusters on the three normalized features. We plotted the within-cluster sum of squares (WCSS) and chose k = 4 because the curve started to flatten after four clusters. We then ran k-Means with four clusters and colored the PCA scatter plot by cluster. The green and purple clusters showed the most overlap in the plot.

### Key Annotations

1. Nutritional data distributions and summary statistics.
2. Strong positive and negative correlations between nutritional features.
3. Selection of Total Lipid, Sugar Total, and Protein for clustering.
4. Scatter plot analysis of selected nutritional features.
5. Identification and interpretation of nutritional outliers.
6. Explained variance for PC1 and PC2.
7. Elbow plot and justification for choosing k = 4.
8. Cluster overlap in the PCA scatter plot.

### Known Limitations

- Some nutritional features contain extreme outliers that may influence clustering results.
- Features can have nonlinear relationships even when their linear correlation is low.
- The PCA plot captures about 80.3% of the variance, so some differences between products may be hidden in the two-dimensional view.
- Further analysis is needed to evaluate cluster quality and see how the clusters align with grocery categories.

## 4. Group Agreement & Attestation

All team members will review and confirm their contributions before the final submission.

Week 2:
| Member | Date |
|---|---|
| Lily Farris | 10-31-26 |
| Will Slate | 10-31-26 |
| Shreya | 10-31-26 |
| Ryan | 10-31-26 |

Week 3:
| Member | Date |
|---|---|
| Lily Farris | 11-7-26 |
| Will Slate | 11-7-26 |
| Shreya | 11-7-26 |
| Ryan | 11-7-26 |

Week 4:
| Member | Date |
|---|---|
| Lily Farris | 11-13-26 |
| Will Slate | 11-13-26 |
| Shreya | 11-13-26 |
| Ryan | 11-13-26 |
