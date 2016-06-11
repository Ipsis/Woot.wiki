# Woot - The Mob Factory Mod

![Banner](https://github.com/Ipsis/Woot/wiki/factory_tier_upgrades.png)

# What Is Woot?
Woot is alternative solution to the traditional mob farm in Minecraft. Instead of spawning mobs and creating some method to kill them and then collecting their loot, you can now create a mob factory. The big advantage is that is doesn't spawn any mobs ... WHAT!

The basic idea is that you create the factory structure, then supply it with enough RF/tick to generate the mobs. You also provide an inventory for the factory to put all your lovely loot into.

You can apply upgrades to the factory to increase spawn rate, add looting etc.

# Links
* [CurseForge](http://minecraft.curseforge.com/projects/woot)
* [Minecraft Forum Thread](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/2659457-woot-the-alternative-mob-factory)

# The Factory
There are three tiers of factory.
Each tier can be built on the previous tier.
As you increase in tiers, you can spawn more expensive mobs and add more upgrades, however the RF/tick cost goes up as well.

The factory requires power which is supplied to the bottom face of the Mob Factory block.
The factory requires an inventory to put the loot into, which must be placed in front of the Mob Factory block.

The Mob Factory block is placed above the hole in the base.
The Mob Controller block is placed above the Mob Factory block.

![Layout](https://github.com/Ipsis/Woot/wiki/layout.png)
![Layout](https://github.com/Ipsis/Woot/wiki/connections.png)

|Tier|Size|Upgrades|Cost|
|----|----|--------|----|
|I   |5x5 |2 x Tier I upgrades |1000 RF per mob XP level|
|II  |7x7 |4 x Tier II upgrades|2000 RF per mob XP level|
|III |9x9 |4 x Tier III upgrades|4000 RF per mob XP level|

Use the layout block to show you a visual guide to the factory layout.
Right click the layout block to cycle through the different tiers.

**Tier I Factory**
![Tier I](https://github.com/Ipsis/Woot/wiki/factory_tier_i.png)

**Tier II Factory**
![Tier II](https://github.com/Ipsis/Woot/wiki/factory_tier_ii.png)

**Tier III Factory**
![Tier III](https://github.com/Ipsis/Woot/wiki/factory_tier_iii.png)

# Mob Programming
To form the structure of the factory then the Mob Controller must be programmed with a specific passive or hostile mob.
Create a Mob Prism and then attack a mob. When you hit the mob the Prism, it will be programmed with that mob information. Then just right click the Mob Controller with the Mob Prism and you factory will be set.

Harvesting the Mob Controller will give you a programmed controller.

# Upgrades

Upgrades can be applied to a factory. Higher tier upgrades require higher tier factories. Higher tier factories can use lower tier upgrades.

Higher tier upgrades require the previous tier to be installed to work.

The following upgrades are supported -

|Upgrade|Effect|Cost|
|-------|------|----|
|Looting I|Apply Looting I to kills|40 RF/tick|
|Looting II|Apply Looting II to kills|80 RF/tick|
|Looting III|Apply Looting III to kills|120 RF/tick|
|Rate I|Spawn every 8 seconds|40 RF/tick|
|Rate II|Spawn every 4 seconds|80 RF/tick|
|Rate III|Spawn every 2 seconds|120 RF/tick|
|Mass I|Spawn 4 mobs|40 RF/tick|
|Mass II|Spawn 6 mobs|80 RF/tick|
|Mass III|Spawn 8 mobs|120 RF/tick|
|Decapitate I|20% chance of head drop|40 RF/tick|
|Decapitate II|40% chance of head drop|80 RF/tick|
|Decapitate III|80% chance of head drop|120 RF/tick|
|XP I|20% extra XP|40 RF/tick|
|XP II|40% extra XP|80 RF/tick|
|XP III|80% extra XP|120 RF/tick|

![Tier I Upgraded](https://github.com/Ipsis/Woot/wiki/factory_tier_i_upgrades.png)
![Tier II Upgraded](https://github.com/Ipsis/Woot/wiki/factory_tier_ii_upgrades.png)
![Tier III Upgraded](https://github.com/Ipsis/Woot/wiki/factory_tier_iii_upgrades.png)

# Power Cost
Nothing in life is free and neither is this.
To run the factory you need power.
The more upgrades and higher level mob you want to use, the more RF you will need.

* Each mob has an XP level.
* Each factory tier has an RF/tick cost for each XP level of the mob.
* Each upgrade costs a certain RF/tick cost to use.

# Configuration
There is a configuration file provided that allows your to change the various settings of the upgrades and RF costs for all the components.

You also set the following lists to allow you to configure various mob specific values.

- Mob Blacklist - list of mobs to prevent from being used in the factory
- Tier I Mobs - list of mobs to require a Tier I factory
- Tier II Mobs - list of mobs to require a Tier II factory
- Tier III Mobs - list of mobs to require a Tier III factory

The Tier X Mobs values are used to override the default tier values for those mobs specified. Any mob not mentioned will use the default tier mapping.

    # prevent Wither Skeletons and Zombies from being used
    S:globalPrismBlacklist <
        Woot:Wither:Skeleton
        Woot:none:Zombie
    >

    # make Blaze Tier II mobs
    S:globalTierIMobList <
        Woot:none:Blaze
    >

## Mob Names
The mob names to use in the configuration file are always of the form

    Woot:none:mcname

The middle part of the name is only used in special circumstances, such as the Wither Skeleton.

eg. Woot:none:Zombie, Woot:none:WitherBoss, Woot:Wither:Skeleton

You can see which name maps to which mob by using the prism and the internal Woot mob name will be shown in chat.

# Commands
There are a few commands provided in woot for admin usage. They are used to either dump information or to reset the learned loot drops.

## Dump Mob Tables
This command dumps the current mob loot tables and how many entries are used in each.

    /woot dump table

### Dump Mob Names
This command dumps the current mob names that the mod knows about.

    /woot dump mobs

### Dump Tier Mapping
This command dumps the mob to tier mapping that has been setup by the configuration file.

    /woot dump tiers

### Dump Blacklist
This command dumps the mobs that are blacklisted.

    /woot dump blacklist

### Flush Loot Tables
This command can be used to flush all learned loot tables, or a specific mod/looting entry.

    /woot flush all
    /woot flush mobname looting

Looting is NO_ENCHANT, LOOTING_I, LOOTING_II or LOOTING_III.

Flushing entries will cause the mod to start learning the loot again.

# Technical Information
The factory is a multiblock. However only the Mob Factory block is a ticking tile entity. All structure formation checking is driven via events, not tick checking.

When a unique pairing of mob and looting level is created, then the mod will internally create and kill a number of that mob type, storing the loot drops. When the sample amount is reached, no more mobs are created. The loot generated is randomly chosen from the table created from the fake kills.

By default 100 mobs will be sampled and they are created every 40 ticks.

The loot tables are not stored, but generated whenever a unique mob/looting level is programmed into a factory. The loot tables are shared among all the players.

There is a catch to the loot generation.
Some mobs have a chance of dropping extra loot, such as armor or tools. For example zombies have a 0.01% chance of dropping a sword or shovel on normal/easy difficulty. Since for a mob/looting level there are only 100 spawns sampled, there is a chance that the mod will never see those rarer drops.

Since the loot is not preserved over game restarts, you may see different loot drops on different play sessions. Using the zombie as an example again, the mod may have seen a shovel drop during your game sessions. You stop and restart the game and this time the mod might not see the shovel drop when it samples the loot drops.