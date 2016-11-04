
## FST installation on external server (CentOS 7.2) ##


###### CONTENT OF THIS GUIDE ######

-  Intro
- A Server setup
- B Install FST prerequisites
- C Install latest version of FST
- D Setup FST demo database
- E Configure webserver 
- F Configure webproxy
- G Clean up and secure your configuration


### Intro ###

FST can be installed on a single Linux server. We suggest virtual machines with at least512 MB RAM and 20 GB disk. Recommended operating systems are Ubuntu 16.0.4 LST and CentOS 7.2. 

NOTE! Before installing FST on a public server, make sure you feel comfortable installing and 
running FST on your local development machine. See the separate guide for local FST installation.

For convenience, we sometimes refer to material from other online installation tutorials. In particular, these were useful:
[https://www.digitalocean.com/community/tutorials]
[https://help.github.com/articles/]

### Part A - Server setup ###

1. Check your root login

> ssh root@YOUR-NEW-FST-SERVER

Follow the instructions and accept the new connection. Change your password on first login. 

2. Login using SSH keys

For testing purposes it’s probably best to create a new SSH key.

Step-by-step instructions for creating SSH keys:
https://help.github.com/articles/checking-for-existing-ssh-keys/
https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

Then do this from your local machine:
> ssh-copy-id ssh -i <YOUR_SSH_KEY> root@<IP-OF-YOUR-FST-SERVER>

SSH login should now work without password.
> ssh -i <YOUR_SSH_KEY> root@<IP-OF-YOUR-FST-SERVER>

If something goes wrong, check more detailed instructions: 
https://www.digitalocean.com/community/tutorials/how-to-connect-to-your-droplet-with-ssh 

3. Create a new user with sudo rights

> ssh -i <YOUR_SSH_KEY> root@<IP-OF-YOUR-FST-SERVER>

> adduser <FST-USER> 
> passwd <FST-USER>
> gpasswd -a <FST-USER> wheel
> logout

Check that your new user can login!

> ssh <FST-USER>@<IP-OF-YOUR-FST-SERVER>
# logout

Remember to save the password of your new user! You will need it.

4. Setup SSH access without password for your new user

Upload the key from your local machine. Login with password.
> ssh-copy-id ssh -i <YOUR_SSH_KEY> fst@<IP-OF-YOUR-FST-SERVER>

Log in again. This time it should work without password.
> ssh -i <YOUR_SSH_KEY> <FST-USER>@<IP-OF-YOUR-FST-SERVER>

5. Disable root login

Step-by-step-description can be found here:
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-centos-7

> ssh -i <YOUR_SSH_KEY> root@<IP-OF-YOUR-FST-SERVER>

Edit your SSH configuration
# vi /etc/ssh/sshd_config

Find the line: 	#PermitRootLogin yes 
Change it to: 	PermitRootLogin no
Save file and exit editor

Restart SSH and logout
# systemctl reload sshd
# logout 

6. now check your logins

This should fail!
> ssh -i <YOUR_SSH_KEY> root@<IP-OF-YOUR-FST-SERVER>

This should work!
ssh -i <YOUR_SSH_KEY> <FST-USER>@<IP-OF-YOUR-FST-SERVER>

7. Additional steps to make the server a bit more secure

Instructions for configuring firewall, timeserver and swap file: 
https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-centos-7-servers

It’s probably easier to get FST up and running BEFORE performing these steps.


### Part B - Install FST prerequisites ###

1. Login via SSH to your server

2. Use the standard package manager to update installed packages

sudo yum -y update
sudo yum -y install epel-release 
sudo yum -y install nginx
 
3. Install Python 3

Python 3 is the default Python on Ubuntu 16, but not yet on CentOS. Here is one way to install Python 3: https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-centos-7

sudo yum -y install yum-utils
sudo yum -y groupinstall development
sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm
sudo yum -y install python35u-3.5.2

python3.5 -V # currently returns "Python 3.5.23.5.2"

4. Install support for Python virtualenv

A virtualenv is a Python-specific sandbox that keeps your application dependencies isolated and controlled. Installing inside a virtualenv is recommended for most Python applications.

sudo yum -y install python35u-pip
sudo yum -y install python35u-devel

5 Create a virtualenv for FST 

Create a protected environment with it's own Python 3 libraries and only the software you install yourself. You can think of this as a sandbox.

mkdir ~/py_env
cd ~/py_env
pyvenv-3.5 fst # For this guide, we call it ’fst’.

6. Activating and deactivating your virtualenv

Note! Python 3 and FST-specific commands will only work inside your virtualenv. 

Use this command to enter your virtualenv. The prompt automatically changes to show you the current virtualenv. 

[fst@fst-server py_env]$ source ~/py_env/fst/bin/activate

Inside 'fst', your own Python is default
(fst) [fst@fst-server py_env]$ python
Python 3.5.2 (default, Jun 27 2016, 14:02:55)
Exit Python with Ctrl-D. 

Use this command to exit your virtualenv.
(fst) [fst@fst-server py_env]$ deactivate

Outside 'fst', the system Python is default
[fst@fst-server py_env]$ python
Python 2.7.5 (default, Sep 15 2016, 22:37:39)
Exit Python with Ctrl-D.

Logout from your server. If you have snapshot facilites in your deployment environment, this is a good time to take a snapshot.

### Part C - Install latest version of FST ###

FST is built using the web framework Django. Here is a tutorial for deploying Django on Nginx and CentOS 7.2: https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-centos-7

NOTE! FST currently doesn’t need Postgres and we have already installed Python 3. Ignore those parts of the tutorial.

1. Fetch the latest version of FST from Github

Currently the latest version is the develop branch of https://github.com/kamidev/autobuild_fst.git. This will change in later versions of this document.

> export FST_REPO=https://github.com/kamidev/autobuild_fst.git

> git clone $FST_REPO fs
> cd fst
> git checkout develop  # This will be unnecessary later

2. Install dependencies

> source ~/py_env/fst/bin/activate
> pip install -r requirements.txt

If you get a questiom about upgrading pip, follow instructions

> python manage.py
If it worked, the terminal displays a help text from Django.


### Part D - Setup FST demo database ###

1. Run simple test suite
> source ~/py_env/fst/bin/activate
> cd fst
> python manage.py test

2. Patch some Swedish translations

> cp -r deploy/dj10_translation_fix/LC_MESSAGES/ /home/fst/py_env/fst/lib/python3.5/site-packages/django/contrib/admin/locale/sv

3. Run tests tests again

> python manage.py test
1. 
2. Install FST testdata

> ./deploy/reset_testdb.sh


### Part E - Webserver configuration ###

1. Test running FST with development webserver

> python manage.py runserver <IP-OF-YOUR-SERVER>:8000

Performing system checks...
System check identified no issues (0 silenced).
November 02, 2016 - 13:36:00
Django version 1.10.2, using settings 'fst_web.settings'
Starting development server at <IP-OF-YOUR-SERVER>:8000/

Open ”http://<IP-OF-YOUR-SERVER>:8000” with a web browser and login as ’admin’. 
Check that everything looks good, then hit ^C and return to the terminal.

NOTE! if can get this error message: "You may need to add <IP-OF-YOUR-SERVER> to ALLOWED_HOSTS.". Fix this by adding your IP-address in the right config file.

> vi fst_web/demo_settings.py
Find the line with 'ALLOWED_HOSTS' and replace 'xxx.xx.xxx.xxx' with your ip-address. 

2. Test FST with Gunicorn

Gunicorn is a production web server that works well with Django.

> gunicorn --bind <IP-OF-YOUR-SERVER>:8000 fst_web.wsgi:application

Open ”http://<IP-OF-YOUR-SERVER>:8000” with a web browser and login as ’admin’.
If everything looks good, then hit ^C and return to the terminal.

3. Setup Gunicorn systemd service file for FST
 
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

Use the file ”/etc/nginx/nginx.conf” to configure external web traffic. 

1. Backup existing default file
> cd ~/fst
> sudo cp /etc/nginx/nginx.conf nginx.conf.bak

2. Replace with FST-specific configuration 

> sudo cp  deploy/nginx/nginx.conf /etc/nginx/nginx.conf

3. Open the new file
> sudo vi /etc/nginx/nginx.conf

Find this part:
...
server {
        listen 80;
        server_name xx.sxx.xsx.xxx;
...

Replace ”xx.xxx.xsx.xxx” with <YOUR_IP_OR_DOMAIN>.
Save the file.

4. setup some permissions

> sudo usermod -a -G fst nginx
> chmod 710 /home/fst

5. Test your nginx configuration
> sudo nginx -t

6. If no errors are present, start service and enable restart at boot:
> sudo systemctl start nginx
> sudo systemctl enable nginx

You should now be able to go to <YOUR_IP_OR_DOMAIN> and see FST in your browser!


### End of part F ###


### Part G - Clean up and secure your configuration ###

TBD

### End of part F ###



