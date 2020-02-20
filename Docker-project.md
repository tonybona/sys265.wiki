https://doc.owncloud.com/server/10.4/admin_manual/installation/docker/#installation-on-a-local-machine
I followed the official documentation for a docker-compose installation

mkdir owncloud-docker-server

cd owncloud-docker-server

wget https://raw.githubusercontent.com/owncloud/docs/master/modules/admin_manual/examples/installation/docker/docker-compose.yml

I modified the user name and passwords for all MariaDB and OwncloduDB in the file https://github.com/tonybona/sys265/blob/master/docker01/docker-compose.yml



docker-compose up -d