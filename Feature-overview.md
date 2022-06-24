It's quite difficult to summarize all the features of *EMBA*, simply because there are too many of them. Therefore, all modules (which are the core of *EMBA*) will be listed in the correct order of (non-parallel) execution and briefly described.

### Pre-modules (P): 
#### These modules will be loaded and called before anything else. Their primary task is to extract firmware out of files/archives and to search for basic information, such as how many files and binaries are available.

- **P02 Basic binary firmware analyzer**   
Gives some very basic information about the provided firmware binary. The main tasks currently are:
  * Entropy test with [`ent`](https://www.fourmilab.ch/random/)
  * Checks the firmware file and select the corresponding extraction modules
  * Does some visualisation via [pixd](https://github.com/p4cx/pixd_image)   
[[images/p02-pixd-visualize.png]]

- **P03 Firmware VirusTotal check**   
If activated, it uploads the firmware to [virustotal.com](https://virustotal.com) (VT). To use this tool, you have to add a VT key in the config file `./config/vt_api_key.txt`. This key is avilable via your VT profile. _This module is not available in default (docker) mode._

- **P05 archive extractor**   
If *EMBA* identify a *.zip, *.tar or *.tgz archive, then it will be extracted with [patool](https://wummel.github.io/patool/).

- **P10 VMDK extractor**   
If *EMBA* was able to identify a VMDK image it tries to mount it via [`guestmount`](https://libguestfs.org/guestmount.1.html). If this mount was successful, the content will get copied to the firmware directory in the *EMBA* log directory for further analysis.

- **P11 Encrypted D-Link firmware extractor**   
Decrypt D-Link firmware with the [decryption mechanism documented by 0xricksanchez](https://github.com/0xricksanchez/dlink-decrypt). Additionally, the so called _encrpted_img_ encrypted firmware files are also decrypted from this module.

- **P12 AVM firmware extractor**    
Extract firmware of AVM devices (German manufacturer of home network devices) with [Freetz-NG](https://github.com/Freetz-NG/freetz-ng).

- **P13 Uboot internals**   
This modules shows the internals of a uboot image, if *EMBA* found one.

- **P14 Mount ext2 images**   
Mounts and copies ext images to your disk. Using binwalk with those images kills the permissions and the symlinks and therefore mounting and copying them is the better choice.

- **P15 UBI filesystems extractor**   
Extracts UBI filesystems via [ubireader_extract_images](https://github.com/jrspruitt/ubi_reader/blob/master/scripts/ubireader_extract_images) and [ubireader_extract_files](https://github.com/jrspruitt/ubi_reader/blob/master/scripts/ubireader_extract_files).

- **P16 EnGenius decryptor**   
Extracts encrypted firmware images from EnGenius with the [decryptor by @ryancdotorg](https://twitter.com/ryancdotorg/status/1473807312242442240).

- **P17 Extract gpg compressed images**   
Extracts gpg compressed firmware images (mostly seen to be used by Linksys/Belkin).

- **P18 Decrypt and extracts QNAP images**   
Decrypt and extracts QNAP firmware images with [qnap-utils](https://github.com/max-boehm/qnap-utils).

- **P19 Mount BSD UFS images**   
Mounts and copies BSD UFS images to your disk.

- **P25 Extracts Android OTA update files**   
Generates filesystem directory with [payload_dumper](https://github.com/vm03/payload_dumper)

- **P60 Binary firmware extractor**   
Analyzes firmware with [*binwalk*](https://github.com/ReFirmLabs/binwalk), checks entropy and extracts firmware to the log directory. If this fails *EMBA* walks through all files and tries to extract every file with the corresponding extractor module - this is the **deep extraction mode**.   
[[images/p20-binwalk-extractor.png]]

- **P65 Package extractor**
Searches for typical package archives like *.deb, *.ipk or *.apk and extracts them to the root directory.
![image](https://user-images.githubusercontent.com/497520/175493371-f61b9073-2df9-400d-a038-84fb5a399f14.png)


- **P99 Binary firmware basic analyzer**   
Identifies the operating system. Currently, it tries to identify *VxWorks*, *eCos*, *Adonis*, *Siprotec*, *yC/OS*, and *Linux*. If no *Linux* operating system is found, then it also tries to identify the target architecture (currently with *binwalk* only). On a *Linux* operating system this will be skipped and the core modules will take this task.   
[[images/p70-os_detect-arch_detect.png]]

#### Core modules (S):    
##### These are the core modules of *EMBA*. This includes checks for possible vulnerabilities, hardening measures or just interesting details of the firmware. These modules are currently optimized for *Linux* systems.

- **S05 Firmware and testing details**   
Counts the number of files and executables in firmware and stores the firmware structure in the log files.
It also searches through possible release files `config/release_files.cfg` for operating system identifiers.

- **S06 Linux distribution detection**   
Checks for typical marker of known distributions like Kali Linux, Debian or OpenWRT. 

- **S09 Binary firmware version detection**   
Iterates through all binaries of the firmware and does static version detection. These versions are used from the F20 module to detect outdated software components and the corresponding vulnerabilities (CVE) and possible exploits.   
[[images/s09_binare_version_detetection.png]]

- **S10 Check binaries**   
This module was the first module that existed in *EMBA*. The main idea is to identify the binaries that are using interesting and weak functions (e.g. strcpy) and to establish a ranking of areas to look at first.   
[[images/s10_bainries_basic_check.png]]

- **S12 Binary protection check**   
This module checks for protection mechanisms in the identified binaries via [*checksec*](https://github.com/slimm609/checksec.sh).   
[[images/s12_binary_protection.png]]

- **S13 Weak function check**   
This module was the extended S10 module. It iterates through all executables and generates a disassembly with [*objdump*](https://sourceware.org/binutils/docs/binutils/objdump.html). This disassembly is further analysed for interesting functions like `strcpy` (defined in `helpers.cfg`). Additionally it counts these functions and shows which binary uses which function most.   
[[images/s11_binaries_weak_func.png]]   
[[images/s11_binaries_weak_func2.png]]   
If this module failes using objdump, the module S14 tries to disassemble the binaries with **radare2**.

- **S14 Weak function check with radare2**   
As S13 it iterates through all executables and generates a disassembly with [*radare2*](https://github.com/radareorg/radare2). All other steps are quite similar to S13. As the module runs quite long with high CPU load it only gets executed when the objdump module fails.

- **S15 Check bootloader and system startup**   
Scans for device tree blobs, bootloader and startup files and checks for the default runlevel.

- **S20 Check shell scripts with [*shellchecker*](https://github.com/koalaman/shellcheck)**   
Checks for bugs, stylistic errors, etc. in shell scripts, then it lists the found error types.   
[[images/s20_shell_check.png]]

- **S21 Check python scripts with [*pylint*](https://github.com/PyCQA/pylint)**   
Checks for bugs, stylistic errors, etc. in python scripts, then it lists the found error types.

- **S22 Check php scripts with [*progpilot*](https://github.com/designsecurity/progpilot)**   
Checks for bugs, stylistic errors, etc. in php scripts, then it lists the found error types. It also checks the `php.ini` file.

- **S22 Check php scripts with [*progpilot*](https://github.com/designsecurity/progpilot)**   
Checks for bugs, stylistic errors, etc. in php scripts, then it lists the found error types. It also checks the `php.ini` file.

- **S24 Check kernel**   
Identifies the kernel file and the init command line.

- **S25 Check kernel**   
Determines kernel version and description and checks for kernel configuration. It uses [*linux-exploit-suggester*](https://github.com/mzet-/linux-exploit-suggester) to check for possible kernel exploits and analyzes kernel modules to find which license they have and if they are stripped. It also looks for the `modprobe.d` directory and lists its content.   
[[images/s25_kernel_check.png]]

- **S30 Binary Vulnerability Check**   
Iterates through all binaries and searches for possible version numbers, checks their occurrences in the CVE database (generated by `installer.sh` from [cve.mitre.org](cve.mitre.org)) and looks for CVSS index. This module only runs if the cve-search database is not installed.

- **S35 Check HTTP files**   
Searches for http and webserver (*Apache*, *nginx*, *Lighttpd*, etc.) related files and checks for `php.ini`.

- **S40 Search files with weak permissions**   
Scans the firmware for setuid, setgid, world writable and shadow files and checks if all `rc.d` and `init.d` files have weak permissions.

- **S45 Search password files**   
Searches for password related files and tries to extract passwords and root accounts. 

- **S50 Check users, groups and authentication**   
Checks for users with UID 0; for non-unique accounts, group IDs, group names; scans all available user accounts and possible NIS(+) authentication support. It looks up `sudoers` file and analyzes it for possible vulnerabilities. It also searches for PAM authentication files and analyze their usage.

- **S55 Search history files**   
Searches for possible history files like `.bash_history`.

- **S60 Search certification files and other critical interesting stuff**   
Scrapes firmware for certification files and their end date. On outdated certificates it prints a warning.

- **S65 Search/scan config file**   
Scans system for typical config files, e.g. `*.cfg` or `fstab` and analyzes `fstab` for user details.

- **S70 Search hidden files**   
Searches for all hidden files in the firmware.

- **S75 Search network configs**   
A more exceptional search for files like `resolv.conf`, `iptables.conf` and `snmpf.conf` and analyzes their content. Checks systemd network configuration files.

- **S80 Check cronjobs**   
Examine all files for cronjob configuration, e.g. `cron` or `crontab` and lists their jobs and other possible intriguing details.

- **S85 Check SSH**   
Searches for ssh-related files and squid configuration files. Additionally it tests found sshd configuration files with [sshdc](https://github.com/sektioneins/sshdcc).

- **S90 Search Mail files**   
Searches in `/var/mail` for mail files.

- **S95 Check interesting binaries**   
Searches explicitly for binaries like `gcc` or `gdb` and also binaries for post exploitation like `wget` or `ftp`.

- **S100 Search areas for command injection**   
Looks for web-based files in folders like `www` and searches for very basic code execution patterns inside of them. *This module is currently in a very early state and needs massive improvements.*

- **S103 Deep analysis of files for patterns**   
Searches for files with a specified string pattern like `passwd` or `root` inside.   
[[images/s103_deep_search.png]]

- **S106 Deep analysis of files for private keys**   
Searches for files with a private key inside.

- **S107 Deep analysis of files for password hashes**   
Tests all firmware files for password hashes.

- **S108 Deep analysis of files for password hashes with [*stacs*](https://github.com/stacscan/stacs)**   
Tests all firmware files for password hashes with the `stacs` engine and the corresponding [community ruleset](https://github.com/stacscan/stacs-rules).

- **S110 Check for code patterns with *yara***   
Checks files with [*yara*](https://virustotal.github.io/yara/) for suspicious patterns.

- **S115 Software component and version detection via usermode emulation**   
Emulates firmware executables with [*qemu*](https://www.qemu.org) to identify version details. This module and needs to be activated separately via the `-E` switch. It is also recommended to only use this technique in a dockerized environment.   
[[images/s115_usermode_emulator.png]]   
**[Learn more about the emulator.](https://github.com/e-m-b-a/emba/wiki/Emulator)**

- **S116 Extract version information from S115**   
Scans result from S115 and extracts version numbers.

- **S120 Check binaries with *cwe-checker***  
Runs [*cwe-checker*](https://github.com/fkie-cad/cwe_checker) to check binary for common bug classes such as vicious functions or integer overflows. As the runtime is quite long, it needs to be activated separately via `-c` switch.

#### Finishing modules (F):
##### These modules are the last ones in an *EMBA* run. They are used for summarizing and presenting an overview of the results of previous modules.  

- **F10 License summary**   
Collects license details and gives a list with binaries, identified version and the corresponding license (if available). The license details are maintained in the configuration file `config/bin_version_strings.cfg`.

- **F20 Final CVE aggregator**   
Aggregates all found version numbers together from S09, S25 and S115 and searches with [*cve-search*](https://github.com/cve-search/cve-search) for known vulnerabilities. Finally it checks multiple sources for known exploits that could possible be used against the target system.   
[[images/f19_cve_aggregator.png]]
**[Learn more about the aggregator.](https://github.com/e-m-b-a/emba/wiki/Aggregator)**

- **F50 Final aggregator**   
Generates the final summary and report of the firmware analysis.   
[[images/f50_base_aggregator1.png]]   
[[images/f50_base_aggregator2.png]]   
**[Learn more about the aggregator.](https://github.com/e-m-b-a/emba/wiki/Aggregator)**
