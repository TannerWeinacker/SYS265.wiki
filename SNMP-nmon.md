# SNMP Setup
* sudo yum install net-snmp-utils
## Customizing snmp.conf
* First make a backup of the conf file
* sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd_conf.bak
* Next sudo nano the backup file
* Enter in the following
* com2sec myNetwork 10.0.5.0/24 'Community String'
* group myROGroup v2c myNetwork
* view all included .1 80
* access myROGgroup "" any noauth exact all none none
## Getting output from SNMP
* snmpwalk -OS -c 'Community String' -v2c 'Computer hostname' system
### To install on WEB01
* This will be the same as before