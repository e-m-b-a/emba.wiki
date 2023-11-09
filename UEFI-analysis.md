With [PR 291](https://github.com/e-m-b-a/emba/pull/291) we introduced a new feature for analysing UEFI firmware. This feature is massively based on the open source project [FwHunt](https://github.com/binarly-io/fwhunt-scan) from [Binarly](https://www.binarly.io/).

**Warning: We introduce new features in a very early phase to get feedback from the EMBA users as early as possible! This UEFI analysis feature is in such an early state and nearly not tested in the field!**\
**Please [let us know](https://github.com/e-m-b-a/emba/issues) which firmwares you have tested and what was working and what was failing**

## Quick start

* Download UEFI firmware (the following firmware is currently the only tested firmware): [Firmware download](https://www.intel.com/content/www/us/en/download/19683/bios-update-for-the-intel-nuc-m15-laptop-kit-lapbc510-lapbc710-bctgl357.html?) / [Intel Advisory](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00712.html) / [Binarly writeup](https://www.binarly.io/posts/Black_Hat_2022_The_Intel_PPAM_attack_story/index.html)
* Download firmware version _0064_
* Start EMBA with the following options:
```
sudo ./emba.sh -f ~/bc0064.cap -l ~/emba_log_bc0064 -t -W -m s02
```
## Typical issues

* Currently a test with only the s02 module will take multiple hours
* If you start EMBA with all modules (default profile, full profile or no profile at all) it will run for a very long time (e.g. for multiple days)

## Further notes

* After the usual health checks EMBA starts with the pre-checker phase:

![image](https://user-images.githubusercontent.com/497520/194718597-cbaaee95-34f3-4855-9445-10fa2b88c65f.png)

![image](https://user-images.githubusercontent.com/497520/187158403-b0f847af-1025-47da-be98-a5cb67119bc0.png)

* As EMBA has detected an AMI firmware it starts the extraction process with the [AMI BIOS Guard Extractor](https://github.com/platomav/BIOSUtilities/tree/refactor#ami-bios-guard-extractor):

![image](https://user-images.githubusercontent.com/497520/187158765-0c2faa75-d8cd-44a7-b24c-3c17a53e7fef.png)

* The next optional step is to walk through all of the available files and extract whatever possible via the deep extraction mode:
This step is not essentially needed for this kind of firmware files. If _EMBA_ was able to verify an UEFI firmware the deep-extraction will not be executed anymore.

* Module S02 - FwHunt on all available files

If only the module s02 is activated, _EMBA_ will now user FwHunt to analyse the UEFI firmware in detail:

![image](https://user-images.githubusercontent.com/497520/187169131-aaa4764f-5554-4d36-b55e-7ddf0854650c.png)

If _EMBA_ was started with the default profile or with some other settings, the corresponding modules will be used for further analysis.

* EMBA Web reporter

The final results are then easily available via your preferred web browser:

![image](https://user-images.githubusercontent.com/497520/187161263-7565e6f1-75e1-4828-8f76-f2cdc99dc000.png)