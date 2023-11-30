***
<p align="center">
With emulation it is possible to move the static only firmware analysis process to the next level.
</p>
<p align="center">
<b>We call this hybrid firmware analysis.</b>
</p>

***

_EMBA_ is using emulation during firmware analysis now for a while. For example, a technique called [user-mode emulation](https://en.wikipedia.org/wiki/QEMU#Operating_modes) is used to emulate applications from the tested firmware to gain new insights. This mechanism improves the version detection capabilities massively. Finally, it results in the best outcome in the identification of known vulnerabilities, exploits and the real-world risk of a firmware. For further details take a look at the documentation [here](https://github.com/e-m-b-a/emba/wiki/Usermode-Emulator). But, this technique has its limits and is currently only available for our so called 1-day vulnerability detection.

Beside user-mode emulation multiple projects (e.g., firmadyne and FirmAE) started using [system emulation](https://en.wikipedia.org/wiki/QEMU#Operating_modes) of firmware in an automated way and on a broad basis. Inspired by this [paper](https://github.com/firmadyne/firmadyne/blob/master/paper/paper.pdf), we started investigating into the new possibilities more in detail and finally decided to integrate basic system emulation mechanisms into _EMBA_.
Starting with this [pull request](https://github.com/e-m-b-a/emba/pull/167) _EMBA_ got an initial integration of the great [firmadyne](https://github.com/firmadyne/firmadyne) framework.   
After a complete rework we published the new and improved system emulation modules in August 2022 with [_EMBA_ version 1.1.0 (Las Vegas Edt.)](https://github.com/e-m-b-a/emba/releases). This release is based on the evolution of firmadyne called [FirmAE](https://github.com/pr0v3rbs/FirmAE). _EMBAs_ system emulation is not a strict re-implementation of firmadyne or FirmAE, it is more the next generation of it. System emulation can now be used during firmware analysis with _EMBA_ fully automated.

## Overview - some facts
* System emulation can now be used during the automated firmware analysis process
* The system emulator is heavily based on [firmadyne](https://github.com/firmadyne/firmadyne) and [FirmAE](https://github.com/pr0v3rbs/FirmAE/)
* As both projects are not actively maintained any more, we decided to completely reimplement them as _EMBA_ modules
* Automated testing of emulation and basic checks as additional testing modules are realized as _L*_-modules
* Currently only MIPS and ARM architecture supported
* Multiple improvements of emulation capabilities are already in place
* There is a lot of room for future improvements (e.g., new kernels, more testing modules, ...)

# Enhanced EMBA architecture

The basic design principles of _EMBA_ includes a highly modular and flexible architecture. Nevertheless, the new system emulation modules do not fit into the available module structure. With this in mind we created a new live tester module category (modules/L*).

![image](https://user-images.githubusercontent.com/497520/174064461-bc4cfef9-52ad-446f-bcb6-39456cc1e8bd.png)

This category includes all system emulation modules. These modules are executed after the usual _EMBA_ standard checking modules (S*) and are able to use the results from these modules. Currently these modules are running in a non-threaded mode. Within this new category _EMBA_ is doing the following tasks:

* Architecture check to evaluate if an appropriate kernel is available
* Iterate through the identified root filesystems
* Create a filesystem for emulation (per root directory)
* Decide which kernel should be used
* Identify possible initial processes (init)
* Identify and create service startup helpers
* An emulation test run for identification of possible network settings
* Setup networking
* Run the firmware in an emulated environment
* Do further analysis of the running system with tools like [Nmap](https://nmap.org/), [Nikto](https://cirt.net/Nikto2), [cutycapt](http://cutycapt.sourceforge.net/), [Arachni](https://www.arachni-scanner.com/), [testssl.sh](https://testssl.sh/)

# Benchmark

For our initial benchmark we used the dataset that was published by the authors of FirmAE (see [here](https://github.com/pr0v3rbs/FirmAE/#dataset)).

We tested this dataset with firmadyne and with FirmAE for verification. Afterwards the complete dataset was tested with the fresh implementation from _EMBA_. The firmadyne and FirmAE tests were confirmed. The _EMBA_ tests were able to confirm a working re-implementation and additionally it was possible to confirm a _significant improvement_ of the emulation results.

![image](https://user-images.githubusercontent.com/497520/177111563-2625556e-c158-4974-89cb-066e04ffd92b.png)

Further benchmarks with firmware files not covered by the original FirmAE testset showed a much higher successrate from _EMBA_ compared to firmadyne and FirmAE.

# Improved areas

The following overview highlights areas where the _EMBA_ reimplementation was optimized:

* _EMBA module architecture:_ Not multiple scripts in different languages - see [here](https://github.com/e-m-b-a/emba/wiki/Full-system-mode-emulation#improved-emba-architecture)
* _EMBA extractor:_ The _EMBA_ extractor is more powerful compared to a binwalk-only approach

![image](https://user-images.githubusercontent.com/497520/174435534-9155354c-5359-4b0b-9042-ec1edc604fc2.png)
* _Multiple root directories:_ _EMBA_ supports multiple root directories including all identified init scripts/binaries and tests the emulation until an open TCP port is identified or _EMBA_ is running out of possibilities

![image](https://user-images.githubusercontent.com/497520/178284486-ec12ad9f-e373-488d-8929-357360645441.png)
* _rdinit vs. init:_ If we identify a kernel panic we try the other mechanism

![image](https://user-images.githubusercontent.com/497520/174437846-7cbfde88-4afa-40b6-b63f-860dfc3cba7a.png)
* _preInit startup detection:_ If _EMBA_ does not detect a preInit script startup it tries the other init mechanism
* _VLAN detection:_ Improved VLAN identification and configuration
* _New inferService script:_ Detects more services for startup support
* _Check online status:_ Improved running system and service detection

![image](https://user-images.githubusercontent.com/497520/174434331-4de4b74c-4977-4963-b249-8dbb42241eb8.png)
* _Default settings:_ Always test default settings as fallback if no reachable TCP port was identified (with the automatically identified settings)

![image](https://user-images.githubusercontent.com/497520/174437957-b022e5e2-ed54-4d0d-9499-710bcd417728.png)
* _Further analysis:_ Further analysis tasks are easy to implement with _EMBA_ modules

![image](https://user-images.githubusercontent.com/497520/174434421-d4eb6ce6-4b92-4fb6-861b-6cf076926b28.png)
* _Reporting:_ Final web reporter with improved log coloring

![image](https://user-images.githubusercontent.com/497520/174434295-877077d3-2042-45c8-b2a5-3a6253206b70.png)
* _Qemu archive:_ _EMBA_ creates a final archive with all needed components included (for later re-run of the emulation and further analysis)

![image](https://user-images.githubusercontent.com/497520/174434395-90546eec-2447-4fda-a0cd-b0449257d72a.png)

* Support for further architectures:
  - ARM32 soft floating (original FirmAE support)
  - MIPS32le/be (original FirmAE support)
  - ARM32 hard float (new)
  - ARM64 (new)
  - MIPS64v1 (new)
  - x86 (new)

# Start a system emulation analysis

The following command shows a useful combination of _EMBA_ parameters for initiating a system emulation analysis:
```bash
└─$ sudo ./emba.sh -f ~/firmware.bin -l ~/emba_logs -s -z -t -W -m S24 -Q
```
* `-Q`: Enable system emulation modules
* `-m S24`: Uses the kernel module from the analyzers. The results are improving the system emulation
* `-W`: Enable web report (not mandatory)
* `-s -z -t`: Improve output of paths in log, colorize log, threading (all not mandatory, but recommended)

Additionally, there is a scan profile available for enabling system emulation on a default scan:
```bash
└─$ sudo ./emba.sh -f  ~/firmware.bin -l ~/emba_logs -p ./scan-profiles/default-scan-emulation.emba 
```

# Further areas of upcoming improvements

* _Further Kernels:_ Porting the instrumented kernel and needed pre-compiled binaries and libraries to more architectures (~x86~, ~ARM64~, ~MIPS64~, PPC, x64, ...)
* _More check modules:_ Implement further analysis modules (e.g., ~~Nmap~~, ~~Webapp~~, ~~Routersploit~~, ~~Metasploit~~)
* _WARNING:_ The firmware emulation environment is designed in a way that it simply allows remote code execution by design. So, do not run untrusted firmware images without further security mechanisms in place.

# ACK and contribution

Please check out the great work from the original authors of firmadyne [here](https://github.com/firmadyne). Also check out the massive improvements of firmadyne by the FirmAE authors [here](https://github.com/pr0v3rbs/FirmAE/#dataset).   
We can't thank those people enough for their inspiring work and hope we can carry on the torch with _EMBA_ and if you want to help us in improving this new feature, then think about what is still missing and implement it. We are waiting for your [contributions](https://github.com/e-m-b-a/emba/pulls) or your inspiring [ideas and valuable bug reports](https://github.com/e-m-b-a/emba/issues).