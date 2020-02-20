Adding a sudo user is almost the same as centos
adduser username

usermod -aG sudo username

use vi to config yaml makes indentation much easier
netplan - https://netplan.io/examples

etc/ssh/sshd_config same as centos for disabling root ssh

change host name with sudo hostnamectl set-hostname docker01-anthony, check it with hostnamectl

docker intall guide https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04

I miss configured the repository to dcoker I had to go into apt in order to contiue as even when I added the correct one the typo still took the lead so "sudo vi /etc/apt/sources.list"

netplan - https://netplan.io/examples
yaml - https://docs.saltstack.com/en/master/topics/troubleshooting/yaml_idiosyncrasies.html

docker compose install https://docs.docker.com/compose/install/  info https://linuxhint.com/beginners_guide_docker_compose/
