This is a **Minecraft Forge** mod which adds a **Brick Hopper** to the game.

![Brick Hopper](https://raw.githubusercontent.com/cech12/BrickHopper/master/material/brick_hopper.png)

## Features
* The Brick Hopper acts like a vanilla hopper but: 
  * It is a bit slower than a vanilla hopper (12 ticks instead of 8) (configurable).
  * It has only three slots.

## Crafting

![Crafting recipe](https://raw.githubusercontent.com/cech12/BrickHopper/master/material/crafting.png)

To craft the Wooden Hopper you need five Bricks ("forge:ingots/brick") and one Chest ("forge:chests/wooden").

Collecting a Brick ("forge:ingots/brick") unlocks the recipe in vanilla recipe book.

## Interface

![Interface](https://raw.githubusercontent.com/cech12/BrickHopper/master/material/interface.png)

The interface of the Brick Hopper looks like the interface of a vanilla hopper. But instead of having five slots it has only three.

## Config

### brickHopperCooldown
You can set the cooldown of the Brick Hopper with the config option `brickHopperCooldown`.
This value sets the time (in ticks) between two operations of a Brick Hopper.

Examples:
* 8 - same time as a vanilla hopper
* 12 - a bit slower than a vanilla hopper (**default value**) 
* 16 - twice the time of a vanilla hopper

### brickHopperPullItemsFromWorldEnabled (since version 1.1.0)
You can enable/disable pulling item entities lying above the Brick Hopper with the config option `brickHopperPullItemsFromWorldEnabled`. The tooltip informs the player about the missing functionality when it is disabled.

Values:
* true - enabled (**default value**)
* false - disabled

### brickHopperPullItemsFromInventoriesEnabled (since version 1.1.0)
You can enable/disable pulling items from inventories above the Brick Hopper with the config option `brickHopperPullItemsFromInventoriesEnabled`.
This also includes the inventories of other Brick Hoppers. This config options has no effect on the pushing mechanism. The tooltip informs the player about the missing functionality when it is disabled.

Values:
* true - enabled (**default value**)
* false - disabled

## Compatibility
This mod is highly compatible with all chests and other containers of multiple mods. If you encounter any compatibility issue, please open an issue on [Github](https://github.com/cech12/WoodenHopper/issues).

### Hopper+ (not compatible)
This mod is **not** compatible with [Hopper+](https://www.curseforge.com/minecraft/mc-mods/hopper), because it is not open source and I cannot go through the code to find the issue.