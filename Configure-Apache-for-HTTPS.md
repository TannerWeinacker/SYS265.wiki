## Setup
* Copy the cert and the private key into the correct location
* Web Server certificate: /etc/pki/tls/certs
* Web server private key: /etc/pki/tls/private

### Install mod-ssl
* yum -y install mod_ssl

### update the ssl.conf
* vi /etc/httpd/conf.d/ssl.conf
* Make sure that the SSLCertificateFile is correct and the SSLCertificateKeyFile
* Allow port 443 through the firewall
* Restart httpd and reload the firewall 