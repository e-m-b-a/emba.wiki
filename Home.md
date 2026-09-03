## Welcome to the wiki of *EMBA*

<p align="center">
  <img src="https://github.com/e-m-b-a/emba/blob/master/helpers/emba.svg" width="300"/>
</p>

***

### tl;dr   
**EMBA* is an incredibly versatile and easy-to-use firmware analyzer. Clone it, install it with the installer script: `sudo ./installer.sh -d` and then run it with `sudo ./emba -f ../firmware.bin -l ../log_dir -p ./scan-profiles/default-scan.emba`.*
*After the scan has gone through, just look at the `../log_dir/html_report/index.html` in the browser. Have fun.*

***

To find out more about the individual functions of *EMBA*, installation instructions or user instructions, use the wiki menu on this page. If you still have questions, then open an [issue](https://github.com/e-m-b-a/emba/issues) with the label `Question`.

## Motivation
There is a wide range of software that can analyze firmware, with a focus on Linux-based firmware, but none of them have lived up to our expectations. That's why we combined the best open-source tools from our community here into one simple application and built a framework for it so that *EMBA* can give you the best result in the end. The main focus of *EMBA* is to be easy to use, easy to customize and still be able to identify all possible weak points. In the beginning of this project, we decided, that *EMBA* should be able to run with as few parameters as possible. Using *EMBA* should improve your workflow and not take hours to learn how to use. During the development, we added many new features without compromising the simplicity. This is also why we use *bash* and have no plans to rewrite *EMBA* in another language. As a pentester, you use your terminal on a daily basis and normally you should find it very easy to adapt and extend *EMBA* to your needs.

## Publications, Talks and Live demos
- **Black Hat Arsenal - EMBArk demo** - USA 2026 (August 2026) [Schedule](https://blackhat.com/us-26/arsenal/schedule/?#embark--firmware-analysis-for-the-enterprise-52704)/[Recording](https://youtu.be/nnOC272POKg?si=qWiwYMmIBUN7VYa_) _[EN]_
- **Black Hat Arsenal - EMBA lab** - USA 2026 (August 2026) [Schedule](https://blackhat.com/us-26/arsenal/schedule/?#emba--the-product-security-analysis-framework-52061) _[EN]_
- **TROOPERS 25** - SBOMs the right way (June 2025) - [Schedule](https://troopers.de/troopers25/talks/cblhdx/)/[Slides](https://troopers.de/downloads/troopers25/TR25_SBOMs-The-right-way_CBLHDX.pdf)/[Recording](https://github.com/e-m-b-a/emba/wiki#publications-talks-and-live-demos) _[EN]_
- **Black Hat MEA Arsenal** - Riyadh 2024 (November 2024) - [Schedule](https://blackhatmea.com/agenda-2024?combine=from+firmware+to+exploit&field_swapcard_sessions_day_target_id=All)/[Slides](https://de.slideshare.net/slideshow/emba-blackhat-middle-east-and-africa-2024/273801333) _[EN]_
- **FLOSS Weekly** Episode 802: EMBA – Layers Upon Layers Of Bash (September 2024) - [FLOSS podcast on Hackaday](https://hackaday.com/2024/09/25/floss-weekly-episode-802-emba-layers-upon-layers-of-bash/) _[EN]_
- Leveraging Automated Firmware Analysis with the Open-Source Firmware Analyzer EMBA (July 2024) - [Article on medium.com](https://medium.com/@iugkhgf/leveraging-automated-firmware-analysis-with-the-open-source-firmware-analyzer-emba-46d30d587a87) _[EN]_
- **Black Hat Arsenal** - Asia 2024 (April 2024 - Virtual) [Schedule](https://www.blackhat.com/asia-24/arsenal/schedule/index.html#emba--from-firmware-to-exploit-36768) _[EN]_
- **BSides Las Vegas** - USA 2023 (August 2023) [Schedule](https://bsideslv.org/talks#DWYRJ3)/[Recording](https://youtu.be/8sXyRv21jPY?si=J9H3HK_5KX75Fk4C) _[EN]_
- **Black Hat Arsenal** - USA 2023 (August 2023) [Schedule](https://www.blackhat.com/us-23/arsenal/schedule/index.html#emba--from-firmware-to-exploit-31537) _[EN]_
- **DEF CON 31 - ICS Village** - USA 2023 (August 2023) [Schedule](https://www.icsvillage.com/defconevents/def-con-31) _[EN]_
- Firmware Scraper - AMOS project presentation (2022/2023) - [Project page](https://oss.cs.fau.de/2023/02/20/results-of-firmware-scraper-amos-project-with-siemens-energy-video-and-report-winter-2022-23-project/) _[EN]_
- **Black Hat Arsenal** - Europe 2022 (December 2022) [Schedule](https://www.blackhat.com/eu-22/arsenal/schedule/index.html#emba--from-firmware-to-exploit-29185)/[Slides](https://de.slideshare.net/MichaelM85042/emba-from-firmware-to-exploit-bheu22)/[Recording](https://youtu.be/LbrZiYFyNmI) _[EN]_
- **DEF CON 30 Demo Labs** - USA 2022 (August 2022) [Schedule](https://forum.defcon.org/node/239774)/[Slides](https://de.slideshare.net/MichaelM85042/emba-firmware-analysis-defcon30-demolabs-usa-2022) _[EN]_
- **Black Hat Arsenal** - USA 2022 (August 2022) [Schedule](https://www.blackhat.com/us-22/arsenal/schedule/index.html#emba--open-source-firmware-security-testing-26596)/[Slides](https://de.slideshare.net/MichaelM85042/embafirmwareanalysisblackhatarsenalusav102022pdf)/[Recording](https://youtu.be/TqV4c8EDvcw) _[EN]_
- **TROOPERS22** (June 2022) [Schedule](https://troopers.de/troopers22/agenda/tr22-1042-emba-open-source-firmware-security-testing/)/[Slides](https://de.slideshare.net/MichaelM85042/emba-firmware-analysis-troopers22)/[Recording](https://youtube.com/watch?v=P4DvxLOUwyk&si=EnSIkaIECMiOmarE) _[EN]_
- **Black Hat Arsenal** - Asia 2022 (May 2022 - Virtual) [Schedule](https://www.blackhat.com/asia-22/arsenal/schedule/index.html#emba-open-source-firmware-security-testing-26210)/[Slides](https://de.slideshare.net/MichaelM85042/emba-firmware-analysis-black-hat-2022)/[Recording](https://youtu.be/DcaVUchmAl8) _[EN]_
- **Security Forum** 2022 (May 2022) - [Schedule](https://www.securityforum.at/emba-open-source-firmware-security-testing/) _[DE]_
- **CCC - rC3 now/here** 2021 (December 2021 - Virtual) [Fahrplan](https://cfp.franconian.net/end-of-year-event-2021/talk/NPQKX8/)/[Slides](https://cfp.franconian.net/media/end-of-year-event-2021/submissions/NPQKX8/resources/EMBA-Firmware-analysis-rC3-2021_hE7KV74.pdf) _[DE/EN]_
- EMBArk - AMOS project presentation (July 2021) - [Youtube](https://youtu.be/8FeSpuRXvYA) _[EN]_
- EMBA - An analyzer for embedded Linux firmware (March 2021) - [Article on medium.com](https://p4cx.medium.com/emba-b370ce503602) _[EN]_

### Conference Badges
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_Asia_2022-Arsenal-blue)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_US_2022-Arsenal-blue)
![TROOPERS 2022](https://img.shields.io/badge/TROOPERS_2022-Talk-yellow)
![DEF CON 30 Demo Labs](https://img.shields.io/badge/DEF_CON_30-Demo_Labs-black)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_Europe_2022-Arsenal-blue)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_US_2023-Arsenal-blue)
![DEF CON 30 ICS Village](https://img.shields.io/badge/DEF_CON_31-ICS_Village-black)
![BSides Las Vegas 2023](https://img.shields.io/badge/BSides_Las_Vegas_2023-Talk-orange)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_Asia_2024-Arsenal-blue)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_MEA_2024-Arsenal-red.svg)
![TROOPERS 2025](https://img.shields.io/badge/TROOPERS_2025-Talk-yellow)
![Black Hat Arsenal](https://img.shields.io/badge/BlackHat_US_2026-Arsenal-blue)

##### _[Languages: DE = German / EN = English]_

## Disclaimer
We try our best to keep this documentation up to date. However, we're only human (although the whole project is written in Bash) and sometimes we overlook something. If you're missing something in the wiki, just open an [issue](https://github.com/e-m-b-a/emba/issues) and we'll add it if it fits. You are also welcome to add missing content directly in the newly opened issue; we are always happy to receive external contributions to *EMBA*.
The images in particular can deviate from the actual output of *EMBA*, as we are constantly optimizing it and do not want to adapt it every time. In any case, they are enough to get the idea across.