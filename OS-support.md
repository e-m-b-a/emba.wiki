Most known firmware analyzers are optimized for Linux based firmware analysis. Nevertheless, there are a lot of other firmware types out there in the wild and a firmware analysis environment should be able to deal with them in some way.

*EMBA* for example is able to perform some basic analysis tasks on UEFI firmware with binarly’s [FwHunt](https://github.com/binarly-io/fwhunt-scan) vulnerability scanner. Additionally, *EMBA* can also perform some kind of identification and basic analysis tasks on other operating systems like _VxWorks_, _SIPROTEC_ and many more. The following overview of operating systems gives a quick idea where we have used *EMBA* and where we were able to extract some interesting details:

* FreeBSD
* VxWorks
* FreeRTOS
* eCos
* yC/OS
* Adonis
* Siprotec (based on VxWorks)
* QNX
* and others (if you are running into issues or think EMBA is missing some special check, please open an [issue](https://github.com/e-m-b-a/emba/issues))

## VxWorks based firmware

The following analysis results are from a VxWorks based SIPROTEC 5 firmware. The shown RTOS integration is in a very early stage. We are very interested in your feedback on what is currently working as expected and what not. Please open feature [requests, issues](https://github.com/e-m-b-a/emba/issues) or a [discussion](https://github.com/e-m-b-a/emba/discussions) on this topic.

![image](https://user-images.githubusercontent.com/497520/194620958-1951f8a2-2a30-4c8e-b415-b7ed5aa566a7.png)

![image](https://user-images.githubusercontent.com/497520/194621085-51c00611-15a1-4f4f-9584-e5eb3a478fbd.png)

## UEFI firmware

The following UEFI analysis environment is based on FwHunt from Binarly. The EMBA integration is in a very early stage. We are very interested in your feedback on what is currently working as expected and what not. Please open feature [requests, issues](https://github.com/e-m-b-a/emba/issues) or a [discussion](https://github.com/e-m-b-a/emba/discussions) on this topic.

![image](https://user-images.githubusercontent.com/497520/187169131-aaa4764f-5554-4d36-b55e-7ddf0854650c.png)

![image](https://user-images.githubusercontent.com/497520/187161263-7565e6f1-75e1-4828-8f76-f2cdc99dc000.png)

See also this [wiki page](https://github.com/e-m-b-a/emba/wiki/UEFI-analysis).

## 