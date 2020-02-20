https://doc.owncloud.com/server/10.4/admin_manual/installation/docker/#installation-on-a-local-machine
I followed the official documentation for a docker-compose installation

mkdir owncloud-docker-server

cd owncloud-docker-server

wget https://raw.githubusercontent.com/owncloud/docs/master/modules/admin_manual/examples/installation/docker/docker-compose.yml

cat << EOF > .env
OWNCLOUD_VERSION=10.4
OWNCLOUD_DOMAIN=localhost
ADMIN_USERNAME=anthony
ADMIN_PASSWORD=CatAllergy11
HTTP_PORT=8080
EOF

docker-compose up -d