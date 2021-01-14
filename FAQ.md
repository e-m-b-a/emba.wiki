### Q: After downloading _emba_ nothing works if I try to start it.

A: First, run the installer (`sudo ./installer.sh`).

***

### Q: Do I need administrative privileges for running _emba_?

A: At least for the emulation mode (switch `-E`).

***

### Q: I have Ubuntu Linux. Can I install _emba_ on it?

A: We only test _emba_ on Kali Linux. We have heard rumors that _emba_ runs quite good on a plain Ubuntu. So, give it a try.

***

### Q: Is there a timeline for the first stable release?

A: Nope.

***

### Q: Oh my god, you are using bash. What the hell have you done?

A: Yes.

***

### Q: _emba_ does not detect a lot versions, CVEs and exploits. What can I do?

A: You can include missing version identifiers in the config (`config/bin_version_strings.cfg`).

***

### Q: Ok, I have included some new versions in the config and now what?

A: As the version identifier strings are all different we have to parse it. Go to the modules directory and check the current parsing in the module _F19_cve_aggregator.sh_. If you are running into issues open an issue [here](https://github.com/e-m-b-a/emba/issues).

***

### Q: Your code is ugly!

A: It works on my machine!

***

### Q: I found a bug in _emba_. How can I report it?

A: Great. Fix it yourself or open an issue [here](https://github.com/e-m-b-a/emba/issues).

***

### Q: I have further questions, where can I ask them?

A: Open an [issue](https://github.com/e-m-b-a/emba/issues) and add the label `question` to it. When we have time, we answer.