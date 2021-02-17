We strongly recommend that you should run *emba* inside a virtual machine, because this software is in alpha state and we cannot guarantee that *emba* will not be responsible for possible data loss or other malfunctions on your system. If you use *emba* with Docker (`-D`) switch, then you should be able to forego the VM (but no guarantee!)

*emba* can be executed in two ways, one classic and one with Docker. In the classic variant *emba* runs and all modules on the host and the dependencies of *emba* must be installed on it. With the second variant with Docker, only Docker needs to be installed on the host and *emba* installs everything necessary in the Docker container itself during the first run.

## Classic installation


## Docker installation 


## CVE-Search installation 

To get all of this up and running some requirements are needed. First, run the installer script. It will setup the basic environment:
`sudo apt-get install bc`
`sudo pip3 install cve-searchsploit`
`git clone https://github.com/cve-search/cve-search.git`
If everything works fine, you should be able to use cve_searchsploit as root:
`sudo cve_searchsploit CVE-2014-1912`
The next step is cve-search: To get cve-search up and running you have to fulfill some [dependencies](https://cve-search.github.io/cve-search/getting_started/installation.html#dependencies). 
The installation is quite straight:
`cd external/cve-search`
`sudo pip3 install -r requirements.txt` - you have to use `sudo` here, otherwise cve-search won't find the modules if emba is executed with root privileges.
`xargs sudo apt-get install -y < requirements.system`

----
#### HERE STARTS THE MANUAL POPULATION PROCESS:
     
### Install MongoDB:
`wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`
`echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`
`sudo apt-get update`
`sudo apt-get install -y mongodb-org`
`sudo systemctl daemon-reload`
`sudo systemctl start mongod`
Verify status of mongodb:
`sudo systemctl status mongod`
If everything is ok, enable the mongodb service to start on system boot
`sudo systemctl enable mongod`
And finally, you need to [populate the CVE database](https://cve-search.github.io/cve-search/database/database.html#pop-db ):
`sudo ./sbin/db_mgmt_cpe_dictionary.py -p`
`sudo ./sbin/db_mgmt_json.py -p`
`sudo ./sbin/db_updater.py -c` --> This will take >45minutes on a decent machine, please be patient
**Now it should be possible to use cve-search:**
`cd emba-directory`
`./external/cve-search/bin/search.py -p busybox`


## Dependencies


[under construction]

