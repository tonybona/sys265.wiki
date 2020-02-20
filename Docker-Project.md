
https://doc.owncloud.com/server/10.4/admin_manual/installation/docker/#installation-on-a-local-machine
I followed the official documentation for a docker-compose installation

**I first created a new directory and changed into it**

mkdir owncloud-docker-server

cd owncloud-docker-server

**I then downloaded the OwnCloud docker-compose.yml and modified it so that MariaDB and OwnCloud were no longer using default usernames and passwords**

wget https://raw.githubusercontent.com/owncloud/docs/master/modules/admin_manual/examples/installation/docker/docker-compose.yml

**My compose file** https://github.com/tonybona/sys265/blob/master/docker01/docker-compose.yml

**I created the environment configuration file with cat**

**The offcial documentation is not currently correct here as they changed it for an upcoming release so I had to change to the current latest version 10.3 rather than the future one which will be 10.4**
 
**I also changed the default admin username and password**

cat << EOF > .env

OWNCLOUD_VERSION=10.3

OWNCLOUD_DOMAIN=localhost

ADMIN_USERNAME=anthony-adm

ADMIN_PASSWORD=CatAllergy11

HTTP_PORT=8080

EOF 

**Finally I ran docker compose up with the detached option**

docker-compose up -d

**Once it was up I was able to login and access my file storage and OwnCloud's market which worked like an app store in there I found and added two factor authentication**



