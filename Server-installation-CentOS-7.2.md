###### CONTENT OF THIS GUIDE ######

-  Intro
- A Server setup
- B Install FST prerequisites
- C Install latest version of FST
- D Setup FST demo database
- E Configure webserver 
- F Configure webproxy
- G Clean up and secure your installation


### Intro ###

FST can be installed on a single Linux server. We suggest virtual machines with at least512 MB RAM and 20 GB disk. Recommended operating systems are Ubuntu 16.0.4 LST and CentOS 7.2. 


For convenience we sometimes refer to material from other online tutorials, in particular these: 

https://help.github.com

https://www.digitalocean.com/community/tutorials

https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-centos-7. 

Note that our setup is a little different. FST use Python 3 and not Python 2. And we do currently use Sqlite instead of  Postgres.


_NOTE! Before installing FST on a public server, make sure you feel comfortable installing and 
running FST on your local development machine. See the separate guide for local FST installation._


### Part A - Server setup ###


This part describes how to setup a brand new server. 


1\. Check your root login

> ssh root@IP-OF-SERVER

If this is your first login, you will see something like this.

> The authenticity of host '123.123.123.123 (123.123.123.123)' can't be established.
> ECDSA key fingerprint is
> 79:95:46:1a:ab:37:11:8e:86:54:36:38:bb:3c:fa:c0.
> Are you sure you want to continue connecting (yes/no)?

Answer yes. Then change your root password.


2\. Create a new user

Login as root again and create the user 'fst'.

> ssh root@IP-OF-SERVER

> adduser fst 

> passwd fst

> gpasswd -a fst wheel

> logout

Remember the password of your new user, you will need it!

> ssh fst@IP-OF-SERVER

> logout


3\. Give password-less SSH access to your new user


It may be best to create a new SSH key. Here is how to do that: 

https://help.github.com/articles/checking-for-existing-ssh-keys/

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


Choose your SSH key and upload it from your local machine.


> ssh-copy-id ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER


You should now be able to log in without password.


> ssh -i YOUR_SSH_KEY fst@IP-OF-SERVER


4\. Disable root login by editing your server's SSH configuration 


> ssh -i YOUR_SSH_KEY root@IP-OF-SERVER

> vi /etc/ssh/sshd_config


Find the line: 	#PermitRootLogin yes 

Change it to: 	PermitRootLogin no

Save file. Then restart SSH and logout


> systemctl reload sshd

> logout 


5\. Check that your logins work as expected

This should fail! 

> ssh -i YOUR_SSH_KEY root@IP-OF-SERVER

This should work! 

ssh -i YOUR_SSH_KEY <FST-USER>@IP-OF-SERVER


Allowing root login is insecure. Using a dedicated user is safer. If something goes wrong setting up SSH access, more information can be found here:

https://www.digitalocean.com/community/tutorials/how-to-connect-to-your-droplet-with-ssh 

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7


### Part B - Install FST prerequisites ###


1\. Use the standard package manager to install 


> sudo yum -y update

> sudo yum -y install epel-release 

> sudo yum -y install nginx
 

2\. Install Python 3

Python 3 is the default Python on Ubuntu 16, but not yet on CentOS. 

We are using the way to install Python 3 described here: https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7.


> sudo yum -y install yum-utils

> sudo yum -y groupinstall development

> sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm

> sudo yum -y install python35u-3.5.2

> python3.5 -V  # currently returns "Python 3.5.2"


3\. Install support for Python virtualenv


A virtualenv is a Python-specific sandbox for your application dependencies. Installing inside a virtualenv is recommended way for Python web applications. 

> sudo yum -y install python35u-pip

> sudo yum -y install python35u-devel

4\. Create a virtualenv for FST. Call it 'fst'.

> sudo yum -y install python-virtualenvwrapper

> export WORKON_HOME=~/.virtualenvs

> source /usr/bin/virtualenvwrapper.sh


5\. Activating and deactivating your virtualenv

Note! All FST-specific commands will only work inside your virtualenv. 

Activate the virtualenv with this command. The prompt automatically changes to show you the current virtualenv. 

> [fst@fst-server py_env]$ workon fst

> (fst) [fst@fst-server py_env]$ python

> Python 3.5.2 


Use this command to exit your virtualenv.

> (fst) [fst@fst-server py_env]$ deactivate

