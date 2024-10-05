# Downloading and setup

BeaverBuddies is a multiplayer mod, so you will need a friend to play with. You should chose who will be the "**Host**" and who will be the "**Client**". The Host should be able to port forward (discussed below).

Unless otherwise indicated, both the **Host** and the **Client** should follow these steps:

**TL;DR**: If you know what you're doing, simply have both Host and Client install the mod, and make sure the Host has forwarded port 25565. Then skip to [the next section](#Running-a-game).

**Note**: BeaverBuddies is likely not compatible with other mods. If you have other mods installed, temporarily uninstall/disable them before using BeaverBuddies (the Mod Manager mod makes this easier - see below).

## Installing BeaverBuddies (Steam)

*Note*: This method will be officially supported on 10/10/2024, when Timberborn Update 6 goes live. Until then, you can [switch to the experimental branch](https://steamcommunity.com/app/1062090/discussions/4/3195864334794799969/) and [join the private workshop group](https://steamcommunity.com/sharedfiles/filedetails/?id=3262168856).

If you are using Steam, please install BeaverBuddies through the Timberborn Workshop on Steam. *This is the preferred method* as it will ensure the mod is setup properly and updated.

Simply go to the [BeaverBuddies workshop item](https://steamcommunity.com/sharedfiles/filedetails/?id=3293380223) and hit the (+ Subscribe) button. Try launching Timberborn, and the Mod should appear in your Mods list at launch.

![image](https://github.com/user-attachments/assets/82489f01-3624-45ec-923a-cd214d843295)

*Note*: BeaverBuddies is likely not compatible with other Mods at this time (see more [here](https://github.com/thomaswp/BeaverBuddies/wiki#q-what-other-mods-work-with-beaverbuddies)), so make sure they're also unchecked.


## Installing BeaverBuddies (non-Steam)

*Note*: This method will be officially supported on 10/10/2024, when Timberborn Update 6 goes live. Until then, you can use the [old guide](https://github.com/thomaswp/BeaverBuddies/wiki/Installation-and-Running/ec4184b5d31f2e5317861b717507a47c48fcef1e).

[This guide from Mod.io](https://mod.io/g/timberborn/r/how-to-install-mods) explains how to install Mods without Steam, using the Mods folder.

The recommended method for installing Beaver Buddies is to use the [Mod Manager](https://mod.io/g/timberborn/m/mod-manager). This allows you to easily enable/disable the mod. Follow these steps:
1. If you have not already installed the  [Mod Manager](https://mod.io/g/timberborn/m/mod-manager) mod, do so (see links above for guides to installing a mod).
2. Open Timberborn and click the "Mod manager" button in the main menu (it may just appear as a link).
3. Search "Beaver Buddies" and click "Download".

![image](https://github.com/thomaswp/BeaverBuddies/assets/1750176/9dcfbdb6-7465-43e9-9b54-a31e07db1a15)

4. If you have other mods installed, you should disable them using the Mod Manager them before using BeaverBuddies.
5. Click the [X] to exit Timberborn.
6. Restart. You're done! Beaver Buddies and its dependencies should be installed.

If you do not want to use the Mod Manager:
1. Download the latest release of [BeaverBuddies](https://mod.io/g/timberborn/m/beaverbuddies) and [TimberAPI](https://mod.io/g/timberborn/m/timberapi).
   * Make sure you are using a version of TimberAPI compatible with BeaverBuddies, as described [here](https://github.com/thomaswp/BeaverBuddies/blob/master/BeaverBuddies/mod.json).
2. Install them using [these instructions](https://mod.io/g/timberborn/r/how-to-install-mods)

## Port Forwarding

Make sure that the **Host** has set up port forwarding to port 25565 on their computer. User @skoapie created [[this guide|Port Forwarding Guide]] for BeaverBuddies. There are many tutorials on the internet for how to set up port forwarding, e.g. [here](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide).

If you don't want to port forward, you can check out other options like [Hamachi](https://vpn.net/), which can simulate LAN play for free for small groups of players.

# Running a game

Once the set-up steps above have been completed once, connecting should be straightforward. Each party should follow the steps below:

**The Host**:
1. Find your global IP address, e.g. from [this site](https://icanhazip.com/). Share this with the **Client**. 
2. If you want to start from a new game, create a new game and save it, then exit to the Main Menu.
3. From the main menu, select "Load game", and find the save you want to host.
4. Click the "Host co-op game" button (instead of "Load"):

![image](https://github.com/thomaswp/BeaverBuddies/assets/1750176/f999cf5b-7362-4c2c-b06c-de2efa7e092f)

5. When the game has loaded, let the Client know to connect.
6. Wait until the client has connected. It is recommend to wait until the client has connected to unpause.
7. Unpause and play with your buddy!

**The Client**:
1. Launch Timberborn and wait for the Host to start loading. They do not have to fully load the game before you join.
2. Click the "Join co-op game" button.
3. Type in the Host's global IP address (see instructions above for how to get it), and click "Ok".
   * If you receive a connection error, see the Troubleshooting guide below.
4. Once loaded, let the Host know. Unpause and play with your buddy!


# Troubleshooting

## Q: How do I file a bug report, make a feature request, or ask a question?

**Note**: If making a bug report: Don't restart either Host or Client's game, since that will delete the logs that can help us diagnose the bug.

Make a GitHub account and post and issue [here](https://github.com/thomaswp/BeaverBuddies/issues). Follow the instructions in the "Bug Report" template. This may help us fix your issue.


## Q: The Client's game never connects to the server. What can I do?

* Make sure that the client has correctly typed in the Host's **current** IP address (this may have changed).
* Check to make sure the Host has appropriate port forwarding. The Host can verify this by loading a game, and then using [this website](https://www.yougetsignal.com/tools/open-ports/). The Host should type in the port they are using (probably 25565). If the port is not accessible, the Host has likely not set up port forwarding properly.
* If using a port other than 25565, make sure that the host has set up their `ReplayConfig.json` correctly (see above).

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

