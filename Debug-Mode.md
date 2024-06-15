If you are having a desync and a developer asks you to enable debug mode, here's how:
* Open your BeaverBuddies mod folder
  * This is inside your Timberborn game folder, under `Timberborn/BepInEx/plugins/BeaverBuddies`
* Open `BeaverBuddies/configs/ReplayConfig.json`
* Edit the file to set "Debug": true, like so (Don't forget to save the file!):
```json
{
  ...
  "Debug": true
  ...
}
```
* Ensure that *both* the Server and Client have taken this step.
* Play your co-op game as normal. You may notice some additional lag, especially at the beginning of the game - this is normal.
* Your desync should happen again, possibly sooner. When it does, add both the Server's and the Client's log files to your issue, as [described here](https://github.com/thomaswp/BeaverBuddies/wiki/Installation-and-Running#q-how-do-i-file-a-bug-report-make-a-feature-request-or-ask-a-question).
* When you have finished, turn off debug mode by reopening `BeaverBuddies/configs/ReplayConfig.json` and setting `"Debug": false`.