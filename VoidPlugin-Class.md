This class is necessary for Void Manager to manage the mod. If a mod file does not have this class, Void Managers additional functions will not be loaded and the mod will be treated as a normal BepInEx plugin. It contains some overridable objects however they are all assigned automatically, the only one users may desire to change is `MPType` to change the mods multiplayer requirement. For standardization, name this extension class `VoidManagerPlugin`.

## Example
```c#
class VoidManagerPlugin : VoidManager.VoidPlugin
{
    public override MultiplayerType MPType => MultiplayerType.Client;
}
```
_**Having the above class within your mod, with references setup correctly, the mod will be detected by Void Manager.**_

## Overridable Objects

### Author 
Visible to users in game via the F5 menu

### Description 
Visible to users in game via the F5 menu

### MPType

**MPType** is used to signal for the mod loader which clients need the mod for multiplayer connectivity. The available codes can be found in the enum at `VoidManager.MPModChecks.MultiplayerType`. There are 4 options available at this time:

-    `Hidden`          - No requirements, hidden from other clients. Used for debug/private mods.
-    `Client`          - No requirements, used for client side mods.
-    `Unspecified`     - Default for un-managed mods. These can be blocked/allowed based on the host.
-    `All`             - The host and clients must have this mod. Users without will be kicked.

In the cases of `All`, Hash values are passed from client to host to verify integrity and version of the mod files.
```c#
public override MultiplayerType MPType => MultiplayerType.Unspecified;
```