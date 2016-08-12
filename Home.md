# Woot - The Mob Factory Mod

![Banner](https://github.com/Ipsis/Woot/wiki/factory_tier_upgrades.png)

# What Is Woot?
Woot is alternative solution to the traditional mob farm in Minecraft. Instead of spawning mobs and creating some method to kill them and then collecting their loot, you can now create a mob factory. The big advantage is that is doesn't spawn any mobs ... WHAT!

The basic idea is that you create the factory structure, then supply it with enough RF/tick to generate the mobs. You also provide an inventory for the factory to put all your lovely loot into.

You can apply upgrades to the factory to increase spawn rate, add looting etc.

# Technical Information
The factory is a multiblock. However only the Mob Factory block is a ticking tile entity. All structure formation checking is driven via events, not tick checking.

So the mob learning .... how does that work?

The mod creates a table of loot drops for:

* mob with no looting
* mob with looting I
* mob with looting II
* mob with looting III

These tables are server wide and are only created when someone creates a factory with a new mob/looting pairing. The information in these tables are stored server-side in a file Woot.json.

When a new mob/looting pairing factory is created, the mod starts generating mobs that never spawn in the world, killing them with a FakePlayer and seeing what loot has been generated using the LivingDropsEvent. When a certain number of fake kills of that mob/looting have been processed, the mod stops learning and generates mob drops based on the information that it has aquired.

Some "naughty" mods spawn items in the world when they process the LivingDropsEvent rather than adding them to the drops list and letting Forge spawn the items. Therefore during learning, the factory will be checking a small area at the fake spawning point, looking for those extra items.

If a mod is removed after loot that it generates has been learned, then on load, those items are processed as bedrock and ignored.

If new mods are added that generate loot for mobs that have already been learned, then the loot tables need flushed, either via the flush command or by deleting the Woot.json file.
