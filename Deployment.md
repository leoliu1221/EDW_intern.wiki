1.1. Install mod_wsgi
apt-get install libapache2-mod-wsgi
or
pkg_add -r mod_wsgi
or 
https://code.google.com/p/modwsgi/wiki/InstallationOnWindows if we have windows server
1.2 Install python 2.7 -- just make sure you have pip installed. We are going to need pip in step 3. 

2. cd into  /var/www/ folder on server and git clone https://github.com/leolincoln/EDW_intern.git
3. cd into EDW_intern  and then use pip install -r requirements.txt  #this step we are installing the python package system wide for easy usage. 
4. follow along this:http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/#installing-mod-wsgi

for detail of 3: 
4.1: modify the apache configuration file. 
If not windows machine, then 
<VirtualHost *>
    ServerName example.com

    WSGIDaemonProcess yourapplication user=user1 group=group1 threads=5
    WSGIScriptAlias / /var/www/EDW_intern/api.wsgi

    <Directory /var/www/EDW_intern>
        WSGIProcessGroup EDW_intern
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>
</VirtualHost>

if windows then:
<VirtualHost *>
        ServerName example.com
        WSGIScriptAlias / C:\yourdir\api.wsgi
        <Directory C:\yourdir>
                Order deny,allow
                Allow from all
        </Directory>
</VirtualHost>

