### NOTE: this document is periodically being updated based on benchmarks from players, so this information may change in the future

# Base & Automation Performance

The objective of this document is to provide a list of tips and tricks to help you optimize the performance of your Meatballcraft base. 

None of the suggestions here should be taken as an 'automation bible' or as 'the best possible way' to do something. For most people that play Meatballcraft, the level of performance optimization explained here will not be necessary.

Most of the effects listed here become relevant only after bases become massive, with hundreds or thousands of running machines. If this description matches your base, you may want to read this.

If you are an early game player, some of the info here can still be useful, and it may save you some time to rebuild or reconfigure an automation line if/when you progress far into the pack.

## TPS Explained

Ticks per second (TPS) is the number that determines how fast your Minecraft world is running. 

Most functions in the game that control what happens in your world depend on how often the game ticks.

At its normal state, Minecraft runs in 20 TPS, with 50 milliseconds per tick (MSPT).

If something in-game takes a lot of effort for the code to do, that task may take longer than 50 milliseconds. If that happens, a tick is delayed, and your game runs slower. This will lead to lag, in the form of delays when opening machines, moving items, and doing recipes.

The command `/spark profiler start --timeout <seconds>` will let you know the state of your TPS and MSPT. If TPS is less than 20, and if MSPT is more than 50, you are lagging.

Just a bit of lag may be ok in some situations, but it will make gameplay less fun.

## Applied Energistics

In general, your base will have a main AE2 network doing most of the automation management; this is where you will setup your autocrafting, and most of your storage will be accessible to this AE2 network.

To set up automations for most things in the pack, your main AE2 network will have to provide resources to automations, and have some way to access what is being produced by these automations.

