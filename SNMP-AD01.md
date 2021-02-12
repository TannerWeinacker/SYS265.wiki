# SNMP Setup
* Add or remove a service
* Select SNMP
#### Install on MGMT01
* The same thing just make sure you are installing remote administration features
## Changing Firewall rules
* Right click on ad01 and open a remote powershell session
* Enter the following command: Set-NetFirewallRule -DisplayGroup "Remote Event Log management" -Enabled True
## Adjusting SNMP service
* Go to computer management
* Select Services and Applications
* Select Services and find SNMP
* Go to the security tab in the properties
* Add accepted community names (This will be your community string set earlier)
* Add the hostname you would like to accept packets from
* Restart the service