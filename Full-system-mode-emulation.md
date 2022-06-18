# What is full system emulation?



# Idea and history

_EMBA_ is doing user-mode emulation now for a while. This mechanism massively improves the version detection capabilities and at the end the identification of known vulnerabilities. For further details check the documentation [here](https://github.com/e-m-b-a/emba/wiki/Usermode-Emulator). In the meantime there were multiple projects (e.g., firmadyne and FirmAE) that are all based on Qemu and are trying to automate full-system emulation on a broad base.
Starting with this [pull request](https://github.com/e-m-b-a/emba/pull/167) _EMBA_ got a basic integration of the great [firmadyne](https://github.com/firmadyne/firmadyne) framework. After a complete re-design we published the new and improved system-mode emulation modules in July 2022. This release is completely based on the evolution of firmadyne called [FirmAE](https://github.com/pr0v3rbs/FirmAE). EMBA is not a strict re-implementation of FirmAE, it is more the next generation of this emulation technique. Full-system emulation can now be used during firmware analysis with EMBA in an automated way.

**Full system mode emulation goes to automated firmware analysis**
* The full system emulator is heavily based on [firmadyne](https://github.com/firmadyne/firmadyne) and [FirmAE](https://github.com/pr0v3rbs/FirmAE/)
* As both projects are not actively maintained anymore we decided to completely re-implement them as EMBA module
* Automated testing of emulation and basic checks as additional testing modules are realized as ~L*~ modules
* Multiple improvements of emulation capabilities are already in place
* There is a lot of room for future improvements (e.g., new kernels)

# Improved EMBA architecture

The basic design principles of _EMBA _includes a highly modular and flexible architecture. Nevertheless, the new full system mode emulation modules do not fit into the available module structure. With this in mind we created a new live tester module category (modules/L*).

![image](https://user-images.githubusercontent.com/497520/174064461-bc4cfef9-52ad-446f-bcb6-39456cc1e8bd.png)

This category includes all full system emulation modules. Within this category _EMBA _is doing the following tasks:
* Architecture check if it is possible to emulate this system
* Create filesystem for Qemu
* Decide which kernel to use
* Identify init process
* Identify services to startup
* Testrun for network identification
* Setup networking
* Run system
* Do further analysis of running system with tools like Nmap, Nikto, cutycapt, Arachni, testssl.sh

# Benchmark

For our initial benchmark we used the dataset which was published by the authors of FirmAE (see [here](https://github.com/pr0v3rbs/FirmAE/#dataset)).

We tested this dataset with firmadyne (for verification), with FirmAE (for verification) and with the new implementation from EMBA. The firmadyne and FirmAE tests were confirmed. The EMBA tests were able to confirm a working re-implementation and additionally it was possible to confirm a significant improvement of the emulation results.

![image](https://user-images.githubusercontent.com/497520/174400237-7fe093d4-e4f4-4d02-8e2f-c2bb053891dd.png)

# Improved areas

* Multiple root directories: EMBA tests all identified root directories until an open TCP port is identified
* _rdinit vs. init:_ If we identify a kernel panic we try the other mechanism
* no preInit startup: If EMBA does not detect a preInit script startup it tries the other init mechanism
* VLAN detection: Improved VLAN identification
* New inferService script: Detects more services for startup support
* Check online status: Improved running service detection
* Default settings for network configuration: Always test default settings if no running TCP port was identified
* Final web reporter with log coloring
* Qemu archive: EMBA creates a tgz archive with all needed components included (for later analysis)

# Further areas of upcoming improvement

# Sources

Please check the great work from the original authors of firmadyne [here](https://github.com/firmadyne)
Please also check the massive improvements of firmadyne by the FirmAE authors [here](https://github.com/pr0v3rbs/FirmAE/#dataset)