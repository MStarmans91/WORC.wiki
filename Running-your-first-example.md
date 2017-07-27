# Running your first example

On this page, we will walk you through the example.py file which you can use as a first example.

We start with a simple example: a two-class problem in which you have images, segmentations and labels for some patients. We will start by initializing the WORC object. This object is build on top of the FASTR <http://fastr.readthedocs.io> toolbox and will use many of its utilities.


    import WORC
    network = WORC.WORC('example')

The name you give to the network, in this case 'example', will be used in the output of the network. Next, we need to tell WORC where your sources, in this case images, segmentations and labels, are located. This can be through any of the FASTR IO plugins available. Let's say your images are located on an XNAT, in which case we will use the XNAT plugin:

    network.images.append('xnat://xnat.example.nl/search?project=projectid&subjects=subject[0-9][0-9][0-9]&experiments=*_LIVER&scans=T2W&resources=NIFTI&insecure=true')

Most plugins can accept search strings or wildcards as we did here. This specific string will go the the XNAT hosten on "xnat.example.nl", look for a project called "projectid", take all subjects with names from "subject000" to "subject999" and pick those which have an experiment ending with _Liver which contains a T2W scan with a NIFTI file.

For the segmentations, we will use the VirtualFileSystemRegex plugin. This makes use of the mounts listed in your ~/.fastr/config.py file:

    network.segmentations.append('vfsregex://examplemount/somedir/.*.nii')

The plugin will add all NIFTI's in somedir in the mount "examplemount". Hence in this case, "examplemount" should be in your config file.

The labels are just a single file, hence we use the normal VFS plugin for this:

    network.labels.append('vfs://mount/somedir/labels.txt')

The last thing we need is a configuration to tell WORC which settings and parameters should be used. Let's say we want to use all the default parameters, but use a Random Forest (RF) classifier instead of the default support vector machine. The default configuration is actually a configparser dict, which we can easily edit:

    config = network.defaultconfig()
    config['Classification']['classifier'] = 'RF'
    network.configs.append(config)

Next, we first tell WORC to build the nodes needed for your run. Then, we let WORC convert your supplied sources to the nodes by the "set" command. Finally, we execute the network:

    network.build()
    network.set()
    network.execute()

Your results will be located in the "output" mount.
