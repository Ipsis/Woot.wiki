## 1.10.2-0.2.6-beta (next)
Please remove the Woot/loot.json before loading this mod version for the first time.
Please remove the woot.cfg file to ensure that the new power values are being used.
This is only required if you are using the 1.10.2 version for the first time.

### Features
- Added extender and proxy block to allow inventories and power connection below the factory. [#76]
    - Vertical column of extender blocks below factory, then proxy block at the end extender blocks.
- Factory now stores 10,000,000 RF
- Cleanup of the woot command

### Fixes
- Fixed the tier name in tooltips [#86]

## 1.10.2-0.2.5-alpha
For all alpha release, please remove the Woot/loot.json file before starting your game.

### Fixes
- Changed how I capture items from mods that spawn items in the world, rather than using the event drop list. This closes the exploit of players dropping items near the factory and the controller vanishing when broken. [#87]

## 1.10.2-0.2.4-alpha
Please remove your Woot.cfg file to ensure that the new power values etc are being used.
If you add new mods with new mob drops, then it is recommended to remove the Woot/loot.json file as well to force all the factories to relearn.

### Features
- "Naughty" mods that spawn items in LivingDropsEvent rather than adding to the drop list, will now have their items hoovered up during the learning phase. This means that those items will now be counted towards mob loot drops. Of course if you drop anything near the factory then you will lose it as well!
- Reworked the power calculation. Feedback is appreciated on if it is too expensive, too cheap still etc.

### Fixes
- Recipes now handle enchanted books correctly - no really I've fixed it this time [#79]
- Blaze can be used in T4 factories [#80]

## 1.10.2-0.2.3-alpha
### Fixes
- Recipes now use the correct type of books [#73]

## 1.10.2-0.2.2-alpha
### Features
- Forge 1.10.2-12.18.0.2010

### Fixes
- Allow the user to create UnderIron [#70]

## 1.10-0.2.1-alpha
### Features
- Statistics based loot generation
- Persistent loot data over game save/load [woot/loot.json]
- Tier IV added
- New progression system
- New option to remap the XP cost of a mob
- New admin command to give you a programmed prism
- New admin command to show learned items and their drop rate
- New config option to blacklist loot drops
- New config option to enable whitelisting of mobs in the prism - will override the blacklist

### Fixes
- Fixed the reversed order of decapitation upgrades

## 1.10-0.1.0-beta
### Features
- Fixup build for 1.10 based off 1.9.4-0.3.0-beta
- Forge 1.10-12.18.0.2000-1.10.0

## 1.9.4-0.3.0-beta
### Features
- Blacklist is now based off Woot formatted names, not Minecraft. See the Wiki.
- Added matching texture to top of factory and bottom of controller to indicate that they connect
- Add commands to show the mob tier mapping and mob blacklist
- Extra configuration to set a tier requirement for a mob [#52]
- Add RF input texture to the base of the Mob Factory block [51]
- You can now access the factory information via the controller block [#44]

### Fixes
- Factory will now form when doDaylightCycle is false [#53]
- No more strange noises from the factory, which was the FakePlayer equip item sound! [#47]

## 1.9.4-0.2.0-beta
### Features
- Add required factory tier to the Prism tooltip [#45]
- Right click unformed factory will tell you in chat which blocks are wrong [#42]
- Added itemSkull OreDictionary to all my recipes [#40]
- McJty's The One Probe support [#37]

### Fixes
- Fixed loot not generating after redstone toggle [#43]
- Add a recipe for the Efficiency upgrades - yes I did it again! [#39]
- Fix side of block rendering when not formed. [#36]

### Credits
 - tommyTT: for suggesting some of the above improvements.

## 1.9.4-0.1.0-beta
### Features
- Initial version
- Requires Forge >= 1.9.4-12.17.0.1922-1.9.4

## 1.9-0.6.1-beta
### Fixes
- Add a recipe for the layout block - oh the shame. [#35]

## 1.9-0.6.0-beta
### Features
- Added an efficiency upgrade, which reduces the RF cost.
- Redstone signal will now stop the factory.

### Fixes
- Prism/Controller now shows wither skeleton. Only counts for new captures and programming. [#30]
- Cleanup markDirty usage to ensure changes to NBT are saved [#32]
- Add sound to the XP shard and remove the swing sound [#33]

## 1.9-0.5.0-beta
### Features
- Right click on factory bock will show configuration in chat.
- Staggered the background spawning of mobs, to try and limit synchorinised spawning on start.

### Fixes
- Waila tooltips now show correct information for upgrades and structure blocks. [#17]
- Set the attacking player to FakePlayer before a fake kill. This will allow the generation of player-kill specific drops, such as blaze rods. [#22]
- Only learn vanilla slime drops when the slime if the correct size to produce drops. [#23]
- Fix the layout block rendering stopping when the TE was out of view. [#24]
- Set the correct slime size and magma cube size when fake spawning, to ensure that we have the size that drops loot. [#25]
- Layout block now shows the Tier III factory blocks as blue. [#26]

## 1.9-0.4.0-beta
### Fixes
- Fix crash on player death [#21]
- Add missing block to the Tier III layout

## 1.9-0.3.0-beta
### Features
- Added layout block to show a visual guide for the factory layout. Right-click changes the tier.
- Added "woot" command for ops to display and flush the mob tables.

### Fixes
- Blacklist the EnderDragon [#18]

## 1.9-0.2.0-beta
### Fixes
- Fix crash on dedicated server when placing a base block [#15]

## 1.9-0.1.0-beta
### Features
- Initial version