## Structure of *emba*

```
.
├── config/
├── documentation/
├── helpers/
├── modules/
├── scan-profiles/
├── Dockerfile
├── README.md
├── check_project.sh
├── docker-compose.yml
├── Dockerfile
├── emba.sh
└── installer.sh
```

#### `config/`
Configuration files for different modules with file names, regular expressions or paths. These files are very handy, easy to use and they also keep the modules clean.

#### `helpers/`
Some scripts with basic functions for *emba*, e.g. colored and uniform output on the console or the creation of log files. All modules can access these functions. These are listed and explained in the [template file](https://github.com/e-m-b-a/emba/blob/master/modules/template_module.sh).

#### `modules/`
All *emba* features are available as separate modules.

#### `scan-profiles/`
A selection of *emba* scan profiles. [Learn here how to use them.](https://github.com/e-m-b-a/emba/wiki/usage#profiles)

#### `emba.sh`
Main script of *emba*: [Usage](https://github.com/e-m-b-a/emba/wiki/usage).

#### `check_project.sh`
Script to run [*ShellCheck*](https://github.com/koalaman/shellcheck) over all shell scripts of *emba*.

#### `installer.sh`
Install all dependencies of *emba*: [Installation](https://github.com/e-m-b-a/emba/wiki/installation).

#### `Dockerfile` and `docker-compose.yml`
*Emba* is able to run itself in a *Docker* container: [*Docker* usage](https://github.com/e-m-b-a/emba/wiki/usage#docker).

---

## Development of modules

To make the development of new modules as easy as possible, we have packed a [template file](https://github.com/e-m-b-a/emba/blob/master/modules/template_module.sh) into the repository, which contains all possible function calls for *emba*. This file is provided with comments.

Mandatory content of a module if it had the file name `S42_example_module()`:
```bash
S42_example_module() {
  # Initializes module and creates a log file "S42_example_module.txt" in your log folder
  module_log_init "${FUNCNAME [0]}"
  # Prints title to CLI and into log
  module_title "Example module"

  [...]

  # Ends module and saves status into log - $COUNT_FINDINGS has to be replaced by a number of your findings. 
  # If your module didn't found something, then it isn't needed to be generated in the final report
  module_end_log "${FUNCNAME[0]}" "${#COUNT_FINDINGS[@]}"
}
```

The function that calls `module_log_init()`, `module_title()` and `module_end_log()` are required. 

If you just want to test something and don't want to write a completely new module: Just add your command to [`X150_user_checks.sh`](https://github.com/e-m-b-a/emba/blob/master/modules/X150_user_check.sh) and change the leading `X` to an `S`.