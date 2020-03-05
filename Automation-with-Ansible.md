controller
"adduser deployer"
"usermod -aG sudo deployer"
"su - deployer"
created rsa key pair "ssh-keygen -t rsa -C "sys265" saved pair in default file (just hit enter) gave it a password
copied sshid to ansible 1 and 2 "ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-anthony"
https://ubuntu.com/blog/ubuntu-bionic-netplan
