We strongly recommend that you run *EMBA* inside a virtual machine with a current version of Kali Linux (**a current Kali Linux is recommend but a Ubuntu Jammy should also work**). Additionally, the default (docker) mode should be used. \
**WARNING: Do not use *EMBA* in *developer* mode (`-D`) as it can execute malicious code (e.g. s115 module) and harm your host system! Only use it if you know what you are doing.**

*EMBA* can be run in two modes, Classic and Developer. In the classic variant, *EMBA* and all modules are executed inside the Docker container. Developer mode is intended to be used exclusively for development and not on a regular basis. The standard *Docker* variant only requires *Docker* and *cve-search* to be installed on the host (`sudo ./installer.sh -d`) and *EMBA* will install everything else in the *Docker* container itself during of the first run.

## Prerequisites

*EMBA* is using a lot of other tools in the background (mostly open-source). The needed system resources depend a lot on the firmware you are going to analyse. Usually *EMBA* runs quite smooth in the following environment:
* VMware running a **current Kali Linux** (currently we are using 2023/03) or **Ubuntu:jammy** (22.04 LTS)
* _Note:_ EMBA is only designed to run on x86-64 architecture and it is not running on ARM architecture.
* _Warning:_ EMBA is currently not running on other Linux Distributions without modifications. (For Ubuntu 22.10 a workaround is documented [here](https://github.com/e-m-b-a/emba/issues/475))
* RAM: 16GB or more
  (8GB RAM is the bare minimum as the installer will fail if it's less - there are some workarounds, but in our use case it was always easier to add more RAM. If you are willing to fix it: [Look at this issue before attempting it.](https://github.com/e-m-b-a/emba/issues/118#issuecomment-876202630))
* Processors: 8 cores minimum recommended (with 12 cores EMBA will run quite smooth)
* The more cores your system has for EMBA, the more RAM is needed. _Rule of thumb:_ Double the cores and you have the minimum RAM in GB -> 12 cores results in at least 24GB of RAM. **If EMBA is crashing your system or your desktop environment, please check the output of `dmesg` for OOM messages which are indicators that your system was running out of memory.**
* For a typical installation (installer option `-d`), docker-compose version 1.29.x is the only tested version
* Hard disk: 30GB-100GB of free disk space (the more the better)
* It is recommend to configure a [NIST API key](https://nvd.nist.gov/developers/request-an-api-key) in your `~/.cvexplore/.env` configuration file


If you are using a recent Kali Linux, then the installer and *EMBA* itself should work fine. We are currently not testing alternative Linux distributions, but feel free to test it and modify *EMBA*, if needed. Don't forget to open a [PR](https://github.com/e-m-b-a/emba/issues) with your changes!

## Classic installation

To install the necessary environment, you only have to run the install script with root permissions:   
```
sudo ./installer.sh -d
```  
**WARNING: The prepared docker image is around 12G and you need to download it in a compressed state with around 6G.**

You can choose to install your own docker image, instead of the default emba docker, by using the c flag followed by the name of the container:
```
sudo ./installer.sh -d -c {name-of-the-container}
```
If this switch is not used, EMBA will download the default docker image.

You should use the `-d` switch with the installer to run a typical installation. This will install needed dependencies (e.g. cve-search) on the host. Additionally it will download the *EMBA* docker image. *We recommend using this for the initial installation.* The default usage of *EMBA* is with the protection of a *Docker* environment, and therefore is very easy to maintain.

**Good to know:**   
If you are using an older distribution, it can happen that some of the installed programs (especially docker-compose) in the package sources correspond to an older version than is required for *EMBA*. To work around this potential problem: use a modern Debian derivative or manually update these tools. 

- To build the *EMBA* container manually:   
  ```
  docker-compose build emba
  ```
  (you can skip this step, then *EMBA* download a fresh docker image on its first run from [hub.docker.com](https://hub.docker.com/r/embeddedanalyzer/emba))

## *CVE-Search* installation
### (just in case the installer fails - please open an issue, because it shouldn't happen anymore)

*This chapter only exists in case you encounter a problem installing cve-search. We are also constantly improving the EMBA installer and have automated this formerly manual step.*

To be able to use *CVE-Search*, the database with all CVE entries must be installed and populated on the host. *CVE-Search* will be installed by the install script and also the database will be automatically be filled.
     
- Install [*mongoDB*](https://www.mongodb.com/de):
  ```
  wget -qO - https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
  echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
  sudo apt-get update
  sudo apt-get install -y mongodb-org
  sudo systemctl daemon-reload
  sudo systemctl start mongod
  ```
- Verify status of *mongoDB*:
  ```
  sudo systemctl status mongod
  ```
- If everything is ok, enable the *mongoDB* service to start on system boot
  ```
  sudo systemctl enable mongod
  ```
- And finally, you need to [populate the CVE database](https://CVE-Search.github.io/CVE-Search/database/database.html#pop-db ):
  ```
  sudo ./sbin/db_mgmt_cpe_dictionary.py -p
  sudo ./sbin/db_mgmt_json.py -p
  sudo ./sbin/db_updater.py -c
  ```
  --> This will take >45minutes on a decent machine, please be patient

**NOTE:** On latest tests we had some issues with the database. Quick solution was to drop the datatabase and repopulate it with the following command:
```
└─$ sudo /etc/init.d/redis-server restart
└─$ sudo ./external/cve-search/sbin/db_updater.py -f
```
See also this issue: https://github.com/e-m-b-a/emba/issues/118

**NOTE:** There were some memory issues on systems with less than 4GB of memory. See also this issue: https://github.com/e-m-b-a/emba/issues/118#issuecomment-876202630
- Test *CVE-Search*
  ```
  ./external/cve-search/bin/search.py -p busybox
  ```

If there are problems, please check the [documentation of *CVE-Search*](https://CVE-Search.github.io/CVE-Search/) first, before submitting an issue.

## Random installation topics

- [Hints on installation behind a proxy](https://github.com/e-m-b-a/emba/issues/217)
- [Redis issues on systems with less than 4GB of memory](https://github.com/e-m-b-a/emba/issues/118#issuecomment-876202630)
- [CVE-search issues because of network failure](https://github.com/e-m-b-a/emba/issues/187)
- [Installing EMBA on Ubuntu 20.04 - LTS](https://github.com/e-m-b-a/emba/issues/247)
- [Vagrant installation project - EMBAbox](https://github.com/x7-labs/EMBAbox)
- [EMBA installation on a big multi core environment](https://github.com/e-m-b-a/emba/issues/187#issuecomment-1715782057)
- [EMBA/EMBArk installation on proxmox](https://github.com/e-m-b-a/embark/issues/162#issuecomment-1794546133)

## Dependencies

*EMBA* uses numerous external tools, which are installed with the installer script. The applications that the installer needs to compile, parse or install are not listed here. If there are used tools missing, then please open an issue and we will add them here. 

- [*FIT-Image extractor*](https://boxmatrix.info/wiki/FIT-Image)
- [*EnGenius decryptor*](https://gist.github.com/ryancdotorg/914f3ad05bfe0c359b79716f067eaa99)
- [*Unblob extractor*](https://github.com/onekey-sec/unblob)
- [*BMC decryptor*](https://github.com/c0d3z3r0/smcbmc)
- [*binwalk*](https://github.com/ReFirmLabs/binwalk)
- [*cpu_rec*](https://github.com/airbus-seclab/cpu_rec)
- [*checksec*](https://github.com/slimm609/checksec.sh)
- [*CISA known exploited vulnerabilities catalog*](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [*CVE-Search*](https://github.com/CVE-Search/CVE-Search)
- [*CVE-Searchsploit*](https://github.com/andreafioraldi/cve_searchsploit)
- [*cwe-checker*](https://github.com/fkie-cad/cwe_checker)
  - *RUST*
  - *GHIDRA*
  - *OpenJDK*
- *Docker*
  - *docker-compose*
  - *docker.io*
- [*Radare2*](https://github.com/radareorg/radare2)
- *fdtdump* (device-tree-compiler)
- [*linux-exploit-suggester*](https://github.com/mzet-/linux-exploit-suggester)
- *OpenSSL*
- [*uboot mkimage*](https://www.denx.de/wiki/DULG/UBootInstallTools)
- [*objdump*](https://ftp.gnu.org/gnu/binutils)
- [*pixd*](https://github.com/FireyFly/pixd)
- [*bandit*](https://github.com/PyCQA/bandit)
- [*progpilot*](https://github.com/designsecurity/progpilot)
- *qemu-user-static*
- [*shellcheck*](https://github.com/koalaman/shellcheck)
- [*sshdcc*](https://github.com/sektioneins/sshdcc)
- [*sudo parser*](https://github.com/CiscoCXSecurity/sudo-parser)
- [*STACS - Static Token And Credential Scanner*](https://github.com/stacscan/stacs)
- [*yara*](https://github.com/virustotal/yara)
- [*Android payload dumper*](https://github.com/vm03/payload_dumper.git)
- [*APKHunt*](https://github.com/Cyber-Buddy/APKHunt)
- [*John the Ripper password cracker*](https://www.openwall.com/john/)
- [*patool - portable archive file manager*](https://wummel.github.io/patool/)
- [*FwHunt - UEFI firmware analyzer*](https://github.com/binarly-io/fwhunt-scan)
- [*BIOSUtilities*](https://github.com/platomav/BIOSUtilities/tree/refactor)
- [*CycloneDX - SBOM converter*](https://github.com/CycloneDX/cyclonedx-cli)
- [*jchroot - a chroot with more isolation*](https://github.com/vincentbernat/jchroot)
- yara rules:
  - [ahhh/YARA/crypto_signatures.yar](https://raw.githubusercontent.com/ahhh/YARA/master/crypto_signatures.yar)
  - [DiabloHorn/yara4pentesters/juicy_files.txt](https://raw.githubusercontent.com/DiabloHorn/yara4pentesters/master/juicy_files.txt)
  - [Xumeiquer/yara-forensics/compressed.yar](https://raw.githubusercontent.com/Xumeiquer/yara-forensics/master/file/compressed.yar)
  - [Yara-Rules/rules/packer_compiler_signatures.yar](https://raw.githubusercontent.com/Yara-Rules/rules/master/packers/packer_compiler_signatures.yar)
- *Full system emulator*
  - [Qemu system mode emulator](https://www.qemu.org/)
  - [FirmAE kernels](https://github.com/pr0v3rbs/FirmAE)
  - [Nmap portscanner](https://nmap.org/)
  - [SNMP check](https://www.kali.org/tools/snmpcheck/)
  - [TestSSL.sh](https://testssl.sh/)
  - [Nikto web server analyzer](https://cirt.net/Nikto2)
  - [Arachni web application analyzer](https://www.arachni-scanner.com/)
  - [GH0st3rs Routersploit fork](https://github.com/GH0st3rs/routersploit.git)
  - [Metasploit Framework](https://github.com/rapid7/metasploit-framework)

We try to keep track of all the used projects [here](https://github.com/EMBA-support-repos).

## System tools

The *EMBA* installer installs all the necessary external tools for smooth operation, but *EMBA* requires many system-internal tools. During our development on Kali these tools have always been on the system, and therefore are not reinstalled. 

- *awk*
- *basename*
- *bc*
- *cat*
- *chmod*
- *chown*
- *cp*
- *cut*
- *date*
- *dirname*
- *dpkg-deb*
- *echo*
- *eval*
- *find*
- *grep*
- *head*
- *kill*
- *ln*
- *ls*
- *md5sum*
- *mkdir*
- *mknod*
- *modinfo*
- *mv*
- *netstat*
- *printf*
- *pwd*
- *readelf*
- *realpath*
- *rm*
- *rmdir*
- *rpm*
- *sed*
- *seq*
- *sleep*
- *sort*
- *strings*
- *tee*
- *touch*
- *tr*
- *tree*
- *uniq*
- *unzip*
- *wc*

##### It is possible that some tools used in *EMBA* have been forgotten and are not listed. If so, we are really sorry! Please send us a note and we will fix it.