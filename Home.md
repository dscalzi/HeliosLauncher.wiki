<p align="center"><img src="https://github.com/dscalzi/HeliosLauncher/blob/master/app/assets/images/SealCircle.png?raw=true" width="150px" height="150px" alt="aventium softworks"></p>

<h1 align="center">Helios Launcher Wiki</h1>

<p align="center">A collection of support articles for Helios Launcher.</p>

## Wiki Contents

* [Download and Install](../wiki/Download-and-Install)
* [Mod Management](../wiki/Mod-Management)
* [Java Management](../wiki/Java-Management)
* [Auto-Updates](../wiki/Auto-Updates)

## Why A Custom Launcher?

Helios provides operators of modded severs with a seamless way to deploy continous updates to clients.

## Launcher Data Folder

All game files are stored in the the data folder. You can change this value under Launcher Settings.

#### Default Locations

* **Windows** `AppData/Roaming/.helioslauncher/`
* **macOS** `~/Library/Application Support/.helioslauncher/`
* **Linux** `/home/.helioslauncher/`

Screenshots and world saves are stored in the instance folder for the corresponding server configuration.
`.helioslauncher/instances/{SERVER}`

---

The launcher configuration files (config.json, distribution.json) are stored in the `userData` folder.

* **Windows** `%APPDATA%/Helios Launcher`
* **macOS** `~/Library/Application Support/Helios Launcher`
* **Linux** `$XDG_CONFIG_HOME/Helios Launcher` or `~/.config/Helios Launcher`