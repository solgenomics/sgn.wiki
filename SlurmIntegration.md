# Slurm setup

## Overview

The ```slurm``` system is used by Breedbase for running analysis and other jobs that may benefit from more computing power than the local virtual machine can provide.

However, by default, slurm runs the jobs on the localhost. The config file is included in the ```breedbase_dockerfile``` repo.

## Implementation and configuration

To configure Breedbase to run jobs on another host, the ```sgn_local.conf``` file has to be modified in the following way:
```
backend RemoteSlurm
cluster_host www-data@cluster.sgn.cornell.edu
```

The cluster host has to be specially configured to be able to run jobs:

- It is important that the cluster host be accessed as the same user as the website is run on, which by default is ```www-data```. 

- The cluster and the virtual machine need to mount the same ```cluster_shared_tmp_dir``` (in ```sgn_local.conf```).

- The user needs to be able to login through ```ssh```, using host keys. (For example, for ```www-data```, the host keys need to be setup in ```/var/www/.ssh/id_rsa``` on the web server, and ```/var/www/.ssh/authorized_keys``` on the cluster host).

- The environment should be setup in ```/var/www/.ssh/environment``` on the cluster host (for example, ```$PATH``` and ```$PERL5LIB``` variables).

- the cluster host needs a copy of the full Breedbase system installed. In the future, hopefully this can be achieved using a docker container, but not yet.





