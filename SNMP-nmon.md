# SNMP Setup
* sudo yum install net-snmp-utils
## Getting output from SNMP
* snmpwalk -OS -c 'Community String' -v2c 'Computer hostname' system
### To install on WEB01
* This will be the same as before