Adding a sudo user is almost the same as centos

adduser username

usermod -aG sudo username

When configuring the files nano gave me trouble as it didn't have easy indentation builtin which is important for yaml syntax so i ended up using vi to config yaml which indents on its own

same file path as centos for disabling root ssh etc/ssh/sshd_config 

To change host name use 

sudo hostnamectl set-hostname docker01-anthony, check it with hostnamectl


Syntax for repositories is especially important I miss configured the repository to docker I had to go into apt in order to continue as even when I added the correct one the typo still took the lead so I went into this file and deleted the incorrect repository info manually "sudo vi /etc/apt/sources.list"

netplan - Netplan is tool for configuring networks on a linux system it is used with command line and reads its config from a yaml file 

https://docs.docker.com/engine/reference/commandline/system_prune/ docker system prune for cleaning up volumes

yaml - Yaml is a language that wants to be the most human readable solution to data structuring languages by learning from established languages and providing familiarity 

docker compose install https://docs.docker.com/compose/install/  info https://linuxhint.com/beginners_guide_docker_compose/
