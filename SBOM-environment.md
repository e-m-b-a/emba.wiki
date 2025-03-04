The main goal of _EMBA_ was always to get an accurate real life overview of the threats inside a firmware image that is analyzed. While a few years ago the target audience was only pentesters, in today’s _EMBA_ world also software developers, product owners and product security teams are using her to achieve different goals.

Over the time _EMBA_ is grown and today she is not only a firmware analyzer anymore. Nowadays, _EMBA_ is used to test every little piece of unknown binary. While our main interest stays on analyzing Linux based firmware, we have seen that _EMBA_ is also used for [UEFI](https://github.com/e-m-b-a/emba/wiki/UEFI-analysis), Windows binaries, Linux binaries, Scripts, Android APKs and a lot of other stuff. Beside the high fragmentation of the targets under test, we have seen a growing demand for SBOM generation. _EMBA_ includes some kind of [basic SBOM support](https://github.com/e-m-b-a/emba/wiki/Aggregator) for ages, but as most of our analyzed firmware images do not rely on package managers, we have not seen the demand for supporting them on a broad base - until today.

Now, we have adjusted our approach to support a broad range of package managers, packet types and further sources for getting an accurate SBOM out of every testing candidate. 

## Supported sources

Beside our binary analysis mechanism as SBOM source _EMBA_ is now able to extract details from the following sources:

- [x] Binaries and libraries (S09 - excluded from sbom-minimal profile)
- [x] Linux Kernel (S24)
- [x] Linux Kernel (s25)
- [x] Kernel modules (s25)
- [x] Linux distribution identification (s06)
- [x] RPM package management system (S08)
- [x] RPM packages (S08)
- [x] Debian package management system (S08)
- [x] Debian deb Package support (S08)
- [x] OpenWRT Package management system (S08)
- [x] OpenWRT ipk Package support (S08)
- [x] Python PIP package management system (S08)
- [x] Python requirements files (S08)
- [x] Python Pipfile.lock (S08)
- [x] Python poetry (S08)
- [x] Python wheel (S08)
- [x] FreeBSD pkg packages (S08)
- [x] Java archives (jar, war - S08)
- [x] Alpine APK package support (S08)
- [x] Rust cargo.lock (S08)
- [x] Ruby gem (S08)
- [x] JavaScript - npm (S08)
- [x] Windows binary exif data (S08)
- [x] Windows binary extraction and analysis (S08)
- [x] C/C++ package manager - conanfile (S08)
- [x] PHP composer (S08)
- [x] Perl CPAN (S08)

## Usage

To start a quick SBOM generation test of a Windows executable the following EMBA command can be used:

```
# sudo ./emba -f ~/windows_exe_file.exe -l ~/emba_logs_sbom-exe -p ./scan-profiles/quick-sbom.emba
```

For testing a Linux based firmware image with the new SBOM capabilities and the binary analysis mechanism the following scan-profile can be used:

```
# sudo ./emba -f ~/firmware.bin -l ~/emba_logs_sbom-firmware -p ./scan-profiles/default-sbom.emba
```

In general the following scan-profiles should be used:
* To use only the minimal/non-binary SBOM generation mechanisms the *quick-sbom.emba* scan-profile should be used
* To use the full SBOM capabilities (including binary testing) the *default-sbom.emba* scan-profile should be used
* To perform a firmware analysis with full SBOM capabilities the *default-scan.emba* scan-profile should be used
* Sometimes (e.g. you are testing some zip/tgz/.. packed filesystem/sources) it makes sense to disable the deep extraction mechanism. This can be done via `DISABLE_DEEP=0` in your scanning profile or with the _EMBA_ parameter `-q`

## SBOM testing in action

In the following section some impressions of the SBOM testing capabilities are shown.

### Windows executable SBOM

**Profile used:** sbom-minimal.emba
![image](https://github.com/user-attachments/assets/a3a97735-e56b-4fbe-941e-cca0838be517)
![image](https://github.com/user-attachments/assets/90da1220-fa36-4859-9f14-887ea3b91d83)
![image](https://github.com/user-attachments/assets/181aec0b-3a9f-4856-8319-d25312fc5c6e)

### Testing Linux firmware with different package sources

**Profile used:** sbom-minimal.emba
![image](https://github.com/user-attachments/assets/f9349510-95f7-4f6b-b26a-2e512f86e2e7)
![image](https://github.com/user-attachments/assets/08b0481b-bea1-491d-b899-d80642e44078)
![image](https://github.com/user-attachments/assets/8d1cd6ed-3b03-4558-940e-1262c2396814)
![image](https://github.com/user-attachments/assets/e8685b03-2742-4a53-afad-ba5b40bf1786)
![image](https://github.com/user-attachments/assets/0db2a787-4215-43ba-bee9-b6bf8e1934b0)

### DIR-300 firmware without package manager

**Profile used:** default-scan.emba

![image](https://github.com/user-attachments/assets/b8ab2706-895e-4197-b0f0-ae675271fe24)
![image](https://github.com/user-attachments/assets/e94af1f6-eaa4-4fd8-8155-86fcde43408a)
![image](https://github.com/user-attachments/assets/6b9c31d4-7c8b-4297-be76-344908186a30)

