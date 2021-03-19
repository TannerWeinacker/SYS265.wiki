### How to install
## Useful commands for ssh
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType 'Automatic'
## Setting Powershell as default when SSH into windows
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
* New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
## Using ansible
* For this you will be using the same controller that you have been using in the past
* You will want to make a category for this in the inventory.txt and then put the host name under that
## Useful command
* ansible windows -i inventory.txt -m win_ping -u tanner.weinacker-amd@tanner.local --ask-pass

