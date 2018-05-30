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

