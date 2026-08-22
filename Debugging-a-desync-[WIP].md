**Note**: This page is a work in progress and is incomplete in sections.

If you want to make the biggest contribution to BeaverBuddies, the best way is be helping to track down and fix a desync. First make sure you've read [the contributing guide](https://github.com/thomaswp/BeaverBuddies/wiki/Contributing), including the page on how the mod works. That will build your understanding of what a desync is: the host game has a state that's diverged from one of the clients.

**Requirement**: In order to meaningfully debug desyncs, you're going to need 2 running instance of Timberborn (host and client). Generally, this requires two games keys, though some devs have gotten it to work by running one instance inside of a virtual machine. I've just bought a second copy on sale, since I'm happy to support the devs, but you can also do this with a patient friend who wants to improve the mod!

## Step 1: Reproduce the Desync

This is critical. If you can't reliably reproduce the desync, it will be very hard to know if you've fixed it. Not all desyncs are reliable; that's why some of them are persistent and not yet fixed. 

Your first step should be to ensure both the client and the server have **turned on detailed logging** in the mod settings. This will greatly speed up the process of tracking down a desync, as it produces as desync trace (described below), and finds desyncs sooner.

Ideally you want to create a save right *before* the desync happens, where you can be pretty confident it will occur within a minute of running the game at full speed. You might need to do a specific action to trigger it, but usually if you save *after* doing this action, you won't have to do it each time.

