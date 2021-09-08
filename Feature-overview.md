It's quite difficult to summarize all the features of *EMBA*, simply because there are too many of them. Therefore, all modules (which are the core of *EMBA*) will be listed in the correct order of execution and briefly described. All external tools that *EMBA* uses are linked to their source.

#### Pre-modules: These will be loaded and called before everything else, but only if the provided firmware is a file (if it is a directory, *EMBA* assumes the firmware is already extracted and starts with the core modules, which are listed below). Their primary task is to extract firmware out of files/archives and to search for basic information, such as first indicators of the used operating system. If the firmware is already extracted, *EMBA*  will skip these modules.   

- **P02 Basic binary firmware analyzer**   
Gives some very basic information about the provided firmware binary. The main tasks currently are:
  * Entropy test with `ent`
  * Check the firmware with the `file` command
  * Performs a `ls -h` on the firmware
  * Does some visualisation via pixd

- **P03 Firmware VirusTotal check**   
If activated, it uploads the firmware to (virustotal.com)[https://virustotal.com] (VT). To use this tool, you have to add a VT key in the config file `./config/vt_api_key.txt`. This key is avilable via your VT profile.

- **P10 VMDK extractor**
If *EMBA* was able to identify a VMDK image it tries to mount it via `guestmount`. If this mount was successful, the content will get copied to the firmware directory in the *EMBA* log directory for further analysis.

- **P20 Binary firmware extractor**   
Analyzes firmware with [*binwalk*](https://github.com/ReFirmLabs/binwalk), checks entropy and extracts firmware to the log directory. If *binwalk* fails to extract a Linux filesystem, a second run will be performed with [*FACT-extractor*](https://github.com/fkie-cad/fact_extractor). If this also fails *EMBA* tries to extract every available file with *binwalk* - we call this deep extraction.

- **P70 Binary firmware basic analyzer**   
Identifies the operating system. Currently, it tries to identify *VxWorks*, *eCos*, *Adonis*, *Siprotec*, *yC/OS*, and *Linux*. If no *Linux* operating system is found, then it also tries to identify the target architecture (currently with *binwalk* only). On a *Linux* operating system this will be skipped and the core modules will take this task.

#### Core modules: These are the core modules of *emba*. This includes checks for possible vulnerabilities, hardening measures or just interesting details of the firmware. These modules are currently optimized for *Linux* systems.

- **S05 Firmware and testing details**   
Counts the number of files and executables in firmware and stores the firmware structure in the log files.
It also searches through possible release files `config/release_files.cfg` for operating system identifiers.

- **S09 Binary firmware version detection**   
Iterates through all binaries of the firmware and does static version detection. These versions are used from the F19 module to detect outdated software components and the corresponding vulnerabilities (CVE) and possible exploits.

- **S10 Check binaries**   
This module was the first module that existed in *EMBA*. The main idea is to identify the binaries that are using interesting and weak functions (e.g. strcpy) and to establish a ranking of areas to look at first.

- **S11 Weak function check**
This module was the extended S10 module. It iterates through all executables and generates a disassembly with [*objdump*](https://sourceware.org/binutils/docs/binutils/objdump.html). This disassembly is further analysed for interesting functions like `strcpy` (defined in `helpers.cfg`). Additionally it counts these functions and shows which binary uses which function most.

- **S12 Binary protection check**
This module checks for protection mechanisms in the identified binaries via [*checksec*](https://github.com/slimm609/checksec.sh).

- **S15 Check bootloader and system startup**   
Scans for device tree blobs, bootloader and startup files and checks for the default runlevel.

- **S20 Check shell scripts with [*shellchecker*](https://github.com/koalaman/shellcheck)**   
Checks for bugs, stylistic errors, etc. in shell scripts, then it lists the found error types.

- **S21 Check python scripts with [*pylint*](https://github.com/PyCQA/pylint)**   
Checks for bugs, stylistic errors, etc. in python scripts, then it lists the found error types.

- **S22 Check php scripts with *php***   
Checks for bugs, stylistic errors, etc. in php scripts, then it lists the found error types.

- **S25 Check kernel**   
Determines kernel version and description and checks for kernel configuration. It uses [*linux-exploit-suggester*](https://github.com/mzet-/linux-exploit-suggester) to check for possible kernel exploits and analyzes kernel modules to find which license they have and if they are stripped. It also looks for the `modprobe.d` directory and lists its content.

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

- **S65 Search/scan config file**s   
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

- **S100 Search areas for command injection (Alpha state)**   
Looks for web-based files in folders like `www` and searches for very basic code execution patterns inside of them. *This module is currently in a very early state and needs massive improvements.*

- **S103 Deep analysis of files for patterns**   
Searches for files with a specified string pattern inside.

- **S106 Deep analysis of files for private keys**   
Searches for files with a private key inside.

- **S107 Deep analysis of files for password hashes**   
Tests all firmware files for password hashes.

- **S110 Check for code patterns with *yara***   
Checks files with [*yara*](https://virustotal.github.io/yara/) for suspicious patterns.

- **S115 Software component and version detection via usermode emulation**   
Emulates firmware executables with [*qemu*](https://www.qemu.org) to identify version details. This module and needs to be activated separately via the `-E` switch. It is also recommended to only use this technique in a dockerized environment. 
**[Learn more about the emulator.](https://github.com/e-m-b-a/emba/wiki/Emulator)**

- **S120 Check binaries with *cwe-checker***  
Runs [*cwe-checker*](https://github.com/fkie-cad/cwe_checker) to check binary for common bug classes such as vicious functions or integer overflows. As the runtime is quite long, it needs to be activated separately via `-c` switch.

#### Finishing modules: These modules are the last ones in an *EMBA* run. They are used for summarizing and presenting an overview of the results of previous modules.   

- **F19 Final CVE aggregator**   
Aggregates all found version numbers together from S09, S25 and S115 and searches with [*cve-search*](https://github.com/cve-search/cve-search) for known vulnerabilities. Finally it checks multiple sources for known exploits that could possible be used against the target system.
**[Learn more about the aggregator.](https://github.com/e-m-b-a/emba/wiki/Aggregator)**

- **F50 Final aggregator**   
Generates the final summary and report of the firmware analysis. 
**[Learn more about the aggregator.](https://github.com/e-m-b-a/emba/wiki/Aggregator)**

# Screenshots of some *EMBA* features

### S09 Static version detection

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_static_version_detection.png)

### P20 Firmware extraction via *binwalk*

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_binwalker.png)

### S15 & S20 Analysis of shell scripts via *shellchecker*

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_04.png)

### S11 Identification of potential weak binary functions

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_03.png)
![](https://github.com/e-m-b-a/emba/blob/master/documentation/top10-strcpy.png)

### S25 Identification of the kernel version and possible exploits

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba-kernel_check.png)

### S115 Version detection of binaries with emulation

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_emulator-results.png)

### F19 CVE identification

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_detected_CVEs.png)

### F19 Exploit detection

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_cve_exploits.png)

### F50 Final aggregator

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_reporter.png)