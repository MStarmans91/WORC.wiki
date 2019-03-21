# The WORC configuration

As WORC and the default tools used are mostly Python based, we've chosen to put our configuration in a configparser object. This has several advantages. First off, the object can be treated as a python dictionary and thus is easily adjusted. Second, each tool can be set to parse only specific parts of the configuration, enabling us to supply one file to all tools instead of needing many parameter files. 

The default configuration is generated through the WORC.defaultconfig() function. You can then change things as you would in a dictionary and then append it to the configs source:

    network = WORC.WORC('somename')
    config = network.defaultconfig()
    config['Classification']['classifier'] = 'RF'
    network.configs.append(config)

When executing the WORC.set() command, the config objects are saved as .ini files in the WORC.fastr_tempdir folder and added to the WORC.fastrconfigs() source.

Below are some details on several of the fields in the configuration. Note that for many of the fields, we currently only provide one default value. However, when adding your own tools, these fields can be adjusted to your specific settings.

WORC performs Combined Algorithm Selection and Hyperparameter (CASH) optimization. The configuration determines how the optimization is performed and which hyperparameters and models will be included. Repeating specific models/parameters in the config will make them more likely to be used. E.g. config['Classifiers'] = 'SVM, SVM, LR' means that the SVM is 2x more likely to be tested in the model selection than LR.

**Note: all fields in the config must either be supplied as strings. A list can be created by using commas for separation, e.g. ``value1, value2''.**

## General
These fields contain general settings for running WORC.

| Field             | Possible values | Used by Tool                | Explanation               |
| ------------------|:---------------:|:--------------------------- |:--------------------------|
| cross_validation  | True (Default), False     | PREDICT.TrainClassifier     | Use cross validation    |
| Segmentix         | True, False (default)     | WORC.build()                | Use Segmentix tool for segmentation preprocessing    |
| PCE  | False     | WIP    | WIP   |
| FeatureCalculator  | CalcFeatures (Default), CF_pyradiomics     | WORC     | Specifies which feature calculation tool should be used   |
| Preprocessing  | PreProcess    | WORC    | Specifies which tool will be used for image preprocessing   |
| RegistrationNode  | Elastix    | WORC    | Specifies which tool will be used for image registration   |
| TransformationNode  | Transformix   | WORC    | Specifies which tool will be used for applying image transformations   |

## PREDICTGeneral
These fields contain general settings for when using PREDICT.

| Field             | Possible values | Explanation               |
| ------------------|:---------------:|:--------------------------|
| Joblib_ncores  | integer, default 4     |  Number of cores to be used by joblib for multicore processing.    |
| Joblib_backend         | threading or multiprocessing (default)    |  Type of backend to be used by joblib for multicore processing.    |
| tempsave  | boolean, default 'False'     |  Determines whether after every cross validation iteration the result will be saved, in addition to the result after all iterations.  Especially useful for debugging.  |

