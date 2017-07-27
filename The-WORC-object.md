# The WORC object

The WORC toolbox consists of one main object, the WORC object:

    import WORC
    network = WORC.WORC('somename')

It's attributes are split in a couple of categories. We will not discuss the WORC.defaultconfig() function here, which generates the default configuration, as it is listed in a separate page.

## Sources
There are numerous WORC attributes which serve as source nodes for the FASTR network. These are:

* images
* segmentations
* fastrconfigs
* semantics
* labels
* masks
* features
* metadata
* Elastix_Para

The WORC.configs() attribute contains the configparser files, which you can easily edit. The WORC.set() function saves these objects in a temporary folder and converts the filename into as FASTR source, which is then put in the WORC.fastrconfigs() objects. Hence you do not need to edit the fastrconfigs object manually.

The minimal input for a Radiomics pipeline consists of either images (plus a segmentation if you have not implemented an automatic segmentation tool) or features plus a label file (and a configuration, but you can just use the default one.

Each source should be given as a dictionary of strings corresponding to the source files. Each element should correspond to a single object, e.g. tumor, or patient. The keys are used to match the features to the label and semantics sources, so make sure these correspond to the label file. The values should refer to the actual source files corresponding to the FASTR formats, see <http://fastr.readthedocs.io/en/stable/fastr.reference.html#ioplugin-reference>.

You can off course have multiple images or ROIs per object, e.g. a liver ROI and a tumor ROI. This can be easily done by appending to the sources. For example:

    images1 = {'patient1': vfs://example/MR.nii, 'patient2': vfs://example/MR.nii}
    segmentations1 = {'patient1': vfs://example/tumor.nii, 'patient2': vfs://example/tumor.nii}
    segmentations2 = {'patient1': vfs://example/liver.nii, 'patient2': vfs://example/liver.nii}
    WORC.images.append(images1)
    WORC.images.append(images1)
    WORC.segmentations.append(segmentations1)
    WORC.segmentations.append(segmentations2)

**Note: you have to make sure the images and segmentation sources match in size.**

**Note: you have to supply a configuration file for each image or feature source you append. Thus, in above example, you need to append two configurations!**

### Images and segmentations
If you supply these, features will be computed within the segmentations on the images. They are read out using SimpleITK, which supports various image formates such as DICOM, NIFTI and MHD.

### Semantics
Semantic features are used in the PREDICT CalcFeatures tool. You can supply these as a .csv listing your features per patient. The first column should always be named "Patient" and contain the Patient ID. The other columns should contain a label for the feature and their values. For example:

| Patient   | Label1   | Label2  |
| ----------|:--------:|:-------:|
| patient1  | 1        | 0       |
| patient2  | 2        | 1       |
| patient3  | 1        | 5       |

### Labels
The labels are used in classification. For PREDICT, these should be supplied as a .txt file. Similar to the semantics, the first column should head "Patient" and contain the patient ID. The next columns can contain things you want to predict. Hence the format is similar to the semantics file.

## Masks (WIP)
WORC contains a segmentation preprocessing tool, called segmentix. This tool is still under heavy development. The idea is that you can manipulate your segmentation, e.g. using dilation, then use a mask to make sure it is still valid.

## Features
If you already computed your features, e.g. from a previous run, you can directly supply the features instead of the images and segmentations and skip the feature computation step. These should be stored in .hdf5 files matching the PREDICT CalcFeatures format.

## Metadata
This source can be used if you want to use tags from the DICOM header as features, e.g. patient age and sex. In this case, this source should contain a single DICOM per patient from which the tags that are read. Check the PREDICT.imagefeatures.patient_feature module for the currently implemented tags.

## Elastix_Para
If you have multiple images for each patient, e.g. T1 and T2, but only a single segmentation, you can use image registration to align and transform the segmentation to the other modality. This is done in WORC using Elastix <http://elastix.isi.uu.nl/>. In this source, you can supply a parameter file for Elastix to be used in the registration in .txt. format. **Note: WORC assume your segmentation is made on the first WORC.images source you supply. The segmentation will be alingned to all other image sources.**

## FASTR settings
There are two WORC attributes which contain settings on running FASTR. In WORC.fastr_plugin, you can specify which Execution Plugin should be used: see also <http://fastr.readthedocs.io/en/stable/fastr.reference.html#executionplugin-reference>. The default is the ProcessPollExecution plugin. The WORC.fastr_tempdir sets the temporary directory used in your run.

## Construction and execution commands
After supplying your sources, you need to build the FASTR network. This can be done through the WORC.build() command. Depending on your sources, several nodes will be added and linked. This creates the WORC.network() object, which is a fastr.network() object. You can edit this network freely, e.g. add another source or node. You can print the network with the WORC.network.draw_network() command.

Next, we have to tell the network which sources should be used in the source nodes. This can be done through the WORC.set() command. This will convert your supplied sources to source data and also creates the needed sink nodes. You can check these by looking at the created WORC.source_data_data and WORC.sink objects.

Finally, after completing above steps, you can execute the network through the WORC.execute() command.