> [fst@fst-server py_env]$ python

> Python 2.7.5


Logout from your server. If you have snapshot facilites, this is a good time to backup your work.

### Part C - Install the latest version of FST ###

1\. Fetch the latest version of FST from Github

Currently the latest version is the develop branch of https://github.com/kamidev/autobuild_fst.git. This will change in later versions of this document.

> export FST_REPO=https://github.com/kamidev/autobuild_fst.git

> git clone $FST_REPO fst

> cd fst

> git checkout develop  # This will be unnecessary later


2\. Install dependencies.

> workon fst

> pip install --upgrade pip

> pip install -r requirements.txt

3\. Check that Django was installed

> python manage.py


You should now see a list of commands from Django.


### Part D - Setup FST demo database ###

1\. Run simple test suite

> source ~/py_env/fst/bin/activate

> cd fst

> python manage.py test


2\. Patch some Swedish translations

> cp -r deploy/dj10_translation_fix/LC_MESSAGES/ /home/fst/py_env/fst/lib/python3.5/site-packages/django/contrib/admin/locale/sv


3\. Run tests again

> python manage.py test

4\. Install FST demo database

> ./deploy/reset_testdb.sh


### Part E - Webserver configuration ###

1\. Try running FST with development webserver

> python manage.py runserver IP-OF-YOUR-SERVER:8000

You should see something like this...

> Performing system checks...

> System check identified no issues (0 silenced).

> November 02, 2016 - 13:36:00

> Django version 1.10.2, using settings 'fst_web.settings'

> Starting development server at IP-OF-YOUR-SERVER:8000/


Open ”http://<IP-OF-YOUR-SERVER>:8000” with a web browser. You will probably see an error message.

> You may need to add <IP-OF-YOUR-SERVER> to ALLOWED_HOSTS.

2\. Fix error message by adding your IP-address to the right config file.

> vi fst_web/demo_settings.py

Find the line with 'ALLOWED_HOSTS' and replace 'xxx.xx.xxx.xxx' with your ip-address. 


3\. Try running FST with production server Gunicorn

Gunicorn is a production web server that works well with Django.

> gunicorn --bind IP-OF-YOUR-SERVER:8000 fst_web.wsgi:application

Open ”http://IP-OF-YOUR-SERVER:8000” with a web browser and login as ’admin’.
If everything looks good, then hit crtl-C and return to the terminal.

4\. Create systemd file to run FST as a service
 
Copy the default version of this file to the right place
> cd ~/fst/
> sudo cp  deploy/gunicorn/gunicorn.service /etc/systemd/system/gunicorn.service

Make sure the path to FST inside this file match your installation
> sudo vi /etc/systemd/system/gunicorn.service

Start this service. Also make it restart at boot. 

> sudo systemctl start gunicorn
> sudo systemctl enable gunicorn

Now FST is running but not yet visible on the Internet.


### Part F - Webproxy configuration ###

The file ”/etc/nginx/nginx.conf” can be used to configure external web traffic. 

1\. Replace default nginx configuration with FST-specific file

> cd ~/fst

> sudo cp /etc/nginx/nginx.conf nginx.conf.bak

> sudo cp  deploy/nginx/nginx.conf /etc/nginx/nginx.conf

1\. Configure nginx

> sudo vi /etc/nginx/nginx.conf

Find this part:


    server {
            listen 80;
            server_name xx.sxx.xsx.xxx;


Replace ”xx.xxx.xsx.xxx” with YOUR_IP_ADDRESS and save the file.


3\. setup some necessary permissions

> sudo usermod -a -G fst nginx

> chmod 710 /home/fst

4\. Test your nginx configuration

> sudo nginx -t

4\. Start FST as service and also enable restart at boot:

> sudo systemctl start nginx

> sudo systemctl enable nginx

Go to YOUR_IP_ADDRESS with a webbrowser - you should now see FST!

5\. Configure DNS

_If you want to use your domain name instead of an IP address, you must also configure DNS. The exact steps depend on your hosting provider and we cannot provide them here. However, here is an example of a typical procedure: 
_https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean_


### Part G - Clean up and secure your installation ###


It’s probably easiest to get FST up and running before performing these additional steps.


Instructions for configuring firewall, timeserver and swap file: 
https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-centos-7-servers



