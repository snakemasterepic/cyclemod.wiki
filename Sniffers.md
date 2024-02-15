Sniffers receive several buffs with Cycle installed.  They can sniff out more suspicious sand and gravel as well as extra treasure loot.
# Treasure
Sniffers can sniff and dig up extra treasure loot from various structures.  Not all structures with loot are possible for sniffers to did up loot.  If a sniffer is digging up loot, then it will select a loot table and roll loot from that table.  Then it will select a single itemstack and dig it up.  The rest of the process is identical to digging up ancient seeds except that loot can be dug out of any block as long as it is within the bounding box of the structure.  Also, this does not work for structures placed by the `/place` command.
Possible loot tables are as follows:

| Structure | Tables |
| -- | -- |
| `minecraft:ancient_city` | `chests/ancient_city`, `chests/ancient_city_ice_box` |
| `minecraft:bastion_remnant` | `chests/bastion_bridge`, `chests/bastion_hoglin_stable`, `chests/bastion_other`, `chests/bastion_treasure` |
| `minecraft:desert_pyramid` | `chests/desert_pyramid` |
| `minecraft:end_city` | `chests/end_city_treasure`, `cyclemod:end_city_elytra` (a loot table that only gives an elytra) |
| `minecraft:jungle_pyramid` | `chests/jungle_temple` |
| `minecraft:fortress` | `chests/nether_bridge` |
| `minecraft:pillager_outpost` | `chests/pillager_outpost` |
| `minecraft:stronghold` | `chests/stronghold_corridor`, `chests/stronghold_crossing`, `chests/stronghold_library` |
| `minecraft:mansion` | `chests/woodland_mansion` |

# Archaeology
Sniffers can assist in archaeology by sniffing for more artifacts in the ground than initially noticed.  This turns sand and gravel into suspicious sand and gravel.  In order for this behavior to activate, the sniffer must be within the bounding box of a valid structure.  The possible archaeology loot tables that can be selected are as follows:

| Structure | Tables |
| -- | -- |
| `minecraft:desert_pyramid` | `archaeology/desert_pyramid`, `archaeology/desert_well` |
| `minecraft:ocean_ruin_cold` | `archaeology/ocean_ruin_cold` |
| `minecraft:ocean_ruin_warm` | `archaeology/ocean_ruin_warm` |
| `minecraft:trail_ruins` | `archaeology/trail_ruins_common`, `archaeology/trail_ruins_rare` |

# Data
`SnifferLoot` is the data type for associating loot tables with structures and is used for both sniffer features.  Treasure digging SnifferLoots are stored under `<modid>/snifferstructureloots` wile archaeology SnifferLoots are stored under `<modid>/snifferarchaeologyloots`  The wpecification is as follows:
```
{
  "structure": <structure>,
  "lootTables": [
    "name": <name>,
    "weight": <weight>
  ]
}
```

| Field | Type | Required | Description |
| -- | -- | -- | -- |
| `structure` | String | Yes | The resource name of the structure to assign loot tables to |
| `lootTables` | List of records | Yes | The loot tables and their weights |
| `name` | String | Yes | The resource name of the loot table to select |
| `weight` | int | Yes | The weight of selecting that loot table |

For example, here's the end city SnifferLoot:
```
{
  "structure": "minecraft:end_city",
  "lootTables": [
    {
      "name": "cyclemod:end_city_elytra",
      "weight": 1
    }, {
      "name": "chests/end_city_treasure",
      "weight": 15
    }
  ]
}
```
As stated, this is for the end city, so the `"structure"` field is `"minecraft:end_city"`, the resource name for the end city structure.  The first loot table is `cyclemod:end_city_elytra", a custom loot table that only gives an elytra.  It has a weight of 1 while the other loot table, "chests/end_city_treasure" has a weight of 15, so it will be chosen 15/16 of the time while the elytra is chosen 1/16 of the time.