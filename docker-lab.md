Adding a sudo user is almost the same as centos

adduser username

usermod -aG sudo username

use vi to config yaml makes indentation much easier
netplan - https://netplan.io/examples

same file path as centos for disabling root ssh etc/ssh/sshd_config 

To change host name use 

sudo hostnamectl set-hostname docker01-anthony, check it with hostnamectl


I miss configured the repository to docker I had to go into apt in order to continue as even when I added the correct one the typo still took the lead so I went into this file and deleted the incorrect repository info manually "sudo vi /etc/apt/sources.list"

netplan - https://netplan.io/examples
yaml - https://docs.saltstack.com/en/master/topics/troubleshooting/yaml_idiosyncrasies.html

docker compose install https://docs.docker.com/compose/install/  info https://linuxhint.com/beginners_guide_docker_compose/
