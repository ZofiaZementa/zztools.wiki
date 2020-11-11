# Usage
```
zztools [-h] [-q] [--sudo | --no-sudo] {execute,install,uninstall} ...
```
# Arguments
* `-h`, `--help`
    outputs help and exits
* `-q`, `--quiet`
    quiet operation, all output to the stdout is supressed
* `--sudo`, `--no-sudo`
    these arguments are mutually exclusive, meaning you can only use one or the other. They override the sudo values set in the config files. If none is provided, the value from the files is used.
