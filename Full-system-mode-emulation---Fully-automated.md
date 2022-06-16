**Warning:** Currently this is an experimental module, and you need to activate it manually with the _-Q_ switch.
**Warning:** *EMBA* needs root privileges for running in emulation mode.

# Idea and history

Starting with this [Pull request](https://github.com/e-m-b-a/emba/pull/167) EMBA got basic integration of the great [firmadyne](https://github.com/firmadyne/firmadyne) framework.

Full system mode emulation goes to automated firmware analysis
* The full system emulator is heavily based on [firmadyne](https://github.com/firmadyne/firmadyne) and [FirmAE](https://github.com/pr0v3rbs/FirmAE/)
* As both projects are not actively maintained anymore we decided to completely re-implement them as EMBA module
* Complete re-implementation as EMBA modules
* Automated testing of emulation and basic checks as additional testing modules
* Multiple improvements of emulation capabilities are already in place
* A lot of room for future improvements (e.g., new kernels)


# Firmware running in system mode emulation

The following firmware images are tested in EMBA with full system emulation. They should work quite good if you want to start testing full system emulation.
## Netgear
* WN604 v3.0.2
* WN802Tv2 v3.1.1
* WNAP210 v2.1.4
* WNAP320 v2.1.1 / v2.0.3 / v3.7.11.4
* WNDAP350 v2.1.7
* WNDAP360 v2.1.7

## D-Link
* DIR-615 RevQ v17.03b01
* DAP-2230 v1.02 
* DAP-2310 v2.06
* DAP-2330 v1.06
* DAP-2360 v2.06
* DAP-2553 v3.05
* DAP-2660 v1.11
* DAP-2690 v3.15
* DAP-2695 v1.16
* DAP-3662 v1.01/v1.01EU
* DAP-3320 v1.00
* DAP-1353 v3.15
* DAP-2553 v1.31
* DAP-3520 v1.16
