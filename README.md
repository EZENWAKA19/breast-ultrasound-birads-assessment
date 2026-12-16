# DEVELOPMENT OF A REALTIME ULTRASOUND BREAST IMAGING REPORTING AND DATA SYSTEM (BI-RADS) SCORING USING A DEEP LEARNING ALGORITHM

## Project Overview

Breast ultrasound interpretation extends beyond the visual identification of lesions. It requires the assessment of morphological characteristics, echogenicity, lesion margins and other imaging features that inform clinical categorisation under the Breast Imaging Reporting and Data System (BI-RADS).

This research investigated the application of deep learning to breast ultrasound lesion assessment, with the objective of developing a computational pipeline capable of assigning lesions to BI-RADS categories 2, 3, 4 and 5. Rather than approaching the task as a conventional image-classification problem alone, the project explored the integration of lesion segmentation, quantitative feature extraction and hierarchical classification to connect image-level representations with structured clinical assessment.

## Research Objectives

The investigation focused on:

- Developing a deep learning-based approach for identifying and delineating breast lesions in ultrasound images.
- Extracting quantitative morphological and intensity-based characteristics from segmented lesions.
- Investigating the use of image representations and extracted features for automated BI-RADS categorisation.
- Comparing different deep learning architectures and input representations.
- Evaluating classification performance using metrics that account for both predictive accuracy and agreement between ordered BI-RADS categories.

## Computational Methodology

The proposed system followed a multi-stage computational pipeline:

1. **Image preprocessing:** Preparing ultrasound images for model development through standardisation, enhancement and augmentation procedures.
2. **Lesion segmentation:** Employing a U-Net architecture with a ResNet34 encoder to delineate lesion regions.
3. **Quantitative feature extraction:** Computing eight lesion-related morphological and intensity characteristics from segmentation masks, including width-to-height ratio, solidity, margin roughness, compactness and echogenicity statistics.
4. **Hierarchical classification:** Implementing a three-stage classification strategy to distinguish benign from malignant lesions, followed by discrimination within the corresponding BI-RADS groups.
5. **Model evaluation:** Comparing classification performance across different backbone architectures and input configurations.

## Model Development and Experiments

A comparative deep learning investigation was conducted using ImageNet-pretrained architectures to examine how different feature-learning approaches performed in breast ultrasound BI-RADS assessment.

My individual modelling work focused on ConvNeXt-Tiny and the EfficientNet family of architectures, investigating their application to the classification task.

The broader team experiments also explored architectures including VGG, ResNet, DenseNet, MobileNetV3, RegNetY and ResNeXt.

The experiments considered two input representations:

- **Lesion-only input:** Restricting model input to the segmented lesion region.
- **Whole-image input:** Retaining the broader ultrasound image context.

This comparison provided an opportunity to investigate how the inclusion or exclusion of surrounding image information influenced classification performance.

## Dataset and Experimental Design

The investigation utilised publicly available breast ultrasound datasets, including BrEaST and BUS-BRA.

The combined dataset comprised 2,127 images from 1,316 patients, covering BI-RADS categories 2, 3, 4 and 5.

A patient-level data partitioning strategy was employed to minimise information leakage between training, validation and testing sets. Model evaluation used a common held-out test set of 323 images.

## Evaluation Framework

Model performance was examined using multiple evaluation measures, including:

- Classification accuracy
- Precision and recall
- F1-score
- Quadratic Weighted Kappa (QWK)

Particular attention was given to Quadratic Weighted Kappa because BI-RADS categories are ordinal: a disagreement between adjacent categories does not carry the same weight as a disagreement between more distant categories.

The comparison between lesion-only and whole-image inputs also provided insight into the role of anatomical and contextual information in deep learning-based breast ultrasound assessment.

## Research Findings

The experiments demonstrated differences in performance across architectures and input representations.

For example, ConvNeXt-Tiny, evaluated across three random seeds, achieved a mean lesion-only four-class accuracy of 61.3% and a Quadratic Weighted Kappa of 0.689. Its corresponding whole-image results were 58.2% accuracy and 0.636 QWK.

These findings illustrate why model assessment should extend beyond accuracy alone, particularly when the target categories have an inherent clinical ordering.

Detailed comparative results, experimental configurations and additional evaluation outputs will be documented alongside the implementation.

## My Research Contribution

My contribution centred on the deep learning modelling component, particularly the investigation of ConvNeXt-Tiny and EfficientNet architectures for breast ultrasound BI-RADS classification.

This involved exploring different architectural approaches and examining how image representation influenced the classification of ultrasound lesions.

The work formed part of a collaborative undergraduate research project undertaken in the Department of Radiography and Radiological Sciences, Nnamdi Azikiwe University.

## Clinical and Research Relevance

The project sits at the intersection of medical imaging, computer vision and clinical decision support.

Its central computational question concerns how deep learning models can extract and represent ultrasound lesion characteristics in ways that support structured BI-RADS assessment.

Beyond classification performance, the investigation highlights important considerations in medical image analysis, including lesion localisation, feature representation, ordinal classification, patient-level data separation and the relationship between model predictions and clinical interpretation.

The system is an investigational research prototype and is not intended to replace radiologist assessment or independently guide clinical decisions.

## Repository Scope

This repository is intended to document the computational investigation, experimental methodology, model development and evaluation associated with the research.

Implementation files, notebooks, experiment configurations and visualisations will be organised as they are prepared and cleared for publication.

**Research Area:** Medical Image Analysis | Deep Learning | Breast Ultrasound | Computer-Aided Assessment | BI-RADS Classification

**Institution:** Department of Radiography and Radiological Sciences, Nnamdi Azikiwe University, Nigeria.
