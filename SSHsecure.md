How to prevent root login via SSH on CentOS:
* type sudo vi /etc/ssh/sshd_config
* find "PermitRootLogin" and set it to "no" instead of "yes"
* save and quit vi
* thats it!
