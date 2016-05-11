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