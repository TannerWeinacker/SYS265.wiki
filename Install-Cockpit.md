### Installing Cockpit on Centos 8
* sudo dnf install cockpit -y
### Installing Cockpit on Centos 7 
* sudo yum install cockpit -y
## Cockpit seutp
* systemctl start cockpit.socket
* systemctl enable --now cockpit.socket
* firewall-cmd --add-service=cockpit
* firewall-cmd --reload
* systemctl status cockpit.socket