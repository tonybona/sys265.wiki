Adding deployer to controller01-anthony ansible01-anthony ansible02-anthony
"adduser deployer"
"usermod -aG sudo deployer"
"su - deployer"

I configured network by going to "/etc/netplan/50-cloud-init.yaml" with vi

created rsa key pair "ssh-keygen -t rsa -C "sys265" saved pair in default file (just hit enter) gave it a password

copied sshid to ansible 1 and 2 "ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-anthony"
"eval  $(ssh-agent)" to check if its working

"ssh-add -t 14400" gives access for 14400 seconds for machines with the corresponding public key
this allowed for pass-wordless login

made a directory for ansible in the deployer home directory "mkdir -p ansible/roles"

created inventory.txt file which will be read for host information I put ansible01-anthony and 2 in the file on their own lines

I ran a commands on both hosts with ansible "ansible all -m ping -i inventory.txt"
Next I added a tag to ansible01-anthony "[webmin]"

Ansible allows you to add roles I installed one role webmin "ansible galaxy install semuadmin.webmin -p roles/"

Next I tried to find my own on Ansible Galaxy trying and troubleshooting with a few and failing to get them working I skipped the deliverables related to this for now

**windows**

I went onto powershell to prepare it be controlled by ansible "wget https://raw.githubusercontent.com/ansible/ansible/devel/exampes/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1"

then "ls .\ansible.ps1"

Make sure to be in adimistraitor powershell for this part

"Unblock-file .\ansible.ps1"

".\ansible.ps1 -Verbose"

After this I went back into putty to update inventory.txt

I added [windows] to ansible01-anthony and added mgmt01-anthony with [windows:vars]

under vars 

ansible_user=anthony.bonacorsi-adm@anthony.local

ansible_connection=winrm

ansible_winrm_server_cert_validation=ignore

ansible_winrm_port=5986

after saving inventory.txt I ran the windows ping pong "ansible windows -i inventory.txt -m win_ping --ask-pass"

Now that windows was up I could use win_chocolatey by creating windows_software.yml

Inventory https://github.com/tonybona/sys265/blob/master/controller01/inventory.txt

**playbooks**

webmin https://github.com/tonybona/sys265/blob/master/controller01/webmin.yml

window https://github.com/tonybona/sys265/blob/master/controller01/windows_software.yml


