# Overview

* The Docker setup for development is described on the Breedbase Docker Github page, https://github.com/solgenomics/breedbase_dockerfile/.
* To run the docker in production mode, you can use the config files in the GitHub repo at https://github.com/solgenomics/breedbase_site/ .

## Downloading the docker

For development work, the GitHub repo at https://github.com/solgenomics/breedbase_dockerfile should be cloned. 
Running the docker should download the image and start it. The ``/home/production/cxgn`` dir in the docker will be mounted from the ``cxgn`` subrepository directory in the checkout. You can edit files on the host and the server should restart to reflect the changes. By default, the server web interface appears at ``localhost:8080``. You can change this in the ``docker-compose.yml`` file. 

```
git clone --recursive https://github.com/solgenomics/breedbase_dockerfile
cd breedbase_dockerfile
# edit your preferences in `sgn_local.conf` and `docker-compose.override.yml` .
# ...then:
docker compose up -d
```

For production work, the GitHub repo at https://github.com/solgenomics/breedbase_site should be cloned. Starting the docker should download it and run it:
```
git clone https://github.com/solgenomics/breedbase_site
cd breedbase_site
# ... edit sgn_local.conf and docker-compose.yml for your preferences...
# then:
docker compose up -d
```



## Installing an nginx proxy server and Let's encrypt

On the host, it is a good practice to proxy the Breedbase app using a webserver such as ``nginx``. The basic configuration is available in the GitHub repos in the file ``breedbase_nginx.conf`` . This file should be copied to ``/etc/nginx/sites-available/`` and a soft link created to it in ``/etc/nginx/sites-enabled/`` .

Edit the file to customize. You can install a site password using the following directives in the file:
```
auth_basic "Restricted - Authorized Users Only";
auth_basic_user_file /etc/nginx/.htpasswd;
```

You need to add the password using the ``htpasswd`` utility, which is in the ``apache2-utils`` Debian package. 
```
# install the apache2-utils package
apt install apache2-utils

# add a password to the /etc/nginx/.htpasswd file
htpasswd -c -b /etc/nginx/.htpasswd siteuser sitepass
```
If a site password is not desired, comment out the auth-related lines in the configuration using a comment character (#) at the beginning of each line.

Reload the nginx config for the changes to take effect:
```
sudo systemctl reload nginx
```

### Let's encrypt

Optionally, but highly recommended, is the installation of Let's encrypt secure https, if your installation is accessible through a world-routable ip address.

Install Let's encrypt apt packages:
```
sudo apt install certbot python3-certbot-nginx -y
```
Then, configure your server for https:
```
sudo certbot --nginx -d yourdomain
```
Answer a few questions on the command line; the nginx config will be reloaded automatically, as this will modify your nginx configuration. Check the web interface for the presence of the lock in the URL bar, indicating secure http.

 
## Setting up multiple docker systems on one host

When multiple dockers are installed on one system, usually access to more than one GitHub repo using keys needs to be provided.
To connect to different repos on GitHub, the following needs to be in place for each repo:

1) generate a public/private keypair:

```
   ssh-keygen
```
name the key according to the repo that you are connecting to, for example, id_rsa_sgn.

2) Add the key info to the config file, approximately like this:

```
   Host id_rsa_sgn
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_rsa_sgn
       IdentitiesOnly yes
```

3) Add the ssh agent configuration and ssh-key command to the .bashrc:
```
SSH_ENV="$HOME/.ssh/agent-environment"

function start_agent {
    echo "Initialising new SSH agent..."
    /usr/bin/ssh-agent | sed 's/^echo/#echo/' > "${SSH_ENV}"
    echo succeeded
    chmod 600 "${SSH_ENV}"
    . "${SSH_ENV}" > /dev/null
    /usr/bin/ssh-add;
}

# Source SSH settings, if applicable

if [ -f "${SSH_ENV}" ]; then
    . "${SSH_ENV}" > /dev/null
    #ps ${SSH_AGENT_PID} doesn't work under cywgin
    ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
        start_agent;
    }
else
    start_agent;
fi

# Then list all the keys that you would like to use on the server

   ssh-add /home/production/.ssh/id_rsa_sgn
```

4) Add the key to the github repo in question
Go to the website of your github repo, choose settings -> Deploy keys -> add. Add the contents of the file ending in .pub .

5) Clone the repo:

```
### IMPORTANTLY, the host is now the name you used on the Host line, so to clone this repo, use the following command line:

git clone id_rsa_sgn:solgenomics/sgn
```
(if the repo is in the solgenomics/sgn dir)




