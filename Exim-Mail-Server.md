We'll configure the exam mail server so we can send mail to ourselves.  

Spin up a micro with Centos7 running on it.  

```
yum install exim mailx
```


Configure ssl certificates:

```
mkdir /root/SSL/mail.mydomain.com -p
cd /root/SSL/mail.mydomain.com
openssl req -nodes -x509 -newkey rsa:2048 -keyout mail.mydomain.com.key -out mail.mydomain.com.crt -days 365
cp mail.mydomain.com.key mail.mydomain.com.crt /etc/ssl/

```
Note: the above openssl command will prompt for input.  This can be automated by supplying the state, city, and so on in your arguments.

Copy your exam file to .orig

```
cp /etc/exim/exim.conf{,.orig}
```
Then open the exim config file: `vim /etc/exim/exim.conf`

Follow this tutorial to configure exim: [https://www.rosehosting.com/blog/setup-a-mailserver-with-exim-and-dovecot-on-a-centos-7-vps/](https://www.rosehosting.com/blog/setup-a-mailserver-with-exim-and-dovecot-on-a-centos-7-vps/)

(You'll have to scroll down to where it has you edit the exam file)

When you're done, start exim: `systemctl start exim` and then make sure it's running with `systemctl status exim`.

If it is not running, pay attention to the error, it should give you a line number where your configuration isn't working.  If it is a line you added, take it out.  You can also use `sdiff exim.conf exim.conf.orig` to see where you have changed the file.

When you have exim running, configure and start dovecot, per the tutorial.


To test: `echo "test" | /usr/sbin/exim -v nicolebade@mydomain.com`  where nicolebade@mydomain.com is your gcloud user, you should see exam working to deliver the message.   It won't go through because of port blockage, but you'll be able to see it in the output of your command.  

if you tail `/var/log/exim/main.log` you should see the mail attempting to be sent and timing out:

```
018-05-30 21:52:31 1fO91D-0000aA-5q == nicolebade@localhost R=localuser T=local_delivery def
er (-1): maildir_format requires "directory" to be specified for the local_delivery transport
2018-05-30 21:52:46 1fO8xL-0000ZL-MH H=mail.mydomain.com [65.254.254.52] Connection timed out
2018-05-30 21:52:47 1fO8tF-0000XZ-UR H=mail.mydomain.com [65.254.254.53] Connection timed out
2018-05-30 21:53:03 1fO8xd-0000ZR-Ec H=mail.mydomain.com [65.254.254.51] Connection timed out
2018-05-30 21:54:53 1fO8xL-0000ZL-MH H=mail.mydomain.com [65.254.254.51] Connection timed out
2018-05-30 21:54:54 1fO8tF-0000XZ-UR H=mail.mydomain.com [65.254.254.54] Connection timed out
2018-05-30 21:54:54 1fO8tF-0000XZ-UR == nicolebade@mydomain.com R=dnslookup T=remote_smtp def
er (110): Connection timed out
2018-05-30 21:55:11 1fO8xd-0000ZR-Ec H=mail.mydomain.com [65.254.254.54] Connection timed out
```

Complete this assignment by automating your build of the mail server.  If you need help, don't hesitate to ask.  Note that "wgeting" exim and dovecot config files is fine to complete the configuration.