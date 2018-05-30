We'll configure the exam mail server so we can send mail to ourselves.  

Spin up a micro with Centos7 running on it.  

```
yum install exim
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


