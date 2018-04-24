To begin, we'll install nfs-utils:
```

yum install -y nfs-utils
```

Then, we'll create a directory structure called nfsshare.  This will contain all the directories we are going to share out to our clients:
```
mkdir /var/nfsshare
mkdir /var/nfsshare/devstuff
mkdir /var/nfsshare/testing
mkdir /var/nfsshare/home_dirs
```

Then chmod with open permissions for testing purposes.  Note, if you're worried about people moving directories around or changing data, you can lock them down at the root of nfsshare to avoid the problem.
```
chmod -R 777 /var/nfsshare/
```

systemctl enable rpcbind
systemctl enable nfs-server
systemctl enable nfs-lock
systemctl enable nfs-idmap
systemctl start rpcbind
systemctl start nfs-server
systemctl start nfs-lock
systemctl start nfs-idmap
cd /var/nfsshare/

echo "/var/nfsshare/home_dirs *(rw,sync,no_all_squash)
/var/nfsshare/devstuff  *(rw,sync,no_all_squash)
/var/nfsshare/testing   *(rw,sync,no_all_squash)" >> /etc/exports

systemctl restart nfs-server
#install net tools to get ifconfig
yum -y install net-tools
```
# use ifconfig to find your IP address, you will use this for the client.
