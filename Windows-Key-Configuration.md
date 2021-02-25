### Windows Key Configuration
* At the end of the setup, you will be prompted for a key pair
* Create a new key pair and name it however you would like
* Make sure to download that keypair
* Once downloaded you will need to edit the permissions settings before being allowed to SSH in
### Change Permission Settings
* Right-click on the key and select properties
* Go to the security tab and select advanced
* Here you will want to disable inheritance and remove all inheritance
* Also make sure you change the owner of this to your account
* After selecting apply you now should be able to ssh in by using this command
* ssh ec2-user@"IP ADDRESS" -i /FILE LOCATION/FILE