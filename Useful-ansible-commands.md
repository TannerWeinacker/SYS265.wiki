# Useful Commands
* inventory.txt is the file used to hold the hostnames for ansible in this example
* ansible --version
* ansible all -a id -i inventory.txt
* ansible all -m ping -i inventory.txt
* ansible-galaxy install *blank* -p roles/
* ansible-playbook -i inventory.txt roles/blank.yml