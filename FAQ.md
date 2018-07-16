# FAQ

**Q:** I get an error similar to:

``
OSError: [Errno 13] Permission denied: '/home/worc/.fastr/logs'
``

**A:** The .fastr folder is used by fastr for things as configuration and logging. You (WORC during installation) probably created the folder with only admin rights. Hence either run your WORC scripts as an admin, or use the following to change the rights so all users can read and write to the folder:

``
sudo chmod -R 777 /home/worc/.fastr
``
