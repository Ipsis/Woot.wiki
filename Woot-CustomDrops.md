# Woot Configuration (custom_drops.json)

Allows you to specify custom drops to be spawned by a mob.

```json
"mobs": [
    {
        "mobName": "",
        "drops": [
            {
                "drop": {
                    "item": ""
                },
                "sizes": [ 0, 0, 0, 0],
                "chances": [ 100, 100, 100, 100]
            }
        ]
    }
]
```

* drop is the item to generate
* sizes is the stack size to drop for each looting level.
* chances is the percentage change of dropping for each looting level.

So as an example to configure the Ender Dragon to generate:
* 100% chance of the Dragon Egg for each looting level
* 20% chance of 30 Draconic Dust for no looting
* 40% chance of 40 Draconic Dust for looting I
* 60% chance of 50 Draconic Dust for looting II
* 80% chance of 60 Draconic Dust for looting III

```json
{
    "mobName": "minecraft:ender_dragon",
    "drops": [
        {
          "drop": {
            "item": "minecraft:dragon_egg"
          },
          "sizes": [ 1, 1, 1, 1 ],
          "chances": [ 100, 100, 100, 100 ]
        },
        {
          "drop": {
            "item": "draconicevolution:draconium_dust"
          },
          "sizes": [ 30, 40, 50, 60 ],
          "chances": [ 20, 40, 60, 80 ]
        }
    ]
}

```