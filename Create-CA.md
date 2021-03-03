## Commands you will need

* cd /etc/pki/CA
* touch index.txt
* echo 1000 > serial

## Generating CA private Key
* openssl genrsa -des3 -out private/cakey.pem 2048

## Create CA certificate
* openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem
* use skiff101 for ON OU and Common name

## On the Web server created before
* openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr
* We do not need any of the extra stuff
* Next we will need to SCP the csr file to the CA Server

## Back on the CA server
* openssl ca -out websrv.crt -infiles websrv.csr
* SCP the crt back to the web server