In terms of providing resources to external setups, these are the various options available:
- Export interfaces [recommended, almost always the best option] (see [Resource Transfer](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#resource-transfer) section on how to move resources between machines)
- Proper looped subnet interaction [recommended] (see [Subnetting](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#subnetting) section)
- Interfaces stocking slots [useful sometimes] (see Resource Transfer section on how to move resources between machines)
- Export buses [discouraged, generally laggy]

In terms of accessing the products of a given automation, these are the various options available:
- Storage bus on external storage [recommended] (see [Resource Storage](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#resource-storage) section for good options)
- Proper looped subnet interaction [recommended] (see [Subnetting](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#subnetting) section)
- Storage bus on external Export Interface [recommended] (see [Subnetting](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#subnetting) section)
- Import interface directly in main AE2 network [discouraged, makes for a base that is hard to manage]
- Import bus directly in main AE2 network [discouraged, laggy, makes for a base that is hard to manage]

In a 'perfectly optimized' world, your AE2 network would expose automation resources solely using export interfaces and proper looped subnet interactions, and it would access automation results using storage buses and proper looped subnet interactions.

In reality, there are cases where all the other available tools will be quite useful, but if you find yourself handling everything using Export Buses and Import Buses, maybe it is time to start looking into Export Interfaces and Import Interfaces.

## Passive & Autocrafting

When a machine (or an altar, or a multiblock) is doing something (crafting, making energy) it takes more MSPT than it would if it was just sitting there.

Because of this, a good rule of thumb is to not run machines for things you do not need.

### Passive Machine Throttling

If you have a machine running passively, it is good to make it stop after a certain amount of product has been made. 

For most single-block machines, and most multiblocks, they will stop working if their outputs are full, so those are easy. Pushing into a Drawer, or using the Import Interface on a partitioned subnet are good ways to do it (more info in resource storage section). In these cases, it is a good idea to keep your buffers small; if you do not need to store a billion Stellar Alloy, do not store a billion Stellar Alloy.

In some cases, though, you may need some sort of redstone or logic system to prevent a crafting mechanic from running continuously. The Thaumatorium and the Elven Gateway are examples of setups that may need something like this.

For these systems, there are a variety of tools, listed here:
- XNet logic channels [good and recommended]
- Super Factory Manager logic [good and recommended]
- ProjectRed red alloy wire and logic gates [good and recommended]
- Level Emitters [medium, never attach to your main AE2 network, still recommended]
- EnderIO redstone conduits [medium]
- Structureducts and redstone relays [medium]
- RFTools redstone blocks [medium]
- Vanilla redstone [Projected is better, but sometimes it comes in handy]

### Mass Autocrafting

If you are requesting recipes using AE2, the machines involved will only run if AE2 sends items to them. 

If you have a large nested recipe going through the same machine or the same Molecular Assembler, it will be running longer. If this happens to lots of machines, you will start lagging after requesting large recipes.

In general, the Meatballcraft gameplay loop favors passive setups over large autocrafts, but if you are running a large autocraft, it is a good idea to split recipes between multiple machines, so that each one runs for a shorter amount of time.

### Level Maintainer Subnets

In many automations, it may be useful, or even encouraged, to use the Better Level Maintainer to automatically request recipe in a subnet (see [Subnetting](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#subnetting) section for ways to make this subnet interact with your main network efficiently), effectively making it act as a passive setup. This may be the case for PackagedAuto automation, and if you want to run multiple recipes on the same machine.

For these cases, it is generally preferable to request large batches of items in infrequent intervals.

I.E. Requesting 10 Fusion Coils every 1 second is worse for TPS than requesting 100 Fusion Coils every 10 seconds.

### Passive VS Level Maintaining

In many cases, making a truly passive setup using XNet or Super Factory Manager (more info on [Resource Transfer](https://github.com/sainagh/meatballcraft/wiki/The-Great-Automation-Performance-Doc#resource-transfer) section) will be better for TPS when compared to a Lavel Maintainer subnet, but in many cases Level Maintainers will help reduce machine count. 

Neither option is objectively better in all cases, and it is good to use both, but a well-performing base has more passive setups than Level Maintainers.

If you find yourself automating everything using Level Maintainers, it will probably become too much for your game to handle, while passive setups scale a better in terms of performnce.

## Resource Storage

## Resource Transfer

## Subnetting

## Centralized VS Decentralized

For the sake of this section of the document, refer to these definitions. In reality, your bases will always be a mix of both, so these definitions are intenttionally 'extreme' to show the two ends of the spectrum.

- **Centralized Automation**: everything that you automate goes through your main AE2 network, which is used to route all automations to all other automations. Example: 
1. All EMC ingots are handled by a single EMC Link with a Storage Bus; 
2. The relevant ingots are pulled from the AE2 network (using conduits, xNet, etc.) into Alloy Furnaces to make alloys, which are sent to storage (drawers, danks, etc) that is accessible to the main AE2 net; 
3. The relvant alloys and ingots are pulled from the AE2 network (using conduits, xNet, etc.) into Compactors to make plates, which are sent to storage (drawers, danks, etc) that is accessible to the main AE2 net;

- **Decentralized Automation**: only the final products of your automations go through your main AE2 network; if an item is an intermediate product, it is not sent to your main AE2 network. Example:
1. All EMC ingots are handled by a single EMC Link with a Storage Bus; 
2. The relavant ingots are pulled from a second separate EMC Link (using conduits, xNet, etc.) into a first set of Alloy Furnaces to make alloys, which are sent to storage (drawers, danks, etc) that is accessible to the main AE2 net; 
3. The relevant ingots are pulled from a third separate EMC Link (using conduits, xNet, etc.) into a second set of Alloy Furnaces to make alloys, which are then pulled (using conduits, xNet, etc.) into Compactors to make plates, which are sent to storage (drawers, danks, etc) that is accessible to the main AE2 net;

In the 'Centralized' example, you use one machine for each automated step, and you use lots of AE2 connections to both take items in and out of your AE2 network. In the 'Decentralized' example, you will build multiple machines to do the same thing, but you use less AE2 connections.

With regards to the TPS impact of AE2, routing the same item type to and from multiple locations is less performant as opposed to routing the same item type from a single location.

Because of this, if you find that an item you are storing into AE2 gets used in lots of different automations (E.G. Steel Plates are going into over 50 passive setups, including Steel SHeetmetal, and Reinforced Blast Bricks), it may be a good idea to build multiple decentralized supplies of said item for these automations (E.G. the Reinforced Blast Bricks automation gets its own Steel Plate maker, and so does the Steel Sheetmetal automation).

The most extreme version of this decentralization involves a base where every new item is automated starting from basic resource generation (EMC, bees, chickens, etc.). This approach has some benefits with regards to managing bottlenecks, and it can be quite useful in some cases, but doing it for everything will lead to other issues.