# The WORC configuration

As WORC and the default tools used are mostly Python based, we've chosen to put our configuration in a configparser object. This has several advantages. First off, the object can be treated as a python dictionary and thus is easily adjusted. Second, each tool can be set to parse only specific parts of the configuration, enabling us to supply one file to all tools instead of needing many parameter files. 

The default configuration is generated through the WORC.defaultconfig() function. You can then change things as you would in a dictionary and then append it to the configs source:

    network = WORC.WORC('somename')
    config = network.defaultconfig()
    config['Classification']['classifier'] = 'RF'
    network.configs.append(config)

When executing the WORC.set() command, the config objects are saved as .ini files in the WORC.fastr_tempdir folder and added to the WORC.fastrconfigs() source.

Below are some details on several of the fields in the configuration. Note that for many of the fields, we currently only provide one default value. However, when adding your own tools, these fields can be adjusted to your specific settings.

**Note: all fields in the config must either be supplied as strings. A list can be created by using commas for separation, e.g. "value1, value2". **

## General

| Field             | Possible values | Used by Tool                | Explanation               |
| ------------------|:---------------:|:--------------------------- |:--------------------------|
| cross_validation  | True, False     | PREDICT.TrainClassifier     | Use cross valididation    |
| Segmentix         | True, False     | WORC.build()                | Use Segmentix tool for segmentation preprocessing    |
| PCE  | False     | WIP    | WIP   |
| FeatureCalculator  | CalcFeatures, CF_pyradiomics     | WORC     | Specifies which feature calculation tool should be used   |
| RegistrationNode  | Elastix    | WORC    | Specifies which tool will be used for registration   |
| TransformationNode  | Transformix   | WORC    | Specifies which tool will be used for transformation   |

## Segmentix
These fields are only important if you specified using the segmentix tool in the general configuration.

| Field             | Possible values | Explanation               |
| ------------------|:---------------:|:--------------------------- |
| mask | subtract, multiply    | If a mask is supplied, should the mask be subtracted from the contour or multiplied  |
| segtype         | None, Ring     | If Ring, then a ring around the segmentation will be used as contour.|
| segradius  | Integer     | Define the radius of the ring used if segtype is Ring  |
| N_blobs  | Integer     | How many of the largest blobs are extracted from the segmentation. If None, no blob extraction is used|

## SelectFeatGroup
If the PREDICT feature computation and classification tools are used, then you can do a gridsearch among the various feature groups for the optimal combination. If you do not want this, set all fields to a single value.

| Field                   | Possible values | 
| ------------------------|:---------------:|
| shape_features          | True, False     |
| histogram_features      | True, False     |
| orientation_features    | True, False     |
| texture_features        | True, False, Gabor, LBP, GLCM, GLRLM, GLSZM, NGTDM    |
| patient_features    | True, False     |
| semantic_features    | True, False     |
| coliage_features    | True, False     |
| phase_features    | True, False     |
| log_features    | True, False     |
| vessel_features    | True, False     |

## Imagefeatures
If using the PREDICT toolbox, you can specify some settings for the feature computation here. Also, you can select if the certain features are computed or not.

| Field                   | Possible values | Explanation               |
| ------------------------|:---------------:|:---------------:|
| orientation_features    | True, False     | |
| texture_features        | all, None, Gabor, LBP, GLCM, GLRLM, GLSZM     | |
| coliage_features    | True, False     | |
| vessel_features    | True, False     | |
| log_features    | True, False     | |
| phase_features    | True, False     | |
| image_type | CT, MR, DTI, DTI_post| Modality of images supplied. Determines which normalization is applied.|
| gabor_frequencies| float(s) | Frequencies of Gabor filters used| 
| gabor_angles| integer(s) | Angles of Gabor filters in degrees |
| GLCM_angles |floats(s) | Angles used in GLCM computation in radians |
| GLCM_levels |integer | Number of grayscale levels used in discretization before GLCM computation |
| GLCM_distances|integer(s) | Distance(s) used in GLCM computation in pixels |
| LBP_radius| integer(s)|  Radii used for LBP computation|
| LBP_npoints| integer(s) | Number(s) of points used in LBP computation|
| phase_minwavelength| integer| Minimal wavelength in pixels used for phase features|
| phase_nscale| integer | Number of scales used in phase feature computation|
| log_sigma| integer(s)| Standard deviation(s) in pixels used in log feature computation|
| vessel_scale_range| two integer| Scale in pixels used for Frangi vessel filter. Give a minimum and a maximum|
| vessel_scale_step| integer| Step size used to go from minimum to maximum scale on Frangi vessel filter|

