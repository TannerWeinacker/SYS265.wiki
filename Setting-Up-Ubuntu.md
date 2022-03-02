## Setting Up Ubuntu
* You will need to go to /etc/netplan
* Edit 00-installer-config.yaml
## How to setup the network
* [Good Link to Reference](https://ubuntu.com/server/docs/network-configuration)
* You will need to specify the address, gateway4, nameservers (search, addresses) and make sure you have the correct format
* sudo netplan apply
## Hostname
* sudo hostnamectl set-hostname "Insert Hostname Here"
## Adding a sudo user
* adduser username
* usermod -aG sudo username
* If the user was made in the bin/sh make sure to change this. This will allow you to use arrow keys and other useful things
* sudo chsh -s /bin/bash username
## Ssh pub key loggin
Take your public key from 