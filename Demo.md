Running Demos with Vagrant
--------------------------

Provided is a a Vagrant & Ansible config to quickly get a dev box up and running.

#### Requirements
Please follow the directions for your OS to install both Vagrant & Ansible.
* Vagrant [www.vagrantup.com](https://www.vagrantup.com)
* Ansible [www.ansible.com](http://www.ansible.com)

Check out the osrs-toolkit-php repository
```
git clone https://github.com/OpenSRS/osrs-toolkit-php
```

Go to the osrs-toolkit-php root folder
```bash
cd osrs-toolkit-php
```

Make a copy of the template config
```bash
cp opensrs/openSRS_config.php.template opensrs/openSRS_config.php
```

Edit the config with your favourite editor and save your own reseller settings
```bash
vim opensrs/openSRS_config.php
```

Start the vagrant box
```bash
vagrant up 
```

View toolkit demo at localhost:8080
