There is a simple docker-compose setup added which allows you to run emba in a docker container.

### To run emba manually in docker simply do the following:

**Build it:**

`docker-compose build emba`

**Run it:**

`sudo ./emba.sh -l ./logs/path_log -f ./firmware/path_firmware/ -D`

**Run interactive docker container:**

`FIRMWARE=/absolute/path/to/firmware LOG=/home/n/firmware_log/ docker-compose run emba`

This will drop you a shell in the folder where emba has been added. The firmware is located at /firmware/ and the log directory at /log/

`./emba.sh -l /log/ -f /firmware/ -i`

### Let emba do the work for you

It is possible to use the -D switch to start emba in docker mode:

`sudo ./emba.sh -z -s -l ./logs_docker_test1 -f /home/m1k3/git-repos/testimages/testimages/testimages/MIPS_router -E -D`

### Limitations:

* currently only firmware directories are supported - if a firmware binary is analysed. The pre-checker modules are executed outside of the docker environment.
* [Binwalk](https://github.com/ReFirmLabs/binwalk) and dependencies are not supported within the docker container - [See this issue](https://github.com/e-m-b-a/emba/issues/37)
* [CWE-checker](https://github.com/fkie-cad/cwe_checker) is currently not included in the docker container - [See this issue](https://github.com/e-m-b-a/emba/issues/38)
* [CVE-search](https://cve-search.github.io/cve-search/) is currently not included in the docker container - [See this issue](https://github.com/e-m-b-a/emba/issues/39)