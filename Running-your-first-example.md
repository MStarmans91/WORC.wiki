# Running your first example

On this page, we will walk you through the example.py file which you can use as a first example.

We start with a simple example: a two-class problem in which you have images, segmentations and labels for some patients. We will start by initializing the WORC object. This object is build on top of the FASTR <http://fastr.readthedocs.io> toolbox and will use many of its utilities.


    import WORC
    network = WORC.WORC('example')

The name you give to the network, in this case 'example', will be used in the output of the network. 

## Sources
Next, we need to tell WORC where your sources are located. A minimal example is using images, segmentations and labels from a training dataset (e.g. you do not have a separate training and test dataset). This can be through any of the FASTR IO plugins available. We will demonstrate a couple of examples.

IMPORTANT NOTE: Supply your sources per patient always as a dictionary with the name of the patient as the key. These keys are used to match files to each other and to match the labels you supply to the images. Suppose your patientclass.txt file you supplied as source for labels looks like this:

| Patient   | Label1   | Label2  |
| ----------|:--------:|:-------:|
| patient1  | 1        | 0       |
| patient2  | 2        | 1       |
| patient3  | 1        | 5       |

Then your source should look something like this:

    images_train = {'patient1': 'source1.nii.gz', 'patient2': 'source2.nii.gz', ...}
    segmentations_train = {'patient1': 'seg1.nii.gz', 'patient2': 'seg2.nii.gz', ...}
 
Let's say your images are located on an XNAT, in which case we will use the XNAT plugin:

    network.images_train.append('xnat://xnat.example.nl/search?project=projectid&subjects=subject[0-9][0-9][0-9]&experiments=*_LIVER&scans=T2W&resources=NIFTI&insecure=true')

Most plugins can accept search strings or wildcards as we did here. This specific string will go the the XNAT hosten on "xnat.example.nl", look for a project called "projectid", take all subjects with names from "subject000" to "subject999" and pick those which have an experiment ending with _Liver which contains a T2W scan with a NIFTI file.

For the segmentations, we will use the VirtualFileSystem plugin. This makes use of the mounts listed in your ~/.fastr/config.py or ~/.fastr/config.d/WORC_config.py file:

    network.segmentations.append({'patient1': 'vfs://examplemount/seg1.nii.gz', 'patient2': 'vfs://examplemount/seg2.nii.gz', ...})

Hence in this case, "examplemount" should be specified in your config file.

The labels are just a single file, hence we use the normal VFS plugin for this:

    network.labels_train.append('vfs://mount/somedir/labels.txt')

The last thing we need is a configuration to tell WORC which settings and parameters should be used. Let's say we want to use all the default parameters, but use a Random Forest (RF) classifier instead of the default support vector machine. The default configuration is actually a configparser dict, which we can easily edit:

    config = network.defaultconfig()
    config['Classification']['classifier'] = 'RF'
    network.configs.append(config)

Next, we first tell WORC to build the nodes needed for your run. Then, we let WORC convert your supplied sources to the nodes by the "set" command. Finally, we execute the network:

    network.build()
    network.set()
    network.execute()

Your results will be located in the "output" mount.