For more info on the Joblib settings, which are used in the Joblib Parallel function, see [here](https://pythonhosted.org/joblib/parallel.html). When you run WORC on a cluster with nodes supporting only a single core to be used per node, e.g. the BIGR cluster, use only 1 core and threading as a backend.

## Segmentix
These fields are only important if you specified using the segmentix tool in the general configuration.

| Field             | Possible values | Explanation               |
| ------------------|:---------------:|:--------------------------- |
| mask | subtract, multiply    | If a mask is supplied, should the mask be subtracted from the contour or multiplied  |
| segtype         | None, Ring     | If Ring, then a ring around the segmentation will be used as contour.|
| segradius  | Integer     | Define the radius of the ring used if segtype is Ring  |
| N_blobs  | Integer     | How many of the largest blobs are extracted from the segmentation. If None, no blob extraction is used|
| fillholes  | Boolean, default False     | Determines whether hole filling will be used.|

## Preprocessing
The preprocessing node acts before the feature extraction on the image. Currently, only normalization is included: hence the dictionary name is _Normalize_. Additionally, scans with image type CT (see later in the tutorial) provided as DICOM are scaled to Hounsfield Units.

| Field             | Possible values | Explanation               |
| ------------------|:---------------:|:--------------------------- |
| ROI | True, False, Full (Default)    | If a mask is supplied and this is set to True, normalize image based on supplied ROI. Otherwise, the full image is used for normalization using the SimpleITK Normalize function. Lastly, setting this to False will result in no normalization being applied. |
| Method | z_score (Default), minmed | Method used for normalization if ROI is supplied. Currently, z-scoring or using the minimum and median of the ROI can be used. |

## Imagefeatures
If using the PREDICT toolbox, you can specify some settings for the feature computation here. Also, you can select if the certain features are computed or not.

| Field                   | Possible values | Explanation               |
| ------------------------|:---------------:|:---------------:|
| orientation    | True (Default), False     | Determine whether orientation features are computed or not. |
| texture        | all (Default), None, Gabor, LBP, GLCM, GLRLM, GLSZM, NGTDM    | Determine whether all, none or only a select group of the texture features are computed. |
| coliage    | True, False (Default)     | Determine whether coliage features are computed or not. |
| vessel    | True, False (Default)     | Determine whether vessel features are computed or not. |
| log    | True, False (Default)     | Determine whether LoG features are computed or not. |
| phase    | True, False (Default)     | Determine whether local phase features are computed or not. |
| image_type | CT (Default), MR, DTI, DTI_post| Modality of images supplied. Determines how the image is loaded.|
| gabor_frequencies| float(s), default '0.05, 0.2, 0.5' | Frequencies of Gabor filters used: can be a single float or a list.| 
| gabor_angles| integer(s), default '0, 45, 90, 135' | Angles of Gabor filters in degrees: can be a single integer or a list. |
| GLCM_angles |floats(s), default '0, 0.79, 1.57, 2.36' | Angles used in GLCM computation in radians: can be a single float or a list. |
| GLCM_levels |integer, default 16 | Number of grayscale levels used in discretization before GLCM computation. |
| GLCM_distances|integer(s), default '1, 3' | Distance(s) used in GLCM computation in pixels: can be a single integer or a list. |
| LBP_radius| integer(s), default '3, 8, 15' |  Radii used for LBP computation: can be a single integer or a list.|
| LBP_npoints| integer(s), default '12, 24, 36'  | Number(s) of points used in LBP computation: can be a single integer or a list.|
| phase_minwavelength| integer, default '3' | Minimal wavelength in pixels used for phase features. |
| phase_nscale| integer, default '5' | Number of scales used in phase feature computation. |
| log_sigma| integer(s), default '1, 5, 10'| Standard deviation(s) in pixels used in log feature computation: can be a single integer or a list.|
| vessel_scale_range| two integers, default '1, 10' | Scale in pixels used for Frangi vessel filter. Given as a minimum and a maximum. |
| vessel_scale_step| integer, default '2' | Step size used to go from minimum to maximum scale on Frangi vessel filter. |
| vessel_radius| integer, default '5' | Radius to determine boundary of between inner part and edge in Frangi vessel filter. |

## Featsel
When using the PREDICT toolbox for classification, these settings can be used for feature selection methods. Note that these settings are actually used in the hyperparameter optimization. Hence you can provide multiple values per field, of which random samples will be drawn of which finally the best setting in combination with the other hyperparameters is selected. Again, these should be formatted as string containing the actual values, e.g. 'value1, value2'.

| Field                   | Possible values | Explanation               |
| ------------------------|:---------------:|:---------------:|
| Variance    | True (Default), False     | Exclude features which have a variance < 0.01|
|GroupwiseSearch| True (Default), False | Randomly select which feature groups to use. Parameters determined by the SelectFeatGroup config part, see below|
| SelectFromModel    | True, False (Default)     | Select features by first training a LASSO model. The alpha for the LASSO model is randomly generated.|
|  UsePCA  | True, False (Default)     | Use Principle Component Analysis (PCA) to select features. |
| PCAType    | 95variance (Default), integer(s)   | Method to select number of components using PCA: Either the number of components that explains 95% of the variance, or use a fixed number of components. |
|  StatisticalTestUse  | True, False (Default)     | Use statistical test to select features. |
|  StatisticalTestMetric  | ttest, Welch, Wilcoxon, MannWhitneyU, default all     | Define the type of statistical test to be used. |
|  StatisticalTestThreshold  | two floats, default '0.02, 0.2'     | Specify a threshold for the p-value threshold used in the statistical test to select features. The first element defines the lower boundary, the other the upper boundary. Random sampling will occur between the boundaries. |
| ReliefUse | Boolean(s), default False | Use Relief to select features.|
| ReliefNN | Integer(s), default 2, 4 | Min and max of number of nearest neighbors search range in Relief.|
| ReliefSampleSize| Integer(s), default 1, 1| Min and max of sample size search range in Relief.|
| ReliefDistanceP| Integer(s), default 1, 3| Min and max of positive distance search range in Relief.|
| ReliefNumFeatures| Integer(s), default 25, 200 | Min and max of number of features that is selected search range in Relief.|


## SelectFeatGroup
If the PREDICT feature computation and classification tools are used, then you can do a gridsearch among the various feature groups for the optimal combination. If you do not want this, set all fields to a single value.

| Field                   | Possible values | 
| ------------------------|:---------------:|
| shape_features          | True, False, default both     |
| histogram_features      | True, False , default both    |
| orientation_features    | True, False , default both    |
| texture_Gabor_features | True, False, default both     |
| texture_GLCM_features | True, False, default both     |
| texture_GLCMMS_features | True, False, default both     |
| texture_GLRLM_features | True, False, default both     |
| texture_GLSZM_features | True, False, default both     |
| texture_NGTDM_features | True, False, default both     |
| texture_LBP_features | True, False, default both     |
| patient_features    | True, False (Default)     |
| semantic_features    | True, False (Default)     |
| coliage_features    | True, False (Default)     |
| log_features    | True, False (Default)     |
| vessel_features    | True, False (Default)     |
| phase_features    | True, False (Default)     |

Previously, there was a single parameter for the texture features, selecting all, none or a single group. This is still supported, but not recommended, and looks as follows:

| Field                   | Possible values | 
| ------------------------|:---------------:|
| texture_features        | True, False (Default), Gabor, LBP, GLCM, GLRLM, GLSZM, NGTDM    

## Imputation (WIP)
When using the PREDICT toolbox for classification, these settings are used for feature imputation.Note that these settings are actually used in the hyperparameter optimization. Hence you can provide multiple values per field, of which random samples will be drawn of which finally the best setting in combination with the other hyperparameters is selected.

| Field                   | Possible values | Explanation               |
| ------------------------|:---------------:|:---------------:|
| use | True, False (Default) | Whether to use imputation or not. If not, all NaN features will be set to zero. |
| strategy| mean (Default), median, most_frequent, knn | Method used for feature imputation. |
| n_neighbors | integer(s), default '5' | When using k-Nearest Neighbors (kNN) for feature imputation, determines the number of neighbors used for imputation. Can be a single integer or a list. |

## Classification
When using the PREDICT toolbox for classification, you can specify the following settings. Almost all of these are used in CASH. Most of the classifiers are implemented using sklearn; hence descriptions of the hyperparameters can also be found there.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
| fastr   | True, False (Default)     | Use fastr for the optimization gridsearch (recommended on clusters) or if set to False , joblib (recommended for PCs, default). |
| fastr_plugin   |  Name of [fastr execution plugin](http://fastr.readthedocs.io/en/stable/fastr.reference.html#executionplugin-reference)   | Name of execution plugin to be used. Default use the same as the self.fastr_plugin for the WORC object. |
|classifiers| SVM (Default), SVR, SGD, SGDR, RF, LDA, QDA, ComplementND, GaussianNB, LR, RFR, Lasso, ElasticNet| Select the estimator(s) to use. Most are all implemented from sklearn, so see sklearn for more details. Included in CASH. |
|max_iter| integer, default '100.000' | Number of iterations to use in training an estimator. Only for specific estimators, see sklearn. |
|SVMKernel| polynomial (Default) , rbf, linear| When using a SVM, specify the kernel type. Included in CASH.|
|SVMC| two integers, default '0, 6' | Range of the SVM slack parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|SVMdegree| two integers, default '1, 6' | Range of the SVM polynomial degree when using a polynomial kernel. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|SVMcoef0| two integers, default '0, 1' | Range of SVM homogeneity parameter. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|SVMgamma| two integers, default '-5, 5' | Range of the SVM gamma parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|RFn_estimators| two integers, default '10, 190' | Range of number of trees in a RF. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|RFmin_samples_split| two integers, default '2, 3' | Range of minimum number of samples required to split a branch in a RF. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|RFmax_depth| two integers, default '5, 5' | Range of maximum depth of a RF. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|LRpenalty| l2, l1 | Penalty term used in LR. Included in CASH.|
|LRC| two floats, default '0.01, 0.99' | Range of regularization strength in LR. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|LDA_solver| svd, lsqr, eigen | Solver used in LDA. Included in CASH.|
|LDA_shrinkage| two integers, default '-5, 5' | Range of the LDA shrinkage parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|QDA_reg_param| two integers, default '-5, 5' | Range of the QDA regularization parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|ElasticNet_alpha| two integers, default '-5, 5' | Range of the ElasticNet penalty parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|ElasticNet_l1_ratio| two floats, default '0.00, 1.00' | Range of l1 ratio in LR. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|SGD_alpha| two integers, default '-5, 5' | Range of the SGD penalty parameter. We sample on a uniform log scale: the parameters specify the range of the exponent (a, a + b). Included in CASH.|
|SGD_l1_ratio| two floats, default '0.00, 1.00' | Range of l1 ratio in SGD. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|SGD_loss| hinge, squared_hinge, modified_huber | Loss function of SGD. Included in CASH.|
|SGD_penalty| none, l2, l1 | Penalty term in SGD. Included in CASH.|
|CNB_alpha| two integers, default '0, 1' | Regularization strenght in ComplementNB. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|. Included in CASH.|


## CrossValidation
When using the PREDICT toolbox for classification and you specified using cross validation, specify the following settings.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|N_iterations| integer, default '50' | Number of times the data is split in training and test.|
|test_size| float between 0 - 1, default '0.2' | The percentage of data to be used for testing.|

## Genetics
When using the PREDICT toolbox for classification, you have to set the label used for classification. 

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|label_names| string| The labels used from your segmentation file for classification|
| modus| singlelabel (default) or multilabel | Determine whether multilabel or singlelabel classification will be performed. |

This part is really important, as it should match your label file. Suppose your patientclass.txt file you supplied as source for labels looks like this:

| Patient   | Label1   | Label2  |
| ----------|:--------:|:-------:|
| patient1  | 1        | 0       |
| patient2  | 2        | 1       |
| patient3  | 1        | 5       |

You can supply a single label or multiple labels split by commas, for each of which an estimator will be fit. For example, suppose you simply want to use "Label1" for classification, then set:

    config['Genetics']['label_names'] = 'Label1'

If you want to first train a classifier on "Label1" and then "Label2", set:
    config['Genetics']['label_names'] = 'Label1, Label2'

**Note: this config part also contains the url and projectID fields, which are currently WIP and should be left untouched.**

## Hyperoptimization
When using the PREDICT toolbox for classification, you have to supply your hyperparameter optimization procedure here.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|scoring_method| See <http://scikit-learn.org/stable/modules/model_evaluation.html>, default 'f1_weighted' | Specify the optimization metric for your hyperparameter search.|
|test_size| float, default '0.15' | Size of test set in the hyperoptimization cross validation, given as a percentage of the whole dataset.|
|N_iterations| integer, default '10000' | Number of iterations used in the hyperparameter optimization. This corresponds to the number of samples drawn from the parameter grid.|
|n_jobspercore| integer, default '2000' | Number of jobs assigned to a single core. Only used if fastr is set to true in the classfication.|

## FeatureScaling
Determines which method is applied to scale each feature.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|scale_features| boolean, default 'True' | Determine if feature scaling is used. |
|scaling_method| z_score (Default) , minmax| Determine the scaling method. |

## SampleProcessing
Before performing the hyperoptimization, you can use SMOTE: Synthetic Minority Over-sampling Technique to oversample your data.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|SMOTE| boolean, default 'True' | Determine if to use SMOTE|
|SMOTE_ratio| two integers, default '1, 0' | Determine the ratio of oversampling. If 1, the minority class will be oversampled to the same size as the majority class. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
|SMOTE_neighbors| two integers, default '5, 15' | Number of neighbors used in SMOTE. This should be much smaller than the number of objects/patients you supply. We sample on a uniform scale: the parameters specify the range (a, a + b). Included in CASH.|
| Oversampling | Boolean, default False | Determine whether full random oversampling will be used or not. |

## Ensemble
WORC supports ensembling of workflows. This is not a default approach in radiomics, hence the default is to not use it and select only the best performing workflow.

| Field                   | Possible values | 
| ------------------------|:---------------:|
| Use | False or an integer | Either not use ensembling or determine the size of the ensemble. |


## FASTR_bugs
Currently, when using XNAT as a source, FASTR can only retrieve DICOM directories. We made a workaround for this for the images and segmentations, but this only works if all your files have the same name and extension. These are provided in this configuration part.

| Field                   | Possible values | 
| ------------------------|:---------------:|
|images | FILENAME.EXT, default 'image.nii.gz' | 
|segmentations | FILENAME.EXT, default 'mask.nii.gz' | 

