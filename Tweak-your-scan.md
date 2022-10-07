*EMBA* includes a lot of configuration possibilities to tweak your firmware analysis procedure. In the following article we try to summarize some of them.

## Blacklist modules

Some modules are running quite long and/or produce so much data that someone probably does not want to run them. *EMBA* has the possibilities to blacklist some module in the file `./config/module_blacklist.txt`. To blacklist a module just add the basename of the module (without the fileending .sh) to the configuration file. This could result in the following settings:

```
┌──(m1k3㉿emba)-[~/github-repos/emba_forked]
└─$ cat config/module_blacklist.txt
S110_yara_check
S99_grepit
```

To verify the new settings you can start a new EMBA scan. In the main log file (emba.log) the following entries are shown:

```
xxx
```


## Blacklist CVEs
## Set threads and modules in parallel
## Write your profiles