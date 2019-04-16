# FAQ

**Q:** I get an error similar to:

``
OSError: [Errno 13] Permission denied: '/home/worc/.fastr/logs'
``

**A:** The .fastr folder is used by fastr for things as configuration and logging. You (WORC during installation) probably created the folder with only admin rights. Hence either run your WORC scripts as an admin, or use the following to change the rights so all users can read and write to the folder:

``
sudo chmod -R 777 /home/worc/.fastr
``

**Q:** I get an error similar to:

``
ImportError: [joblib] Attempting to do parallel computing without protecting your import on a system that does not support forking. To use parallel-computing in a script, you must protect your main loop using "if name == 'main'". Please see the joblib documentation on Parallel for more information
``

**A:** This is a known issue with Joblib under Windows, see also [here](https://github.com/scikit-learn-contrib/hdbscan/issues/22). This occurs in the computation of the Gabor features in PREDICT. In order to solve this, set the number of cores to use to 1 through the ```config['General']['Joblib_ncores']``` field.