*Important Note*: If the desync happens because *user input* isn't being synced, that's a much easier fix, and likely means that the corresponding event is missing or incomplete. The [original contributing guide](https://github.com/thomaswp/BeaverBuddies/wiki/Contributing) will walk you through how to add an event.

## Step 2: Get a Desync Trace

Once you have hit the desync, don't reload the game. Open the client's Player.log and scroll to the bottom. You should see something like this:

```
Desync detected for tick 94!
========== Trace history ==========
[lots of text]
========== Desynced Log End ==========
```

You can see a full example of the desync we'll be working with here: [Desync v1.1.txt](https://github.com/user-attachments/files/31333386/Desync.v1.1.txt), and a sample of the log below:

<details>
<summary>Here's a sample of the log</summary>

```
========== Trace history ==========
(more traces...)
22c38830-c291-497f-7995-988cbd9619bc going to: SmallTank.Folktails(Clone)
4ad7c4d1-921b-44d9-816c-b9882e9c1a8c going to: Grill.Folktails(Clone)
Tick RNG; s0 before: 247FFE2A; Last entity: Bot.Folktails Timberbot 187 - 29724f4b-308a-9bc1-41cf-86a9ec3b6c14
60dab304-ea3b-4037-96a1-2291d3d9346b going to: Shower.Folktails(Clone)
18a5ed90-e9a6-4fc5-b910-3388f13dc54c going to: ContemplationSpot.Folktails(Clone)
----------------------------------
(more traces...)
Tick RNG; s0 before: FFD3FE85; Last entity: BeaverAdult Olkath - 7d9560ec-c470-47a6-a3ef-4d49569b1f14
Tick RNG; s0 before: 98C86776; Last entity: BeaverAdult Olkath - 7d9560ec-c470-47a6-a3ef-4d49569b1f14
Tick RNG; s0 before: 2ED20F92; Last entity: BeaverAdult Olkath - 7d9560ec-c470-47a6-a3ef-4d49569b1f14
5c07cca2-352e-46ce-9a9d-04b9e5843601 going to: ContemplationSpot.Folktails(Clone)
306217fd-eacb-41b4-87bb-a8b5c6e14e1b going to: Bakery.Folktails(Clone)
[... Omitted ...]
----------------------------------
========== Shared History for Desynced Tick 94 ==========
Tick 94 started
Updating water map columns with hash C3C5D2E3
Updating water map column counts with hash BC09FD2F
Updating moisture levels with hash A76564F0
Tick RNG; s0 before: 0646C6D4; Last entity:  - 
Tick RNG; s0 before: 221A3286; Last entity:  - 
Tick RNG; s0 before: 7D0B0BE9; Last entity:  - 
Tick RNG; s0 before: 19A9B998; Last entity:  - 
Tick RNG; s0 before: 29E9AC1F; Last entity:  - 
Tick RNG; s0 before: DA9425A6; Last entity: Bot.Folktails Timberbot 161 - 2fb9b615-f128-4e80-a3be-d4201750ed8e
Tick RNG; s0 before: FFE5295E; Last entity: Bot.Folktails Timberbot 161 - 2fb9b615-f128-4e80-a3be-d4201750ed8e
Tick RNG; s0 before: ABD42A43; Last entity: Bot.Folktails Timberbot 161 - 2fb9b615-f128-4e80-a3be-d4201750ed8e
2fb9b615-f128-4e80-a3be-d4201750ed8e going to: (103.76, 2.00, 129.28)
  at BeaverBuddies.DesyncDetecter.DesyncDetecterService.Trace (System.String message, System.Boolean warnIfNotDebug) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.DesyncDetecter.WalkerFindPathPatcher.Prefix (Timberborn.WalkingSystem.Walker __instance, Timberborn.WalkingSystem.IDestination destination) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.WalkingSystem.Walker.FindPath_Patch1 (Timberborn.WalkingSystem.Walker , Timberborn.WalkingSystem.IDestination ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.WalkingSystem.Walker.GoTo (Timberborn.WalkingSystem.IDestination destination) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at Timberborn.WalkingSystem.WalkToPositionExecutor.Launch (UnityEngine.Vector3 position) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at Timberborn.Wandering.WanderRootBehavior.WanderAround () [0x00000] in <8ec5c4a619524fdcbb82e7562b4991a8>:0 
  at Timberborn.Wandering.WanderRootBehavior.WalkToRandomDestination () [0x00000] in <8ec5c4a619524fdcbb82e7562b4991a8>:0 
  at Timberborn.Wandering.WanderRootBehavior.Decide (Timberborn.BehaviorSystem.BehaviorAgent agent) [0x00000] in <8ec5c4a619524fdcbb82e7562b4991a8>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.ProcessBehavior (Timberborn.BehaviorSystem.Behavior behavior) [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.ProcessBehaviors () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.Tick () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.TickSystem.MeteredTickableComponent.Tick () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at Timberborn.TickSystem.TickableEntity.TickTickableComponents () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntity.Tick_Patch1 (Timberborn.TickSystem.TickableEntity ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntityBucket.TickAll_Patch1 (Timberborn.TickSystem.TickableEntityBucket ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickableBucketService.TickNextBucket () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at BeaverBuddies.TickingService.TickReplayServiceOrNextBucket (Timberborn.TickSystem.TickableBucketService __instance) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickingService.TickBuckets (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickableBucketServiceTickUpdatePatcher.Prefix (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableBucketService.TickBuckets_Patch1 (Timberborn.TickSystem.TickableBucketService , System.Int32 ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.Ticker.Update_Patch1 (Timberborn.TickSystem.Ticker , System.Single ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickerUnityAdapter.Update () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
[... Omitted ...]
========== Desynced Trace ==========
---------- My Trace ----------
Tick RNG; s0 before: B4FB5726; Last entity: BeaverAdult Jijel - 959892c0-a2f2-426d-8c6b-b59fef16b4ad
  at BeaverBuddies.DesyncDetecter.DesyncDetecterService.Trace (System.String message, System.Boolean warnIfNotDebug) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.DeterminismService.get_ShouldFreezeSeed () [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.DeterminismService.ShouldUseNonGameRNG () [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.RandomRangeIntPatcher.Prefix (System.Int32 inclusiveMin, System.Int32 exclusiveMax, System.Int32& __result) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.Common.RandomNumberGenerator.Range_Patch1 (Timberborn.Common.RandomNumberGenerator , System.Int32 , System.Int32 ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.Common.RandomNumberGenerator.RandomElement[T] (System.Collections.Generic.IEnumerable`1[T] source) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.Common.RandomNumberGenerator.TryGetEnumerableElement[T] (System.Collections.Generic.IEnumerable`1[T] source, T& randomElement) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.SlotSystem.SlotManager.TryGetUnassignedSlot (Timberborn.SlotSystem.ISlot& unassignedSlot) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.SlotManager.AddEnterer (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.FixedSlotManager.OnEntererAdded (System.Object sender, Timberborn.EnterableSystem.EntererAddedEventArgs e) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.EnterableSystem.Enterable.Add (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.EnterableSystem.Enterer.Enter (Timberborn.EnterableSystem.Enterable enterable) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.WalkingSystem.WalkInsideExecutor.Tick (System.Single deltaTimeInHours) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.TickRunningExecutor () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.Tick () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.TickSystem.MeteredTickableComponent.Tick () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at Timberborn.TickSystem.TickableEntity.TickTickableComponents () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntity.Tick_Patch1 (Timberborn.TickSystem.TickableEntity ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntityBucket.TickAll_Patch1 (Timberborn.TickSystem.TickableEntityBucket ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickableBucketService.TickNextBucket () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at BeaverBuddies.TickingService.TickReplayServiceOrNextBucket (Timberborn.TickSystem.TickableBucketService __instance) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickingService.TickBuckets (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickableBucketServiceTickUpdatePatcher.Prefix (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableBucketService.TickBuckets_Patch1 (Timberborn.TickSystem.TickableBucketService , System.Int32 ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.Ticker.Update_Patch1 (Timberborn.TickSystem.Ticker , System.Single ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickerUnityAdapter.Update () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
[... Omitted ...]
... (more traces)
---------- Other Trace ----------
Tick RNG; s0 before: B4FB5726; Last entity: BeaverAdult Satizix - 9f67451b-7ebc-461d-8cdf-de1c12a5e3dd
  at BeaverBuddies.DesyncDetecter.DesyncDetecterService.Trace (System.String message, System.Boolean warnIfNotDebug) [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at BeaverBuddies.DeterminismService.get_ShouldFreezeSeed () [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at BeaverBuddies.DeterminismService.ShouldUseNonGameRNG () [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at BeaverBuddies.RandomRangeIntPatcher.Prefix (System.Int32 inclusiveMin, System.Int32 exclusiveMax, System.Int32& __result) [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.Common.RandomNumberGenerator.Range_Patch1 (Timberborn.Common.RandomNumberGenerator , System.Int32 , System.Int32 ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.Common.RandomNumberGenerator.RandomElement[T] (System.Collections.Generic.IEnumerable`1[T] source) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.Common.RandomNumberGenerator.TryGetEnumerableElement[T] (System.Collections.Generic.IEnumerable`1[T] source, T& randomElement) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.SlotSystem.SlotManager.TryGetUnassignedSlot (Timberborn.SlotSystem.ISlot& unassignedSlot) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.SlotManager.AddEnterer (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.FixedSlotManager.OnEntererAdded (System.Object sender, Timberborn.EnterableSystem.EntererAddedEventArgs e) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.EnterableSystem.Enterable.Add (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.EnterableSystem.Enterer.Enter (Timberborn.EnterableSystem.Enterable enterable) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.WalkingSystem.WalkInsideExecutor.Tick (System.Single deltaTimeInHours) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.TickRunningExecutor () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.Tick () [0x00000] in <e731a7f3d8e44a6d98b598466c91ab72>:0 
  at Timberborn.TickSystem.MeteredTickableComponent.Tick () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at Timberborn.TickSystem.TickableEntity.TickTickableComponents () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntity.Tick_Patch1 (Timberborn.TickSystem.TickableEntity ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntityBucket.TickAll_Patch1 (Timberborn.TickSystem.TickableEntityBucket ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickableBucketService.TickNextBucket () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at BeaverBuddies.TickingService.TickReplayServiceOrNextBucket (Timberborn.TickSystem.TickableBucketService __instance) [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at BeaverBuddies.TickingService.TickBuckets (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at BeaverBuddies.TickableBucketServiceTickUpdatePatcher.Prefix (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <11e4f3bf791e41a99caca2ab1db05f51>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableBucketService.TickBuckets_Patch1 (Timberborn.TickSystem.TickableBucketService , System.Int32 ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.Ticker.Update_Patch1 (Timberborn.TickSystem.Ticker , System.Single ) [0x00000] in <c885cb095a2f4b47beab934d510aafd0>:0 
  at Timberborn.TickSystem.TickerUnityAdapter.Update () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
--------------
========== Desynced Log End ==========
```
</details>

Fortunately, we don't have to read the log directly. We can paste it (or the entire Player.log file) into https://thomaswp.github.io/BBDesyncViewer/ for a nice, readable format (described below).

## Step 3: Interpreting the Trace

A desync trace has 3 sections:
* The history of traced events from prior ticks (when the game was still synced, as far as we can tell)
* The shared (identical) history of traced events for this tick
* The divergent events for this client (where the log was) and the host.

If we put the log above into [BBDesyncViewer](https://thomaswp.github.io/BBDesyncViewer/), we get can easily browse those sections:

<img width="915" height="888" alt="image" src="https://github.com/user-attachments/assets/38862319-59d0-4670-a07b-26e88c477eaa" />

We usually care most about the last part, shown here as a diff. Each row of the diff happened either for only one game (blue or red), or both both (shown in green). For this example, we can see that in tick 94, first, the client/server are in sync as three Beavers (or bots), who are identified by their `EntityID` (a random GUID) decide where to go to next. Then the desync happens. The server has a "Tick RNG" event (red) that the client doesn't. This event happens when the game code uses a random number generator (RNG) during a tick. These should always happen in sync, but not here.

We can expand this or any row to see the stack trace. The stack trace isn't an error: this is the trace of calls leading up to the RNG event we logged. If something's out of place, that trace can help us understand why.

```
  at BeaverBuddies.DesyncDetecter.DesyncDetecterService.Trace (System.String message, System.Boolean warnIfNotDebug) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.DeterminismService.get_ShouldFreezeSeed () [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.DeterminismService.ShouldUseNonGameRNG () [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.RandomRangeIntPatcher.Prefix (System.Int32 inclusiveMin, System.Int32 exclusiveMax, System.Int32& __result) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.Common.RandomNumberGenerator.Range_Patch1 (Timberborn.Common.RandomNumberGenerator , System.Int32 , System.Int32 ) [0x00000] in :0 
  at Timberborn.Common.RandomNumberGenerator.RandomElement[T] (System.Collections.Generic.IEnumerable`1[T] source) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.Common.RandomNumberGenerator.TryGetEnumerableElement[T] (System.Collections.Generic.IEnumerable`1[T] source, T& randomElement) [0x00000] in <88d60edfd568470baf4477abc48c8bd0>:0 
  at Timberborn.SlotSystem.SlotManager.TryGetUnassignedSlot (Timberborn.SlotSystem.ISlot& unassignedSlot) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.SlotManager.AddEnterer (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.SlotSystem.FixedSlotManager.OnEntererAdded (System.Object sender, Timberborn.EnterableSystem.EntererAddedEventArgs e) [0x00000] in <01e6920397e44142914ac7597b51cd85>:0 
  at Timberborn.EnterableSystem.Enterable.Add (Timberborn.EnterableSystem.Enterer enterer) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.EnterableSystem.Enterer.Enter (Timberborn.EnterableSystem.Enterable enterable) [0x00000] in <5e5b420eba4344928f55a57f0a21bf1c>:0 
  at Timberborn.WalkingSystem.WalkInsideExecutor.Tick (System.Single deltaTimeInHours) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at Timberborn.BehaviorSystem.BehaviorManager.TickRunningExecutor () [0x00000] in :0 
  at Timberborn.BehaviorSystem.BehaviorManager.Tick () [0x00000] in :0 
  at Timberborn.TickSystem.MeteredTickableComponent.Tick () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at Timberborn.TickSystem.TickableEntity.TickTickableComponents () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntity.Tick_Patch1 (Timberborn.TickSystem.TickableEntity ) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntityBucket.TickAll_Patch1 (Timberborn.TickSystem.TickableEntityBucket ) [0x00000] in :0 
  at Timberborn.TickSystem.TickableBucketService.TickNextBucket () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at BeaverBuddies.TickingService.TickReplayServiceOrNextBucket (Timberborn.TickSystem.TickableBucketService __instance) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickingService.TickBuckets (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at BeaverBuddies.TickableBucketServiceTickUpdatePatcher.Prefix (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in <6ac3db2180a54dadab3e2ddd39b5e46a>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableBucketService.TickBuckets_Patch1 (Timberborn.TickSystem.TickableBucketService , System.Int32 ) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.Ticker.Update_Patch1 (Timberborn.TickSystem.Ticker , System.Single ) [0x00000] in :0 
  at Timberborn.TickSystem.TickerUnityAdapter.Update () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
```

The stack trace shows that this random happened because a worker (e.g., a beaver) walked into a building and needed to be assigned to a slot (e.g., a work slot), which are assigned randomly. So why did that happen only on the server?

## Step 4: Add More Trace Events

The worker entered the building for some reason, and we can speculate, but the only real way to find out is to add more trace events further up the stack trace. Its a form of binary search: if these new traced events are in sync on the server and client, then we know the desync happened between them and the RNG call. Otherwise, they happened earlier (maybe even in a previous frame). 

The existing trace patches are in a monofile (sorry) called DesyncPatches.cs. Let's start with tracing whenever a worker enters a building:

```csharp
    // This adds a prefix patch the Enterer.Enter method.
    [HarmonyPatch(typeof(Enterer), nameof(Enterer.Enter))]
    public class EntererEnterPatcher
    {
        // If we set the type to void, it won't interfere with the original method.
        // Note that the parameters have to match the original method's parameters exactly,
        // and we can also add a __instance parameter to get the instance of the class,
        // since this is a static method.
        static void Prefix(Enterer __instance, Enterable enterable)
        {
            // We always have to add this statement to ensure these don't happen unless detailed
            // logging is turned on, since they do add a performance cost.
            if (!Settings.Debug) return;

            // When possible, we want to parameterize the trace message with any details that might
            // diverge between the two games.
            // In general, try to write these in as null-safe a way as possible; we wouldn't
            // want a trace call to crash the game!
            var entererEntityId = __instance.GetComponent<EntityComponent>()?.EntityId;
            var enterableEntityId = enterable?.GetComponent<EntityComponent>()?.EntityId;
            var enterableName = enterable?.GameObject?.name;
            DesyncDetecterService.Trace($"Entity {entererEntityId} entering {enterableName} ({enterableEntityId})");
        }
    }
```


To speed up the process, since it can take a while to recreate the desync, we might want to add a few traced events at a time at different points in the stack trace. As long as they don't require a bunch of computation, it shouldn't hurt performance much, and it may help us catch other desyncs in the future. We'll also trace when the `SlotManager` itself adds an enterer (this probably isn't it, since `Enterer.Enter` almost always call this, but it doesn't hurt) and whenever a behavior ticks (this is more fruitful and could help with other behavior-related desyncs).

```csharp
    [HarmonyPatch(typeof(SlotManager), nameof(SlotManager.AddEnterer))]
    public class SlotManagerAddEntererPatcher
    {
        static void Prefix(SlotManager __instance, Enterer enterer)
        {
            if (!Settings.Debug) return;
            var entererEntityId = enterer.GetComponent<EntityComponent>()?.EntityId;
            DesyncDetecterService.Trace($"SlotManager adding enterer {entererEntityId}");
        }
    }

    [HarmonyPatch(typeof(BehaviorManager), nameof(BehaviorManager.TickRunningExecutor))]
    public class BehaviorManagerTickRunningExecutorPatcher
    {
        static void Prefix(BehaviorManager __instance)
        {
            if (!Settings.Debug) return;
            var runningExecutorType = __instance._runningExecutor?.GetType().Name;
            var elapsedTime = __instance._runningExecutorElapsedTime;
            DesyncDetecterService.Trace($"BehaviorManager ticking executor {runningExecutorType} with last elapsed time {elapsedTime}");
        }
    }
```

## Step 5. Iterating Until You Find the Cause

<img alt="image" src="https://github.com/user-attachments/assets/05bbd276-aaac-482a-b0fb-a05a1179df79" />

```
  at BeaverBuddies.DesyncDetecter.DesyncDetecterService.Trace (System.String message, System.Boolean warnIfNotDebug) [0x00000] in :0 
  at BeaverBuddies.DesyncDetecter.EntererEnterPatcher.Prefix (Timberborn.EnterableSystem.Enterer __instance, Timberborn.EnterableSystem.Enterable enterable) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.EnterableSystem.Enterer.Enter_Patch1 (Timberborn.EnterableSystem.Enterer , Timberborn.EnterableSystem.Enterable ) [0x00000] in :0 
  at Timberborn.WalkingSystem.WalkInsideExecutor.Tick (System.Single deltaTimeInHours) [0x00000] in <3a4beabe2baf40a4a3928a5ea8b0dd8f>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.BehaviorSystem.BehaviorManager.TickRunningExecutor_Patch1 (Timberborn.BehaviorSystem.BehaviorManager ) [0x00000] in :0 
  at Timberborn.BehaviorSystem.BehaviorManager.Tick () [0x00000] in :0 
  at Timberborn.TickSystem.MeteredTickableComponent.Tick () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at Timberborn.TickSystem.TickableEntity.TickTickableComponents () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntity.Tick_Patch1 (Timberborn.TickSystem.TickableEntity ) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableEntityBucket.TickAll_Patch1 (Timberborn.TickSystem.TickableEntityBucket ) [0x00000] in :0 
  at Timberborn.TickSystem.TickableBucketService.TickNextBucket () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
  at BeaverBuddies.TickingService.TickReplayServiceOrNextBucket (Timberborn.TickSystem.TickableBucketService __instance) [0x00000] in :0 
  at BeaverBuddies.TickingService.TickBuckets (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in :0 
  at BeaverBuddies.TickableBucketServiceTickUpdatePatcher.Prefix (Timberborn.TickSystem.TickableBucketService __instance, System.Int32 numberOfBucketsToTick) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.TickableBucketService.TickBuckets_Patch1 (Timberborn.TickSystem.TickableBucketService , System.Int32 ) [0x00000] in :0 
  at MonoMod.Utils.DynamicMethodDefinition.Timberborn.TickSystem.Ticker.Update_Patch1 (Timberborn.TickSystem.Ticker , System.Single ) [0x00000] in :0 
  at Timberborn.TickSystem.TickerUnityAdapter.Update () [0x00000] in <0e65c5645ee94b28acdd04880eeeab99>:0 
```

## Common Desync Scenarios

There are a few scenarios we might look out for:

1. **Extra Event**: This is when an event happens for just 1 machine, so the desync trace starts with one extra event and is otherwise similar (though sometimes it diverges later too, because of ripple effects). This suggests that something *happened* on one machine but not on the other. These are usually the easiest to fix because we just have to figure out why that happened.
2. **Desynced RNG**: The first desynced event is "Tick RNG", meaning that the random number generator (RNG) is desynced. This usually happens because *something* is using the sycned game-related RNG for a non-game calculation that doesn't need to be sycned. For example, it might 
3. **Beaver Behavior**: Sometimes the first difference is simply that a beaver makes a different choice on the client vs the server (goes to Building A vs B).

Each of these scenarios requires a different debugging approach, descried below. Importantly, these 3 scenarios are not mutually exclusive. You might start with Desynced RNG, but discover that the cause is actually desynced beaver behavior, where only one game need to use RNG. If your hypothesized desync cause updates as you debug, you can switch to a different strategy.

### When an event happens for just 1 machine

### When Tick RNG is is the first desynced event