## Featsel (WIP)
When using the PREDICT toolbox for classification, you can currently use a single feature selection program.

| Field                   | Possible values | Explanation               |
| ------------------------|:---------------:|:---------------:|
| Variance    | True, False     | Exclude features which have a variance < 0.01|

## Classification
When using the PREDICT toolbox for classification, you can specify the following settings.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
| fastr   | True, False     |Use fastr for the optimization gridsearch (recommended on clusters) or if set to False , joblib (recommended for PCs) |
|classifier| SVM, SVR, SGD, SGDR, RF, RFR, Lasso, ElasticNet| Select the estimator to use. These are all implemented from sklearn, so see sklearn for more details.|
|Kernel| poly, rbf, linear| When using a support vector classifier, specify the kernel type.|

## CrossValidation
When using the PREDICT toolbox for classification and you specified using cross validation, specify the following settings.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|N_iterations| integer| Number of times the data is split in training and test.|
|test_size| float between 0 - 1| The percentage of data to be used for testing.|

## Genetics
When using the PREDICT toolbox for classification, you have to set the label used for classification.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|label_names| string| The labels used from your segmentation file for classification|

This part is really important, as it should match your label file. Suppose your patientclass.txt file you supplied as source for labels looks like this:

| Patient   | Label1   | Label2  |
| ----------|:--------:|:-------:|
| patient1  | 1        | 0       |
| patient2  | 2        | 1       |
| patient3  | 1        | 5       |

You need to supply a list of the labels you want to use as a string to the configparser. For example, suppose you simply want to use "Label1" for classification, then set:

    config['Genetics']['label_names'] = '[Label1]'

If you want to first train a classifier on "Label1" and then "Label2", set:
    config['Genetics']['label_names'] = '[Label1, Label2]'

**Note: this config part also contains the url and projectID fields, which are currently WIP and should be left untouched.**

## Hyperoptimization
When using the PREDICT toolbox for classification, you have to supply your hyperparameter optimization procedure here.

| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|scoring_method| See <http://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics>| Specify the optimization metric for your hyperparameter search.|
|test_size| float| Size of test set in the hyperoptimization cross validation, given as a percentage of the whole dataset.|
|N_iterations| integer| Number of iterations used in the hyperparameter optimization. This corresponds to the number of samples drawn from the parameter grid.|
|n_jobspercore| integer| Number of jobs assigned to a single core. Only used if fastr is set to true in the classfication.|

## FeatureScaling
Determines which method is applied to scale each feature.
| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|scale_feature| boolean | Determine if feature scaling is used|
|scaling_method| z_score, minmax| Determine the scaling method|

## SampleProcessing
Before performing the hyperoptimization, you can use SMOTE: Synthetic Minority Over-sampling Technique to oversample your data.
| Field                   | Possible values | Explanation     |
| ------------------------|:---------------:|:---------------:|
|SMOTE| boolean| Determine if to use SMOTE|
|SMOTE_ratio| float | Determine the ratio of oversampling. If 1, the minority class will be oversampled to the same size as the majority class|
|SMOTE_neighbours| integer| Number of neighbours used in SMOTE. This should be much smaller than the number of objects/patients you supply|

## FASTR_bugs
Currently, when using XNAT as a source, FASTR can only retrieve DICOM directories. We made a workaround for this for the images and segmentations, but this only works if all your files have the same name and extension. These are provided in this configuration part.

| Field                   | Possible values | 
| ------------------------|:---------------:|
|images | FILENAME.EXT| 
|segmentations | FILENAME.EXT| 

