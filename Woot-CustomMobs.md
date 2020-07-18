#Custom Drops And Ingredients
Custom drops are ingredients are now handled different in Woot.

They are all configured via factory recipes and datapacks.

```json
recipes/factory/ender_dragon.json
{
  "type": "woot:factory",
  "mob": "minecraft:ender_dragon",
  # The items required to spawn the mob
  "items": [
    { "item": "minecraft:end_crystal", "count": 4 }
  ],
  # The fluids required to spawn the mob
  "fluids": [ ],
  "drops": [
    {
      # An item to drop on death
      "item":  "minecraft:dragon_egg",
      #  The stack size for no looting, looting 1, looting 2, looting 3
      "sizes": [ 1, 1, 1, 1 ],
      #  The drop chance for no looting, looting 1, looting 2, looting 3
      "chances": [ 100.0, 100.0, 100.0, 100.0 ]
    },
    {
      "item": "minecraft:dragon_breath",
      "sizes": [ 2, 4, 6, 8 ],
      "chances": [ 100.0, 100.0, 100.0, 100.0 ]
    }
  ]
}
```
