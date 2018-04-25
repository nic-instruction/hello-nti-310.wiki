
ssh into your client (ubuntu machine).  It should already have LDAP installed on it.  If it doesn't, then please install and configure the LDAP client.

Install the nfs client:
```
apt-get install nfs-client
```

Use the `showmount` command to see the available mounts on your nfs server:
```
showmount -e $ipaddress # where $ipaddress is the ip of your nfs server
```
Then make a mount point for the 'testing' nfs share
```
mkdir /mnt/test 
```
When you're done, echo your mount/share configuration into the fstab file, which will mount the share on reboot.
NOTE: you should use _your_ NFS server ip address not 10.128.0.4.
```
echo "10.128.0.4:/var/nfsshare/testing        /mnt/test       nfs     defaults 0 0" >> /etc/fstab
```
When you're done, execute a `mount -a` to mount all the shares in your fstab file.  

Test by cding to `/mnt/test ` and then su'ing to one of your ldap users, for example: soconner. `su soconner` then, touch a file `touch testing`.  When you perform an `ls -l`, you should see the user you su'ed to as the owner of the file and the ldap group you added them to as the group owner of the file.  To make sure this works across systems, spin up a second client machine and install the ldap client and the nfs client on the server.  Change directory to /mnt/test and perform an `ls -l`.  You should see the same permissions as your first client.


Useful video: [https://www.youtube.com/watch?v=c3dL0ULEH-s&t=6s](https://www.youtube.com/watch?v=c3dL0ULEH-s&t=6s).  Note: the install commands may differ, please use the commands in this wiki.
