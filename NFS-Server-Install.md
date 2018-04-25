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

Then chmod with open permissions for testing purposes.  Note, if you're worried about people moving directories around or changing data, you can lock them down at the root of each share to avoid the problem.
```
chmod -R 777 /var/nfsshare/
```
Next, we'll enable and start a number of nfs services.  Note, rcpbind and a few other services are not strictly necessary for nfs4, I'm throwing them in there because they won't hurt and you'll need them to verify the NFS shares using `showmount`

```
systemctl enable rpcbind
systemctl enable nfs-server
systemctl enable nfs-lock
systemctl enable nfs-idmap
systemctl start rpcbind
systemctl start nfs-server
systemctl start nfs-lock
systemctl start nfs-idmap
```

Finally, let's `cd` to our share directory:
```
cd /var/nfsshare/
```
Then we list the shares we are going to export and put them into `/etc/exports`, one of our NFS config files:

```
echo "/var/nfsshare/home_dirs *(rw,sync,no_all_squash)
/var/nfsshare/devstuff  *(rw,sync,no_all_squash)
/var/nfsshare/testing   *(rw,sync,no_all_squash)" >> /etc/exports
```
After changing configuration we restart the nfs server:
```
systemctl restart nfs-server
```

Then we'll install net-tools so we can use `ifconfig` to grab our internal ip address:

```
yum -y install net-tools
```
Use ifconfig to find your current internal ip.  You'll need it for the client install.