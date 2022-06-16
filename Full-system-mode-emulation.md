**Warning:** Currently this is an experimental module, and you need to activate it manually with the _-Q_ switch.

**Warning:** *EMBA* needs root privileges for running in emulation mode.

# Idea and history

Starting with this [Pull request](https://github.com/e-m-b-a/emba/pull/167) EMBA got basic integration of the great [firmadyne](https://github.com/firmadyne/firmadyne) framework. After a complete re-implementation we published the new and improved system mode emulation modules in July 2022.

**Full system mode emulation goes to automated firmware analysis**
* The full system emulator is heavily based on [firmadyne](https://github.com/firmadyne/firmadyne) and [FirmAE](https://github.com/pr0v3rbs/FirmAE/)
* As both projects are not actively maintained anymore we decided to completely re-implement them as EMBA module
* Automated testing of emulation and basic checks as additional testing modules are realized as L* modules
* Multiple improvements of emulation capabilities are already in place
* There is a lot of room for future improvements (e.g., new kernels)

# Improved EMBA architecture

![image](https://user-images.githubusercontent.com/497520/174064461-bc4cfef9-52ad-446f-bcb6-39456cc1e8bd.png)


# Benchmark

For our initial benchmark we used the dataset which was published by the authors of FirmAE (see [here](https://github.com/pr0v3rbs/FirmAE/#dataset)).

This dataset we tested with firmadyne (for verification), with FirmAE (for verification) and with the new implementation from EMBA.

![image](https://user-images.githubusercontent.com/497520/174063564-11be9d46-d4c6-460b-af5f-4bd20d06fddd.png)

# Sources

Please check the great work from the original authors of firmadyne [here](https://github.com/firmadyne)
Please also check the massive improvements of firmadyne by the FirmAE authors [here](https://github.com/pr0v3rbs/FirmAE/#dataset)