If you want to make the biggest contribution to BeaverBuddies, the best way is be helping to track down and fix a desync. First make sure you've read [the contributing guide](https://github.com/thomaswp/BeaverBuddies/wiki/Contributing), including the page on how the mod works. That will build your understanding of what a desync is: the host game has a state that's diverged from one of the clients.

**Requirement**: In order to meaningfully debug desyncs, you're going to need 2 running instance of Timberborn (host and client). Generally, this requires two games keys, though some devs have gotten it to work by running one instance inside of a virtual machine. I've just bought a second copy on sale, since I'm happy to support the devs, but you can also do this with a patient friend who wants to improve the mod!

## Step 1: Reproduce the Desync

This is critical. If you can't reliably reproduce the desync, it will be very hard to know if you've fixed it. Not all desyncs are reliable; that's why some of them are persistent and not yet fixed. 

Your first step should be to ensure both the client and the server have **turned on detailed logging** in the mod settings. This will greatly speed up the process of tracking down a desync, as it produces as desync trace (described below), and finds desyncs sooner.

Ideally you want to create a save right *before* the desync happens, where you can be pretty confident it will occur within a minute of running the game at full speed. You might need to do a specific action to trigger it, but usually if you save *after* doing this action, you won't have to do it each time.

*Important Note*: If the desync happens because *user input* isn't being synced, that's a much easier fix, and likely means that the corresponding event is missing or incomplete. The [original contributing guide](https://github.com/thomaswp/BeaverBuddies/wiki/Contributing) will walk you through how to add an event.

## Step 2: Get a Desync Trace

Once you have hit the desync, don't reload the game. Open your player log and scroll to the bottom. You should see something like this:

```
```