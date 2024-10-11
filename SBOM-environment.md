One of the goals of EMBA was always to generate an accurate real live overview of the threads from the firmware that is currently analyzed. Over the time EMBA is grown and today she is not only a firmware analyzer anymore. People are using EMBA to test every piece of binary. Out there in the companies is one of the big challenges to create a SBOM for your product environment. EMBA is now prepared todo the job and support your team also in this area.

Currently, the following SBOM sources are supported:

- [x] Binaries and libraries (as before via module s09 - excluded from quick sbom profile)
- [x] Linux Kernel (via module S24 - could take quite long)
- [x] Linux Kernel (extracted from kernel modules - module s25)
- [x] Kernel modules (via module s25)
- [x] Linux distribution identification (via module s06)
- [x] RPM package management system (via module S08)
- [x] Debian package management system  (via module S08)
- [x] OpenWRT Package management system (via module S08)
- [x] Python PIP package management system (via module S08)
- [x] Python requirements files (via module S08)
- [x] RPM packages (via module S08)
- [x] DEB packages (via module S08)
- [x] FreeBSD pkg packages (via module S08)
- [x] Java archives (jar, war - via module S08)
- [x] Alpine APK
- [x] Python poetry
- [ ] Python wheel
- [x] Rust (cargo.lock)
- [x] Ruby (gem)
- [ ] PHP composer
- [ ] JavaScript (npm, yarn)
- [ ] Nix (outputs in /nix/store)
- [ ] Nix flake.lock
- [ ] Python pip .lock
- [x] Windows binary exif data
- [x] Windows binary extraction and analysis
