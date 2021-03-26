## How to use the web application of Cockpit
* Go to the system you want and ssh into the system
* ssh tanner@10.0.5.234
* Go to the web browser and go to the following URL https://IP.Address:9090
* Or go to https://Hostname.domainname:9090
## How to add to a domain through cockpit
* Go to the overview and there should be an option "Domain" and enter the correct information to join the domain
## Adding Admin group to sudoers
* You need to be root
* You need to use visudo
* Visudo /etc/sudoers
* Or visudo /etc/sudoers.d/domain admins
* %tanner.local\Administrators    ALL=(ALL)      ALL
### If you want to add a single user
* tanner.weinacker-adm    ALL=(ALL)    ALL