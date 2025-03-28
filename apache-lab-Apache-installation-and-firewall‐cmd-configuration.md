to install apache I used sudo yum install httpd -y.
when configuring apache i used the following commands
- sudo firewall-cmd --permanent --add-service=http
- sudo firewall-cmd --permanent --add-service=https
- sudo firewall-cmd --reload
- 
