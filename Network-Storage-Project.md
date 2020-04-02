**You will need four centos7 machines and two of them will need an additional disk**

CephDeploy (admin)

Ceph01 (has additional disk)(OSD,MGR)

Ceph02 (has additional disk)(OSD,MGR)

CephMonitor (mon)

**Installing ceph with yum**

**Go into /etc/hosts file with a text editor of your choice and add your four hosts**

10.0.5.17 CephDeploy (centos1)

10.0.5.18 Ceph01 (centos 2)

10.0.5.19 Ceph02 (centos 3)

10.0.5.20 CephMonitor (centos 4)

**Make sure you don't have time synchronization issues with ntp**

yum install ntp ntpdate ntp-doc -y

ntpdate us.pool.ntp.org

systemctl start ntpd

systemctl enable ntpd

systemctl status ntpd

**Add the same admin user on the nodes**

useradd cephadm  && echo "CephAdm@123#" | passwd --stdin cephadm
passwd cephadm "AdminCeph”

echo "cephadm ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/cephadm
chmod 0440 /etc/sudoers.d/cephadm

 sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
reboot

**Establishing passwordless login for Ceph Deploy**

Just hit enter for no passphrase and default directory
ssh-keygen

**Copy your key over to the rest of your nodes**

ssh-copy-id cephadm@ceph-compute01

ssh-copy-id cephadm@ceph-compute02

ssh-copy-id cephadm@ceph-monitor

**Add hosts and users as recommended **

vi ~/.ssh/config
Host Ceph01
   Hostname Ceph01
   User cephadm
Host Ceph02
   Hostname Ceph02
   User cephadm
Host CephMonitor
   Hostname CephMonitor
   User cephadm

**On CephDeploy Set firewall permissions**

sudo firewall-cmd --zone=public --add-port=80/tcp --permanent

sudo firewall-cmd --zone=public --add-port=2003/tcp --permanent

sudo firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent

sudo firewall-cmd --reload

**On Ceph01, Ceph02 Set firewall permissions do this on each one**

sudo firewall-cmd --zone=public --add-port=6800-7300/tcp --permanent 

sudo firewall-cmd --reload

**Set firewall on CephMonitor**

sudo firewall-cmd --zone=public --add-port=6789/tcp --permanent

sudo firewall-cmd --reload

**On CephDeploy**

sudo rpm --import 'https://download.ceph.com/keys/release.asc'

Wget https://download.ceph.com/rpm-mimic

**Enable EPEL repository**

sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

**Install the Ceph-deploy utility using the following yum command**

sudo yum update -y && sudo yum install ceph-deploy python2-pip  -y

**Create a directory with name “ceph_cluster“, this directory will have all Cluster configurations**

mkdir ceph_cluster

cd ceph_cluster/

**Now generate the cluster configuration by executing the ceph-deploy utility on ceph-admin node, we are registering ceph-monitor node as monitor node in ceph cluster. Ceph-deploy utility will also generate “ceph.conf” in the current working directory.**

ceph-deploy new ceph-monitor 

**I personally had errors upgrading pip and ceph-deploy fixed this**
**“sudo pip install --upgrade pip” and  “sudo pip install --upgrade ceph-deploy” fixed this**
**Update Ceph.conf with your public network**

[global]
fsid = b1e269f0-03ea-4545-8ffd-4e0f79350900
mon_initial_members = CephMonitor
mon_host = 10.0.5.20
auth_cluster_required = cephx
auth_service_required = cephx
auth_client_required = cephx
public network = 10.0.5.0/24
osd pool default size = 2

**After saving the file go to your home directory to deploy ceph to all your nodes Ceph will deploy one machine at a time this will take a few minutes when started**

Ceph-deploy install CephDeploy Ceph01 Ceph02 CephMonitor

**Navigate to the ceph_cluster directory here you will deploy initial monitor and collect keys**

ceph-deploy mon create-initial

**Execute “ceph-deploy admin” command to copy the configuration file from ceph-admin node to all ceph nodes so that one can use ceph cli command without specifying the monitor address.**

ceph-deploy admin ceph-controller ceph-compute01 ceph-compute02 ceph-monitor

**Install the Manager daemon from Ceph-admin node on Ceph Compute Nodes (OSD) **

ceph-deploy mgr create ceph-compute01 ceph-compute02

**Didnt work for me keyring problem**

solution - sudo ceph-authtool -C /etc/ceph/ceph.keyring

sudo ceph auth get client.admin -o /etc/ceph/ceph.client.admin.keyring

**This is where the extra disk come in clean them with zap then use osd create to add the disk to the Cluster do this for Ceph01 and Ceph02**

ceph-deploy disk zap Ceph01 /dev/sdb

ceph-deploy osd create --data /dev/sdb Ceph01

**Verify your Ceph cluster status from CephMonitor**

ssh cephadm@CephMonitor

sudo ceph health

sudo ceph -s
