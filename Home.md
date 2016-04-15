# Woot - The Mob Factory Mod

![Banner](https://github.com/Ipsis/Woot/wiki/factory_tier_upgrades.png)

# What Is Woot?
Woot is alternative solution to the traditional mob farm in Minecraft. Instead of spawning mobs and creating some method to kill them and then collecting their loot, you can now create a mob factory. The big advantage is that is doesn't spawn any mobs ... WHAT!

The basic idea is that you create the factory structure, then supply it with enough RF/tick to generate the mobs. You also provide an inventory for the factory to put all your lovely loot into.

You can apply upgrades to the factory to increase spawn rate, add looting etc.

# The Factory
There are three tiers of factory.
Each tier can be built on the previous tier.
As you increase in tiers, you can spawn more expensive mobs and add more upgrades, however the RF/tick cost goes up as well.

The factory requires power which is supplied to the bottom face of the Mob Factory block.
The factory requires an inventory to put the loot into, which must be placed in front of the Mob Factory block.

* Tier I
* 5 x 5 base
* Supports 2 x Tier I upgrades
![Tier I](https://github.com/Ipsis/Woot/wiki/factory_tier_i.png)

* Tier II
* 7 x 7 base
* Supports 4 x Tier II upgrades
![Tier II](https://github.com/Ipsis/Woot/wiki/factory_tier_ii.png)

* Tier III
* 9 x 9 base
* Supports 4 x Tier III upgrades
![Tier III](https://github.com/Ipsis/Woot/wiki/factory_tier_iii.png)

# Mob Programming
To form the structure of the factory then the Mob Controller must be programmed with a specific passive or hostile mob.
Create a Mob Prism and then attack a mob. When you hit the mob the Prism, it will be programmed with that mob information. Then just right click the Mob Controller with the Mob Prism and you factory will be set.

Harvesting the Mob Controller will return your programmed Mob Prism.

# Upgrades
The following upgrades are supported -

* Looting - Apply looting I, II or III to each kill.
* Spawn Rate - Increase the rate at which mobs will spawn.
* Spawn Mass - Increase the number of mobs that will spawn each time.
* Decapitate - Increase the chance of getting a mob head.
* XP Capture - Create XP shards from kills.

![Upgrades](https://github.com/Ipsis/Woot/wiki/upgrades.png)

# Power Cost
Nothing in life is free and neither is this.
To run the factory you need power.
The more upgrades and higher level mob you want to use, the more RF you will need.

Each mob has an XP level.
Each factory tier has an RF/tick cost for each XP level of the mob.
Each upgrade costs a certain RF/tick cost to use.

# Technical Information
The factory is a multiblock. However only the Mob Factory block is a ticking tile entity. All structure formation checking is driven via events, not tick checking.

When a unique pairing of mob and looting level is created, then the mod will internally create and kill a number of that mob type, storing the loot drops. When the sample amount is reached, no more mobs are created. The loot generated is randomly chosen from the table created from the fake kills.

By default 100 mobs will be sampled and they are created every 40 ticks.

The loot tables are not stored, but generated whenever a unique mob/looting level is programmed into a factory. The loot tables are shared among all the players.

