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

## Passive VS Autocrafting

With a few exceptions, machines

## Centralized VS Decentralized

## Resource Transfer

## Subnetting