_EMBA_ is using the emulation technique called [user-mode emulation](https://en.wikipedia.org/wiki/QEMU#Operating_modes) now for a while. This mechanism improves the version detection capabilities massively and at the end also the identification of known vulnerabilities. For further details take a look at the documentation [here](https://github.com/e-m-b-a/emba/wiki/Usermode-Emulator).

Beside user-mode emulation multiple projects (e.g., firmadyne and FirmAE) started using [full-system mode emulation](https://en.wikipedia.org/wiki/QEMU#Operating_modes) based on [Qemu](https://www.qemu.org/) in an automated way and on a broad base.
Starting with this [pull request](https://github.com/e-m-b-a/emba/pull/167) _EMBA_ got a basic integration of the great [firmadyne](https://github.com/firmadyne/firmadyne) framework. After a complete re-design we published the new and improved system-mode emulation modules in July 2022. This release is now based on the evolution of firmadyne called [FirmAE](https://github.com/pr0v3rbs/FirmAE). _EMBA_ is not a strict re-implementation of firmadyne or FirmAE, it is more the next generation of it. Full-system emulation can now be used during firmware analysis with _EMBA_ in an automated way.

**Full system mode emulation goes to automated firmware analysis**
* The full system emulator is heavily based on [firmadyne](https://github.com/firmadyne/firmadyne) and [FirmAE](https://github.com/pr0v3rbs/FirmAE/)
* As both projects are not actively maintained anymore we decided to completely re-implement them as EMBA module
* Automated testing of emulation and basic checks as additional testing modules are realized as _L*_ modules
* Multiple improvements of emulation capabilities are already in place
* There is a lot of room for future improvements (e.g., new kernels)

# Adopted EMBA architecture

The basic design principles of _EMBA_ includes a highly modular and flexible architecture. Nevertheless, the new full system mode emulation modules do not fit into the available module structure. With this in mind we created a new live tester module category (modules/L*).

![image](https://user-images.githubusercontent.com/497520/174064461-bc4cfef9-52ad-446f-bcb6-39456cc1e8bd.png)

This category includes all full system emulation modules. These modules are executed after the usual EMBA checker modules (S*) and are currently running in a not threaded mode. Within this category _EMBA_ is doing the following tasks:
* Architecture check to evaluate if it is possible to emulate this system
* Iterate throught the identified root filesystems
* Create filesystem for emulation
* Decide which kernel to use
* Identify possible init processes
* Identify service helpers to startup
* Testrun for network identification
* Setup networking
* Run system in emulated environment
* Do further analysis of running system with tools like Nmap, Nikto, cutycapt, Arachni, testssl.sh

# Benchmark

For our initial benchmark we used the dataset that was published by the authors of FirmAE (see [here](https://github.com/pr0v3rbs/FirmAE/#dataset)).

We tested this dataset with firmadyne (for verification), with FirmAE (for verification) and with the fresh implementation from _EMBA_. The firmadyne and FirmAE tests were confirmed. The _EMBA_ tests were able to confirm a working re-implementation and additionally it was possible to confirm a significant improvement of the emulation results.

![image](https://user-images.githubusercontent.com/497520/174400237-7fe093d4-e4f4-4d02-8e2f-c2bb053891dd.png)

# Improved areas

The following overview highlights areas where the re-implementation was optimized through _EMBA_:

* _EMBA module architecture:_ Not multiple scripts in different languages - see [here](https://github.com/e-m-b-a/emba/wiki/Full-system-mode-emulation#improved-emba-architecture)
* _EMBA extractor:_ The _EMBA_ extractor is more powerful compared to the binwalk-only approach

![image](https://user-images.githubusercontent.com/497520/174435534-9155354c-5359-4b0b-9042-ec1edc604fc2.png)
* _Multiple root directories:_ _EMBA_ tests all identified root directories including all identified init scripts/binaries until an open TCP port is identified

![image](https://user-images.githubusercontent.com/497520/174437916-e2e755c5-f161-4bd1-aa06-76a3d83ace22.png)
* _rdinit vs. init:_ If we identify a kernel panic we try the other mechanism

![image](https://user-images.githubusercontent.com/497520/174437846-7cbfde88-4afa-40b6-b63f-860dfc3cba7a.png)
* _No preInit startup:_ If _EMBA_ does not detect a preInit script startup it tries the other init mechanism
* _VLAN detection:_ Improved VLAN identification
* _New inferService script:_ Detects more services for startup support
* _Check online status:_ Improved running service detection

![image](https://user-images.githubusercontent.com/497520/174434331-4de4b74c-4977-4963-b249-8dbb42241eb8.png)
* _Default settings:_ Always test default settings if no running TCP port was identified (with the automatically identified settings)

![image](https://user-images.githubusercontent.com/497520/174437957-b022e5e2-ed54-4d0d-9499-710bcd417728.png)
* _Further analysis:_ Further analysis tasks are easy to implement via _EMBA_ modules

![image](https://user-images.githubusercontent.com/497520/174434421-d4eb6ce6-4b92-4fb6-861b-6cf076926b28.png)
* _Reporting:_ Final web reporter with improved log coloring

![image](https://user-images.githubusercontent.com/497520/174434295-877077d3-2042-45c8-b2a5-3a6253206b70.png)
* _Qemu archive:_ _EMBA_ creates a tgz archive with all needed components included (for later analysis)

![image](https://user-images.githubusercontent.com/497520/174434395-90546eec-2447-4fda-a0cd-b0449257d72a.png)

# Start a full-system emulation analysis

The following command shows a useful combination of _EMBA_ parameters for initiating a full-system emulation analysis:
```
└─$ sudo ./emba.sh -f ~/firmware.bin -l ~/emba_logs -s -z -t -W -m S24 -m S25 -Q
```
* -Q: Enable full-system emulation modules
* -m S24 -m S25: Uses the kernel modules from the analyzers. The results are used for improved emulation
* -W: Wnable web reporter (not mandatory)
* -s -z -t: Threading, logging (not mandatory)

Additionally, there is a scan profile available for enabling full-system emulation on a default scan:
```
└─$ sudo ./emba.sh -f  ~/firmware.bin -l ~/emba_logs -p ./scan-profiles/default-scan-emulation.emba 
```

# Further areas of upcoming improvement

* _Code and modules cleanup:_ The current code is fully working but not beautiful and probably hard to maintain
* _Further Kernels:_ Porting the instrumented kernel and needed pre-compiled binaries and libraries to more architectures (x86, PPC, x64, ...)
* _Further check modules:_ Implement further analysis modules

# Sources

Please check the great work from the original authors of firmadyne [here](https://github.com/firmadyne). Also check the massive improvements of firmadyne by the FirmAE authors [here](https://github.com/pr0v3rbs/FirmAE/#dataset)