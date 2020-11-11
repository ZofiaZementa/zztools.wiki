# Usage
```
zztools [-h] [-q] [--sudo | --no-sudo] {execute,install,uninstall} ...
```
# Arguments
## Non-Positional
|Option              |Arguments |Description |
|--------------------|----------|------------|
|`-h`, `--help`      |none      |outputs help and exits|
|`-q`, `--quiet`     |none      |quiet operation, all output to the stdout is supressed|
|`--sudo`, `--no-sudo`|none     |these arguments are mutually exclusive, meaning you can only use one or the other. They override the sudo values set in the config files. If none is provided, the value from the files is used.|
