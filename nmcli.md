## How to set an ip address using nmcli
* nmcli con mod ens192 ipv4.addresses 10.0.5.234/24
## To reset the ip address
* ifdown ens192
* ifup ens192