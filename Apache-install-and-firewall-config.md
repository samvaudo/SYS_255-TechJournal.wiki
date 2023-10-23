To install apache as a website, first type the commands as follows in sudo:

`yum install -y httpd`

This installs the httpd service. Then by using the next commands,

`systemctl enable httpd`

and

`system start httpd`

The system should be up and running, however, the service isn't enabled by default. To enable, simply enter the following commands in sudo

`firewall-cmd --add-service=http --permanent`

and

`firewall-cmd --add-service=https --permanent`

After this, accessing the webpage by system name will pull up a welcome filler page. To remove that page, simply remove the page mentioned in the "For admins" section

After that, you can add custom html and php files at `/var/www/html`

Other than getting the web server connected to both the internet and the other systems, this process was very easy and straightforward.
