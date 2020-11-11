# Usage
```
zztools install -c FILE -m FILE -p FILE [-g PACKAGEMANAGER [PACKAGEMANAGER ...]] [-l COLLECTION [COLLECTION ...]]
```
# Description
Installs the given collections with the given packagemanagers. If you want to do more than that you should use a todolist. 
# Arguments
## Non-Positional
|Option              |Arguments |Descritpion |
|--------------------|----------|------------|
|`-c`, `--collection-file`|`FILE`|specifies the file containing the collection(s). At the moment this argument is needed, though in the future it might become optional. Currently only json is supported, although yaml might work as well, but you might have to test that.|
|`-m`, `--packagemanager-file`|`FILE`|specifies the file containing the packagemanager(s). At the moment this argument is needed, though in the future it might become optional. Currently only json is supported, although yaml might work as well, but you might have to test that.|
|`-p`, `--package-file`|`FILE`  |specifies the file containing the packages. At the moment this argument is needed, though in the future it might become optional. Currently only json is supported, although yaml might work as well, but you might have to test that.|
|`-g`, `--packagemanager-list`|`PACKAGEMANAGER [PACKAGEMANAGER ...]`|a list of packagmanager names, which are to be used in the installation. If none are given, all in the given file are used. They have precedence over each other in the given order.|
|`-l`, `--collection-list`|`COLLECTION [COLLECTION ...]`|a list of the collections which are to be installed, in the given order. If none are provided, all collections in the file are installed.|