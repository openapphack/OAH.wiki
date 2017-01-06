**Layout**

 Must be a GIT repo accesible to OVE-Shell

 Must be a valid Ansible Role


**Naming Convention** :

Must follow the naming convention of ***ansible-role-oah-XXXX*** where XXXX is the oah community accepted name that clearly mentions the purpose of the roles.

**Must Have files** : 

#### Each Role  must have in the Task folder main.yml  .
 
The Tasks folder will also have a oah_install.yml, oah_reset.yml,oah_update.yml,oah_remove.yml and oah_validate.yml 


--- OAH task yml files should have all associated tasks to safely update, reset , validate or remove the changes done by the role. 


 -- If OAH_COMMAND param ( **install** , **remove** , **reset** , **update** and **validate** ) is not passed to the main.yml in tasks folder for a role , main will include oah_update.yml or oah_install.yml if the role has not be installed yet.

-- Each OAH role will have a in-built Task to validate (and determine) if the role has been successfully installed.

EACH OAH Roles must follow the best practices as mentioned(http://docs.ansible.com/ansible/playbooks_best_practices.html)

**OAH_ROLE Ansible Variables**

All OAH Ansible Variables will begin with a OAH_

OAH_COMMAND : used to determine the operation mode of a role. OAH_COMMAND will default to update , it can have values install,remove, reset, update and validate.

Each oah ansible role will have the following Task files the /tasks folder

- main.yml
- oah-install.yml
- oah-remove.yml
- oah-reset.yml
- oah-update.yml 
- oah-validate.yml

