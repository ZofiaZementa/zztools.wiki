# Description
The syntax for the packagemanagers is described here. Packagemanagers are a mapping from a real packagemanager like `dnf` or `apt` to a packagemanager object which the program can understand.  Like with everything else, packagemanagers are stored in a yaml or json.
# Syntax
A packagemanager file consists of an object/dictionary, with the names of the packagemanagers as attributes/keys and another object/dictionary as values.
## Packagemanager
* type: object/dictionary
* attributes/keys:
    * `install`
        * type: string
        * description: install command of the packagemanager
    * `uninstall`
        * type: string
        * description: uninstall command of the packagemanager
    * `sudo`
        * type: bool
        * description: whether to use sudo or something equivalent
# Examples
## YAML
```
dnf:
  install: dnf install -y
  uninstall: dnf remove -y
  sudo: true
flatpak:
  install: flatpak install -y
  uninstall: flatpak uninstall -y
  sudo: true
```
## JSON
```
{
    "dnf": {
        "install": "dnf install -y",
        "uninstall": "dnf remove -y",
        "sudo": true
    },
    "flatpak": {
        "install": "flatpak install -y",
        "uninstall": "flatpak uninstall -y",
        "sudo": true
    }
}
```
