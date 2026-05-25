We strongly recommend that you run *EMBA* inside a virtual machine with a current version of Kali Linux (**a current Kali Linux is recommend but a Ubuntu Jammy should also work**). Additionally, the default (docker) mode should be used. \
**WARNING: Do not use *EMBA* in *developer* mode (`-D`) as it can execute malicious code (e.g. s115 module) and harm your host system! Only use it if you know what you are doing.**

*EMBA* can be run in two modes, Classic and Developer. In the classic variant, *EMBA* and all modules are executed inside the Docker container. Developer mode is intended to be used exclusively for development and not on a regular basis. The standard *Docker* variant only requires *Docker* and *cve-search* to be installed on the host (`sudo ./installer.sh -d`) and *EMBA* will install everything else in the *Docker* container itself during of the first run.

## Prerequisites

*EMBA* is using a lot of other tools in the background (mostly open-source). The needed system resources depend a lot on the firmware you are going to analyse. Usually *EMBA* runs quite smooth in the following environment:
* VMware running a **current Kali Linux** (currently we are using 2024/04) or **Ubuntu:jammy** (22.04 LTS) or Ubuntu 24.04 LTS
* _Note:_ EMBA is only designed to run on x86-64 architecture and it is not running on ARM architecture. For a workaround on ARM64 based MacOS systems please check this [note](https://github.com/e-m-b-a/emba/wiki/EMBA-on-ARM64-based-MacOS)
* _Warning:_ EMBA is currently not running on other Linux Distributions without modifications. (For Ubuntu 22.10 a workaround is documented [here](https://github.com/e-m-b-a/emba/issues/475))
* RAM: 16GB or more (with less than 16GB some modules will probably run into OOM issues)
* Processors: 8 cores minimum recommended (with 12 cores EMBA will run quite smooth)
* The more cores your system has for EMBA, the more RAM is needed. _Rule of thumb:_ Double the cores and you have the minimum RAM in GB -> 12 cores results in at least 24GB of RAM. **If EMBA is crashing your system or your desktop environment, please check the output of `dmesg` for OOM messages which are indicators that your system was running out of memory.**
* Hard disk: 30GB-100GB of free disk space (the more the better)

If you are using a recent Kali Linux, then the installer and *EMBA* itself should work fine. We are currently not testing alternative Linux distributions, but feel free to test it and modify *EMBA*, if needed. Don't forget to open a [PR](https://github.com/e-m-b-a/emba/issues) with your changes!

## Classic installation

To install the necessary environment, you only have to run the install script with root permissions:   
```
sudo ./installer.sh -d
```  
**WARNING: The prepared docker image is around 20G and you need to download it in a compressed state with around 10G.**
**INFO: The Kali/Linux power management functionality could cause installation timeouts. Check this issue [here](https://github.com/e-m-b-a/emba/issues/1995) for a resolution.**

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


## Random installation topics

- [Hints on installation behind a proxy](https://github.com/e-m-b-a/emba/issues/217)
- [Installing EMBA on Ubuntu 20.04 - LTS](https://github.com/e-m-b-a/emba/issues/247)
- [Vagrant installation project - EMBAbox](https://github.com/x7-labs/EMBAbox)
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
- [*EPSS data*](https://github.com/EMBA-support-repos/EPSS-data)
- [~*CVE-Search*~](https://github.com/CVE-Search/CVE-Search) - removed in version 1.3.2
- [*CVE-Searchsploit*](https://github.com/andreafioraldi/cve_searchsploit)
- [*cwe-checker*](https://github.com/fkie-cad/cwe_checker)
- [*capa*](https://github.com/mandiant/capa?tab=readme-ov-file)
- *RUST*
- *OpenJDK*
- *Docker*
  - *docker-compose*
  - *docker.io*
- [*GHIDRA*](https://ghidra-sre.org)
  - [Haruspex Ghidra script](https://github.com/0xdea/ghidra-scripts/blob/main/Haruspex.java)
- [*Radare2*](https://github.com/radareorg/radare2)
- *fdtdump* (device-tree-compiler)
- [*linux-exploit-suggester*](https://github.com/mzet-/linux-exploit-suggester)
- *OpenSSL*
- [*uboot mkimage*](https://www.denx.de/wiki/DULG/UBootInstallTools)
- [*objdump*](https://ftp.gnu.org/gnu/binutils)
- [*pixd*](https://github.com/FireyFly/pixd)
- [*bandit*](https://github.com/PyCQA/bandit)
- [*progpilot*](https://github.com/designsecurity/progpilot)
- [*Zarn*](https://github.com/htrgouvea/zarn)
- [*semgrep*](https://semgrep.dev)
  - [semgrep community rules](https://github.com/semgrep/semgrep-rules)
  - [semgrep rules for C/C++ by 0xdea](https://github.com/0xdea/semgrep-rules)
- [*qemu-user-static*](https://www.qemu.org/)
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
  - [~FirmAE kernels~](https://github.com/pr0v3rbs/FirmAE)
  - [Nmap portscanner](https://nmap.org/)
  - [SNMP check](https://www.kali.org/tools/snmpcheck/)
  - [TestSSL.sh](https://testssl.sh/)
  - [Nikto web server analyzer](https://cirt.net/Nikto2)
  - [~Arachni web application analyzer~](https://www.arachni-scanner.com/)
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