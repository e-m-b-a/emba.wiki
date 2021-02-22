## Welcome to the *emba* wiki!

**Check the current documentation:**

- **[Home](https://github.com/e-m-b-a/emba/wiki)**
  - **[Motivation](https://github.com/e-m-b-a/emba/wiki#motivation)**
- **[Feature overview](https://github.com/e-m-b-a/emba/wiki/Feature-overview)**
  - **[Emulator](https://github.com/e-m-b-a/emba/wiki/Emulator)**
  - **[Aggregator](https://github.com/e-m-b-a/emba/wiki/Aggregator)**
- **[FAQ](https://github.com/e-m-b-a/emba/wiki/FAQ)**
- **[Installation](https://github.com/e-m-b-a/emba/wiki/Installation)**
  - **[Classic](https://github.com/e-m-b-a/emba/wiki/Installation#classic-installation)**
  - **[Docker](https://github.com/e-m-b-a/emba/wiki/Installation#docker-installation)**
  - **[CVE-Search](https://github.com/e-m-b-a/emba/wiki/Installation#cve-search-installation)**
  - **[Dependencies](https://github.com/e-m-b-a/emba/wiki/Installation#dependencies)**
  - **[System tools](https://github.com/e-m-b-a/emba/wiki/Installation#system-tools)**
- **[Usage](https://github.com/e-m-b-a/emba/wiki/Usage)**
  - **[Classic](https://github.com/e-m-b-a/emba/wiki/Usage#classic)**
  - **[Docker](https://github.com/e-m-b-a/emba/wiki/Usage#docker)**
  - **[Arguments](https://github.com/e-m-b-a/emba/wiki/Usage#arguments)**
  - **[Live system](https://github.com/e-m-b-a/emba/wiki/Usage#live-systems)**
- **[Development](https://github.com/e-m-b-a/emba/wiki/Developement)**
  - **[Structure](https://github.com/e-m-b-a/emba/wiki/Developement#structure-of-emba)**
  - **[Modules](https://github.com/e-m-b-a/emba/wiki/Developement#development-of-modules)**

## Motivation
There is a wide variety of software available that can analyze Linux firmware, however none of them could fulfill our expectations. Therefore, we combined the best tools into one simple application. The main focus of *emba* is that is to be easy to use, easy to customize and still be able find and display all possible weak points. In the beginning of this project, we decided, that *emba* should be able to run with only two parameters: path to your firmware (as binary or already extracted) and path to a directory for the generated log files. Using *emba* should improve your workflow and not take hours to learn how to use. During the development, we added many new features without compromising the simplicity. This is also why we use *bash* and have no plans to rewrite *emba* in another language. As a pentester you use your terminal on a daily basis and are quite skilled with it.