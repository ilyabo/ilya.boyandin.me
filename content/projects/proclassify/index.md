---
kind: project
title: "ProClassify"
description: ""
category: works
tags: [ "Java", "LibSVM" ]
date: 2007-02-26
preview: about.png 
keywords: ["machine learning", "classification", "bioinformatics", "health", "research", "analytics", "visualization", "infovis", "UX"]
---
ProClassify is a machine learning tool for classifying proteomic mass-spectrometry data, which I developed at FH Joanneum together with the Institute for Genomics and Bioinformatics (TU Graz). It was meant originally for cancer detection, but can be useful for completely different datasets too.

It implements the method described in [Ovarian cancer identification based on dimensionality reduction for high-throughput mass spectrometry data](https://doi.org/10.1093/bioinformatics/bti370) (Yu et al., Bioinformatics, 2005):

- **Feature selection** keeps only the parts of the data which are important for the classification. It works in four steps: binning, Kolmogorov-Smirnov test, coefficient of variation restriction, and wavelet transform. The user can see how the data changes after each step.
- **Classification** uses support vector machines (LibSVM), with a grid search for the best training parameters.
- **Cross-validation** (k-fold or leave-one-out) estimates the accuracy of the classification.

See the [user's guide](https://genome.tugraz.at/proclassify/help/frameset.html) for more details.

ProClassify is free for non-commercial use and can be downloaded from [this website](http://genome.tugraz.at/proclassify/proclassify_description.shtml). 


![](about.png) 

![](dim_reduction_progress.png) 

![](classification_results_deta.png)

![](cross_valid_params.png) 

![](help.png) 

![](model_training_params.png) 

![](plot_input_data__zoomed.png) 

![](plot_input_data.png) 

![](plot_processed_data.png) 

![](table_view.png) 

![](trained_model_wth_grid.png) 

![](xv_results_detailed.png) 

![](xv_results.png)


