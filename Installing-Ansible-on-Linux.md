# How to install
* you only need to install once on the controller system
* sudo apt install ansible sshpass python3-paramiko
* To check do ansible --version
# If you want to do this on multiple machines follow below
## Next make a new file in /etc/sudoers.d/
* make a file names sys265
* In the file enter in "username       ALL=(ALL)     NOPASSWD: ALL
## Next Generate a ssh key
* ssh-keygen
* then transfer the key over to the other machine by
* ssh-copy-id -i ~/.ssh/mykey user@host
* [SSH-copy](https://www.ssh.com/ssh/copy-id)
## On the controller system
* Make new directories ansible/roles
* put the hostname of the machines in a txt file in the ansible directory
