# Downloading and setup

**Note**: If you are looking for documentation on how to *contribute* to the mod, see the [main README](https://github.com/thomaswp/BeaverBuddies).

BeaverBuddies is a multiplayer mod, so you will need a friend to play with. You should chose who will be the "**Host**" and who will be the "**Client**". The Host should be able to port forward (there are many tutorials available, e.g. [here](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide)).

**Note**: BeaverBuddies is likely not compatible with other mods. If you have other mods installed, temporarily uninstall them before using BeaverBuddies.

Both the **Host** and the **Client** should follow these steps:

1. If you already have the [Mod Manager](https://mod.io/g/timberborn/m/mod-manager) installed, you can install BeaverBuddies using it. Simply search for BeaverBuddies. If so, skip to step 6.
2. If you are not already using mods, install BepInEx and [the TimberAPI mod](https://mod.io/g/timberborn/m/timberapi). See detailed installation instructions for both [here](https://timberapi.com/using_mods/manual_install/), or follow this guide to [installing mods](https://mod.io/g/timberborn/r/how-to-install-mods).
   * Make sure you are using a version compatible with BeaverBuddies, as described [here](https://github.com/thomaswp/BeaverBuddies/blob/master/BeaverBuddies/mod.json).
3. Run Timberborn once after BepInEx is installed to generate the needed folders.
4. Download the latest release of BeaverBuddies. Unzip the folder.
5. Place the folder into the BepInEx mods folder, e.g. `C:\Program Files (x86)\Steam\steamapps\common\Timberborn\BepInEx\plugins`. Your folder structure should look something like this:
```
BepInEx
- plugins
  - BeaverBuddies
    - BeaverBuddies.dll
    - TimberNet.dll
    - mod.json
```
6. Run Timberborn once. Then open the `...BepInEx/plugins/BeaverBuddies/config/ReplayConfig.json` file.
   * If this file is not generated, make sure you have correctly followed the above steps and then run Timberborn. If you have, something has gone wrong. Consider checking the `...BepInEx/LogOutput.txt` file, and if you see errors, file a bug report (see below).
7. Modify the file as follows:

For the **Host**: 
1. Set up port forwarding (see instructions above). By default, you can use the port 25565, or choose another port, but make sure to update the config for both the **Host** and **Client**.
2. Find your global IP address, e.g. from [this site](https://icanhazip.com/). Share this with the **Client**. 
3. Make sure the following fields are set in `ReplayConfig.json` (the other fields will not matter).
```
{
  ...
  "Mode": "Server",
  "Port": 25565
  ...
}
```

For the **Client**: Make sure the following fields are set in `ReplayConfig.json` (the other fields will not matter). Get the Host's IP Address and use it below where it says `host.ip.address`. If the host uses a port other than 25565, update that as well.
```
{
  ...
  "Mode": "Client",
  "ClientConnectionAddress": "host.ip.address",
  "Port": 25565
  ...
}
```

# Running a game

Once the set-up steps above have been completed once, connecting should be straightforward. Each party should follow the steps below:

**The Host**:
1. Launch Timberborn and load the map you want to host, as you normally would.
2. Wait until the client has connected. **Don't unpause**, and **don't tab out** of the game!
3. Unpause and play with your buddy!

**The Client**:
1. Close out of Timberborn completely.
2. **Wait** until the Host has fully loaded their map.
3. Launch Timberborn. Your game should almost immediately jump to a loading screen.
  * If not, see the Troubleshooting guide below.
4. Once loaded, let the Host know. Unpause and play with your buddy!


# Troubleshooting

## Q: How do I file a bug report, make a feature request, or ask a question?

**Note**: If making a bug report: Don't restart either Host or Client's game, since that will delete the logs that can help us diagnose the bug.

Make a GitHub account and post and issue [here](https://github.com/thomaswp/BeaverBuddies/issues). Follow the instructions in the "Bug Report" template. This may help us fix your issue.


## Q: The Client's game never connects to the server. What can I do?

* Make sure that the host has set up their `ReplayConfig.json` correctly (see above).
* Make sure that the client has set up their `ReplayConfig.json` file correctly using the Host's current IP address (this may have changed).
* Check to make sure the Host has appropriate port forwarding. The Host can verify this by loading a game, and then using [this website](https://www.yougetsignal.com/tools/open-ports/). The Host should type in the port they are using (probably 25565). If the port is not accessible, the Host has likely not set up port forwarding properly.

## Q: I'm getting a message that the Client desynced. What do I do?

First, don't forget to have the Host save the game. You should be able to reload from there.

Then, consider posting a bug report. See above.

Here are some tips that may help you stay connected:
* Make sure you're connecting properly. See the instructions above. 
* Make sure the host has loaded a fresh save and has not yet unpaused the game when the client connects.
* If you are loading a game with lots of progress, which you haven't tried with this mod before, try starting a new game instead. If the new game works, it may be something in your prior save that isn't fully supported yet by this mod. If you can identify what causes the desync, we can try to fix the issue.
* Make sure you aren't running any other mods along with BeaverBuddies. They will likely cause desyncs.

## Q: My game crashed. What do I do?
* File a bug report. See above.

