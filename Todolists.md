# Description
Todolists are the heart of zztools. \
The syntax for the todolists is described here. A todolist is a list of consecutive operations which are to be executed in that exact order. For now, a step can either be a shell command or a step to install/uninstall a collection. Likely, more steptypes will be added later on in the project. Like with everything else, todolists are stored in a yaml or json.
# Syntax
A todolist file consists of an object/dictionary, with the names of the todolists as attributes/keys and a list of steps in form of objects/dictionarys.
## Step
* type: object/dictionary
* attributes/keys:
    * `type`
        * type: string
        * possible values: `collection`, `execute`, `download`, `unpack`
        * description: specifies the type of the step
    * `command`
        * type: depending on the step type
        * possible values: see the CollectionStep command or ExecuteStep command
        * description: holds the information of what to do this step
### CollectionStep command
* type: object/dictionary
* attributes/keys:
    * `action`
        * type: string
        * possible values: `install`, `uninstall`
        * description: specifies the action which to execute on the given collection
    * `collection`
        * type: object/dictionary
        * attributes/keys:
            * `path`
                * type: string
                * description: the path to the file holding the collection(s)
            * `name`
                * type: string
                * optional: yes
                * description: the name of the collection which to install. If none is provided, it is assumed that there is only one collection in the file
    * `packagemanagers`
        * type: object/dictionary
        * attributes/keys:
            * `path`
                * type: string
                * description: the path to the file holding the packagemanagers
            * `allowed_packagemanagers`
                * type: list
                * optional: yes
                * description: the names of the packagemanagers which are to be used. If a package has multiple packagemanagers, the first one in the list is used. If this argument is not provided, all the packagemanagers in the file are used in a random order
    * `pseudopackages`
        * type: object/dictionary
        * attributes/keys:
            * `path`
                * type: string
                * description: the path to the file with the package mappings
### ExecuteStep command
* type: string
* description: the shell command which to execute
### DownloadStep command
* type: object/dictionary
* attributes/keys:
    * `url`
        * type: string
        * description: the url which to download
    * `to`
        * type: string
        * optional: yes
        * description: a folder into which to download the file. if none is given, it is downloaded into the current directory
### UnpackStep command
* type: object/dictionary
* attributes/keys:
    * `archive`
        * type: string
        * description: this can be a path to the file which to unpack, or a full url, including the "https" part, otherwise it is indistinguishable from a path
    * `to`
        * type: string
        * optional: yes
        * description: a folder into which to unpack the archive, if none is given, it is unpacked in the current directory
# Examples
## YAML
```
list1:
- type: collection
  command:
    action: install
    collection:
      path: collectiontest.yaml
      name: foo
    packagemanagers:
      path: pmtest.yaml
      allowed_packagemanagers:
      - dnf
      - flatpak
    pseudopackages:
      path: pseudopackagetest.yaml
- type: execute
  command: echo "foo"
- type: download
  command:
    url: https://example.com
    to: /tmp/
- type: unpack
  command:
    archive: /tmp/asdf.tar.gz
    to: /home/test/Downloads/
- type: unpack
  command:
    archive: https://example.com/archive/to/download.zip
    to: /home/test/Downloads/
```
## JSON
```
{
    "list1": [
        {
            "type": "collection",
            "command": {
                "action": "install",
                "collection": {
                    "path": "collectiontest.json",
                    "name": "foo"
                },
                "packagemanagers": {
                    "path": "pmtest.json",
                    "allowed_packagemanagers": [
                        "dnf",
                        "flatpak"
                    ]
                },
                "pseudopackages": {
                    "path": "pseudopackagetest.json"
                }
            }
        },
        {
            "type": "execute",
            "command": "echo \"foo\""
        },
        {
            "type": "download",
            "command": {
                "url": "https://example.com",
                "to": "/tmp/"
            }
        },
        {
            "type": "unpack",
            "command": {
                "archive": "/tmp/asdf.tar.gz",
                "to": "/home/test/Downloads"
            }
        },
        {
            "type": "unpack",
            "command": {
                "archive": https://example.com/archive/to/download.zip,
                "to": "/home/test/Downloads/"
            }
        }
    ]
}
```
