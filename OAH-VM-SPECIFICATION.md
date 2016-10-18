**Layout**

OAH VM will be a git repository

Must have a Folder

```
OAH_ENV_ROOT 

- provisioning 

- testing

- host
   |-vagrant
   |-docker
   |-runc 

```

**Naming Convention** :

OAH VM git repository will have the following naming convention OAH-XXXX-VM . where XXXX is the VM Type Name that uniquely identified the purpose of the VM


**Must Have files** : 

OAH VM provisioning folder must have playbook

- oah-install.yml, # playbook to install vm
- oah-reset.yml , # Playbook to reset vm
- oah-remove.yml , # Playbook to remove vm
- oah-requirements.yml, Requirements yaml to install required roles 

OAH VM must also have VagrantFile,in {OAH_ENV_ROOT}/host/vagrant folder ,  

DockerFile  in docker folder{OAH_ENV_ROOT}/host/docker and a raw install.sh in top level oah-vm root folder
 

**Environment Setting**

OAH_ENV_ROOT should be set to the top-level root folder.
