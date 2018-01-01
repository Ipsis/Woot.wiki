# 1.12.2-0.0.5 (beta) - next release
## Features
* [#283] Add strict power option - default off
* [#293] Add liquid ingredient support
* [#292] Add read-only gui to the factory
* [####] Moved detailed information into TOP extended display
* [#199] Add loot learning dimension Tartarus

## Fixes
* [#286] Fixed recipes to be more flexible when matching enchanted books

# 1.12.2-0.0.4 (beta)
## Features
* [#158] New block textures - not really a feature, more an assault on your eyes
* [####] Internally blacklisted incompatible Twilight Forest bosses, Forestry bees
* [####] Externally blacklisted Twilight Forest bosses
* [####] Wither and EnderDragon now have base3 cost scaling with mass upgrades
* [#276] Swapped to using mob health to determine power cost and tier
* [#272] Power cost for the mass upgrade can now have a per-mob scaling factor (eg. linear, base2, base3)
* [####] Rate upgrades now ran at 20%, 50%, 75%
* [####] Wither and EnderDragon now have same spawn unit cost

## Fixes
* [####] Correct power per tick used for factory tier
* [#271] Fixed power per tick costs for xp upgrade
* [#277] Fix cell recipes that use enchanted books as they are using the wrong nbt
* [#278] Reduce power cost of efficiency upgrades to they actually reduce the running cost


# 1.12.2-0.0.3 (alpha)
This release fixes recipe json issues and it is recommended to use at least Forge 14.23.1.2554
## Features
* [#263] zh_CN translation by forestbat
* [#250] Right click factory heart to show config
* [#255] Headhunter enchant now has 3 levels
* [#260] EnderDragon mass upgrade limits to 2,3,4 mobs
* [#260] Rate upgrade now defaults to 20%, 35%, 50%

## Fixes
* [#256] Correct the guide instruction for die creation
* [#252] Headhunter enchant now only used when player uses the enchanted weapon
* [#261] Recipes with enchanted books now use the correct NBT
* [#266] Fix the texture and tooltip for the bone and flesh casings
* [#257] Don't learn from mobs that only use custom drops eg. EnderDragon
* [#258] Anvil now only consumes ingredients for a single recipe craft
* [#264] Mass upgrade only dropping loot for a single mob


# 1.12.2-0.0.2 (alpha)
## Features
* None
## Fixes
* [#250] Stop crash on player death due to Headhunter Enchant implementation

# 1.12.2-0.0.1 (alpha)
## Features
* Rewrite for 1.12
* Guide-API based book - because it is far nicer than I could ever do