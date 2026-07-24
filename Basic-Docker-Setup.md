# Overview

The Docker setup for development is described on the Breedbase Docker Github page, https://github.com/solgenomics/breedbase_dockerfile/.
To run the docker, you can use the config files in the GitHub repot at https://github.com/solgenomics/breedbase_site/ .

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



## Installing an nginx proxy server

[ coming soon ]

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

3) Add the ssh-key command to the .bashrc:
```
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




