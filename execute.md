# Usage
```
zztools execute [-h] -f FILE [TODOLIST ...]
```
# Description
Executes the given todolists from the given file
# Arguments
## Positional
|Argument            |Description |
|--------------------|------------|
|`[TODOLIST ...]`    |specifies the todolist by name which to execute. If multiple are given, all the todolists are executed in the given order. If none are given, it is assumed that there will only be one todolist.|
## Non-positional
|Option              |Arguments |Descritpion |
|--------------------|----------|------------|
|`-h`, `--help`      |none      |outputs help and exits|
|`-f`, `--file`      |`FILE`    |specifies the file which contains the todolist which to execute. Currently only json is supported, although yaml might work as well, but you might have to test that.|