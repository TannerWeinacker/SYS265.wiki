# Useful Commands
#### Getting information from a computer
* snmpwalk -OS -c 'Community String' -v2c 'Computer hostname' system
#### TCPDump
* sudo tcpdump -i ens192 port 161 -c10 -AAA
#### Find how much information is available
* snmpwalk -OS -c 'Community String' -v2c 'Computer hostname' | wc -l
#### Creat a backup
* sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd_conf.bak