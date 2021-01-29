# Description
The syntax for the collections is described here. Collections are a grouping of packages independent of the packagemanager and other collections. They can be installed and uninstalled given a list of packagemanager and a packagemapping to use. Like with everything else, collections are stored in a yaml or json.
# Syntax
A collection file consists of an object/dictionary, with the names of the collections as attributes/keys and a another object/dictionary as values.
## Collection
* type: object/dictionary
* attributes/keys:
    * `packages`
        * type: list
        * description: names of the packages in this collection
    * `collections`
        * type: list
        * description: names of the other collections included in this collection. Be careful, it is not checked, whether you include a collection in itself.
# Example
## YAML
```
foo:
  packages:
  - teamspeak
  - vlc
  collections:
  - bar
bar:
  packages:
  - steam
  - discord
```
## JSON
```
{
    "foo": {
        "packages": [
            "teamspeak",
            "vlc"
        ],
        "collections": [
            "bar"
        ]
    },
    "bar": {
        "packages": [
            "steam",
            "discord"
        ]
    }
}
```
