<p align="center"><img src="https://github.com/WesterosCraftCode/ElectronLauncher/blob/master/app/assets/images/WesterosSealCircle.png?raw=true" width="150px" height="150px" alt="westeroscraft"></p>

<h1 align="center">Mod Management</h1>

<p align="center">Customize your in-game experience with ease by managing mods with the launcher.</p>

<p align="center"><img src="https://user-images.githubusercontent.com/9703873/43767341-dd4a5c9a-9a02-11e8-8ea6-b9b13b131e6f.png" alt="Mod Settings"></p>
<p align="center"><em>Mod Management Tab. Accessible in the settings menu.</em></p>

## Mod Management Tab

All mod management can be done through the mod managament tab in settings. You can only manage mods for the selected server, which will be displayed on the top of the tab. To quickly manage another server configuration, you can use the switch button. Note that this will update the selected server for the entire launcher.

<img src="https://camo.githubusercontent.com/b6e1c9d1c1096821bfce33668f7ae8ba15409e0c/68747470733a2f2f692e6779617a6f2e636f6d2f64323638343964636437336437386563373130353031336530363265393434662e676966" height="75%" width="75%" alt="Switch Servers">

## Built-In Mods

Built-in mods are provided by WesterosCraft and automatically updated by the launcher. These mods are not stored in the `mods` folder, and are dynamically loaded when the game is launched. Built-in mods can be either **required** or **optional**.

#### Required Mods

Required mods are required to join the server and are always enabled.

<img src="https://i.imgur.com/0yc91Nu.png" height="75%" width="75%" alt="Required Mods">

#### Optional Mods

Optional mods are not required to join the server, and are typically provided simply to enhance the overall experience. These mods can be toggled freely.

<img src="https://i.imgur.com/LPE7k8r.png" height="75%" width="75%" alt="Optional Mods">

### Sub Mods

Mods can also declare sub mods. This is typical when one mod required another to function properly. In order to enable a sub mod, its parent must also be enabled. For example, in the following image, Macro/Keybind Mod is enabled, however it will not be loaded when the game starts. This is because its parent, LiteLoader, is not enabled.

<img src="https://i.imgur.com/8ZcwDRh.png" height="75%" width="75%" alt="Sub Mods">

## Drop-In Mods

Drop-In mods are custom mods added and managed by the user. These are stored locally in the mods folder for the specific server instance.

<img src="https://i.imgur.com/t8SCjOj.png" height="75%" width="75%" alt="Drop-In Mods">

#### Add Drop-Ins

Click the **Add Mods** button. This will open the system file explorer to the mods folder. Move all custom mods to that folder. When you've finished, press F5 while the launcher is focused to refresh the list.

You can also simply drag and drop the mod file onto the **Add Mods** button.
<img src="https://i.imgur.com/G4hXZe2.gif" height="75%" width="75%" alt="Add Drop-In Mods">

#### Remove Drop-Ins

To remove a drop-in mod, simply click the **Remove** button. If you delete a mod from the mods folder directly, press F5 while the launcher is focused to refresh the list.

#### Toggle Drop-Ins

You can toggle drop-in mods by clicking their respective toggle switch. When a drop-in is disabled, the `.disabled` extension is added to the mod file. The `.disabled` extension is removed upon being reenabled.

#### Mods Folder Location

You can find the mods folder in the instance folder for the corresponding server configuration (`.westeroscraft/instances/{SERVER}/mods`).

*[More information on where to find `.westeroscraft`](../wiki#launcher-data-folder).*

## Shaderpacks

Shaders dramatically increase the quality of the game's graphics. Please note that shaders will only run smoothly on powerful setups.

<img src="https://i.imgur.com/6U4HMaH.png" height="75%" width="75%" alt="Shader Options">

You can select your shaderpack both before and after you start the game. Selecting your pack before launch via the launcher can dramatically reduce lag and delays related to switching ingame. You may find this option on the bottom of the Mods settings tab. If you wish to switch shaders ingame, you may do so under Options > Video Settings > Shaders.

#### Add Shaderpacks
Click on the **+** button and drag shaders into the folder. Drag and drop is also enabled on the button, you may simply drop files ontop of it to move them to the shaderpack folder.

#### Remove Shaderpacks
Click on the **+** button and delete the pack you do not want. Note that WesterosCraft does provide a handful of shaders with our client. If you delete these, they will automatically be redownloaded (but not selected).

---
*Related Releases*
* *Mod Management added in [Alpha Update 17](https://github.com/WesterosCraftCode/ElectronLauncher/releases/tag/v0.0.1-alpha.17).*
* *Shader Options added in [v1.4.0](https://github.com/WesterosCraftCode/ElectronLauncher/releases/tag/v1.4.0).*