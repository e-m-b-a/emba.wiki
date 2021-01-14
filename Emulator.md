**Warning:** Currently this is an experimental module and you need to activate it manually with the _-E_ switch.

**Warning:** Emba needs root privileges for running in emulation mode.

The idea behind the emulator is to run the identified binaries with different command line options like _-V_, _-v_, _--version_, _--help_ in a simple chroot environment. After the identification of the architecture of a binary, it is possible to choose the right [qemu](https://www.qemu.org/) emulator. Afterwards the binary gets executed with the static compiled qemu emulator in tracing mode (_--strace_). If there are some files missing, they are searched through the firmware filesystem and copied to the missing location. If nothing is found an empty file is created.
Finally, the binary gets executed in a chroot environment with the right emulator and the generated output is stored in a log file for further processing. 
 
For example, the output of the binary busybox looks like the following:

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_emulator-busybox.png)
 
With the version detection strings from _config/bin_version_strings.cfg_ it is possible to identify different binary versions from the generated log files:

![](https://github.com/e-m-b-a/emba/blob/master/documentation/emba_emulator-results.png)
 
**Hint:** If there are some version identification strings missing, it is quite easy to include them into the “bin_version_strings.cfg” configuration file. The next time you run emba they will get identified correctly. _Do not forget to make a pull request with the new version identifier._

**Installation:** For using the emulation module the installer of emba should be run.

**Typical problems:**
* **Versions are not identified:** Check the version configuration file and include the needed version identifier.
* **Host reboots during emulation:** Check the log file _s115_usermode_emulator.txt_ for last emulated process. 

`[*] Initial strace run on command XYZ for identifying missing areas`

If the last line is something like the shown, probably this binary reboots or crashes your host. Include this binary in the blacklist (_config/emulation_blacklist.cfg_)
* **A wrong emulation root directory is identified:**
On every emulation process the identified root directory is shown with the following output:

`[*] Root directory detection via interpreter ... _/PATH to log directory/logs_mips_router/wrong-root-directory-identified_`

`[*] Using the following path as emulation root path: _/PATH to log directory/logs_mips_router/wrong-root-directory-identified_`

If emba fails in the detection of the correct root directory open an issue [here](https://github.com/e-m-b-a/emba/issues).

**Run emba with emulation mode activated:**

`sudo ./emba.sh -z -l ./logs_mips_router -f ../testimages/testimages/testimages/MIPS_router -E`



