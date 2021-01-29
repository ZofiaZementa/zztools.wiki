# Description
The syntax for the packages is described here. Packages are mappings from any name, ideally the name of the application, to a packagemanager and the name for this packagemanager. For example the name `discord` could be mapped to the package name `discord` for `dnf` and the name `com.discordapp.Discord` for `flatpak`. Maybe later, support for different names on different OSs will be added, but for now, that's what you have to work with. Like with everything else, packages are stored in a yaml or json.
# Syntax
A packages file consists of an object/dictionary, with the names of the packages as attributes/keys and another object/dictionary as values. These are called packages
## Package
* type: object
* attributes/keys:
    * one for each available packagemanager, with the name of the package as a value
# Examples
## YAML
```
discord:
  flatpak: com.discordapp.Discord
vlc:
  dnf: vlc
steam:
  flatpak: com.valvesoftware.Steam
teamspeak:
  flatpak: com.teamspeak.TeamSpeak
slack:
  flatpak: com.slack.Slack
firefox:
  dnf: firefox
brave:
  dnf: brave
```
## JSON
```
{
    "discord": {
        "flatpak": "com.discordapp.Discord",
        "dnf": "discord"
    },
    "vlc": {
        "dnf": "vlc"
    },
    "steam": {
        "dnf": "steam",
        "flatpak": "com.valvesoftware.Steam"
    },
    "teamspeak": {
        "flatpak": "com.teamspeak.TeamSpeak"
    },
    "slack": {
        "flatpak": "com.slack.Slack"
    },
    "firefox": {
        "dnf": "firefox"
    },
    "brave": {
        "dnf": "brave"
    }
}
```
