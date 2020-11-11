# Description
The syntax for the collections is described here. Collections are a grouping of packages independent of the packagemanager. They can be installed and uninstalled given a list of packagemanager and a packagemapping to use. Like with everything else, collections are stored in a json.
# Syntax
A collection file consists of an object/dictionary, with the names of the collections as attributes/keys and a list as an attribute. This list contains the pseudo-names of the packages of the collection.
# Example
```
{
    "foo": [
        "teamspeak",
        "vlc"
    ],
    "bar": [
        "steam",
        "discord"
    ]
}
```
