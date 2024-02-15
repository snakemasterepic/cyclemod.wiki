Endermen now have a chance to spawn with a block.  This defaults to 25% (configurable) for most biomes and 2% (configurable) for enderman-heavy biomes (warped forest, the end).  The block the enderman spawns with is determined by four factors of the enderman's spawn:
* The dimension
* The biome
* Whether or not the spawn location is exposed to the sky
* The y-level

# Height Curves

Height curves are a data-driven way to determine which block an enderman will spawn with.  Height curves are loaded from the data pack under `<namespace>/endermanblocks`.  The contents of the JSON file are as follows:
```
{
  "block": <block id>,
  "dimensions": [<dimension IDs>],
  "biomes": [<biome IDs>],
  "canSeeSky": <boolean>,
  "points": [
    {
      "yLevel": <int>,
      "weight": <double>
    }
  ]
}
```

| Field | Type | Required | Description |
| -- | -- | -- | -- |
| `block` | String | Yes | The block ID of the block the enderman will spawn with from this curve. |
| `dimensions` | List of Strings | No | An optional list of dimension IDs this height curve applies to.  If it is empty or not present, then the height curve applies to all dimensions. |
| `biomes` | List of Strings | No | An optional list of biome IDs this height curve applies to.  If it is empty or not present, then the height curve applies to all biomes. |
| `canSeeSky` | Boolean | No | An optional boolean specifying whether this height curve applies to enderman that spawn exposed to the sky (`true`) or enderman that spawn not exposed to the sky (`false`).  If it is not present, then it applies to enderman regardless of whether or not they spawne exposed to the sky. |
| `points` | List of records | Yes | A list of points in the height curve. |
| `yLevel` | Int | Yes | The y-level of the point. |
| `weight` | Double | Yes | The weight at the given y-level. |

If an enderman spawns at a y-level specified by a point in the height curve, then the weight for it spawning with the given block is equal to the weight specified in the height curve.  If an enderman spawns at a y-level between two weights in the height curve, then it will interpolate the weight linearly between the two points.  If an enderman spawns at a y-level below the lowest y-level in the curve or above the highest y-level of the curve, then the height curve will give a weight of zero.

For example: here's the height curve for diamond ore:
```
{
  "block": "minecraft:diamond_ore",
  "dimensions": [
    "minecraft:overworld"
  ],
  "canSeeSky": false,
  "points": [
    {
      "yLevel": 0,
      "weight": 0.4
    }, {
      "yLevel": 16,
      "weight": 0
    }
  ]
}
```
The `"block"` field is `"minecraft:diamond_ore"` meaning this height curve will select diamond ore.  The `dimensions` contains just one entry `minecraft:overworld`, so it only applies for enderman spawning in the overworld.  There is no `biomes` field, so the biome will not be checked, and this height curve can apply in any biome.  `canSeeSky` is `false`, so this height curve will apply only to endermen that spawn underground.  Finally, the `points` consists of two points: (0, 0.4), and (16, 0.0).  This means that if an enderman spawns at y-level 0, it will have a weight of 0.4 for spawning with diamond ore.  If it spawns at a y-level of 16, it will have a weight of 0.  For y-levels in the middle, the weight is linearly interpolated, so, for example, an enderman spawning at y-level 8 would have a weight of 0.2 for spawning with diamond ore.  For y-levels outside of the range [0,16], the weight is zero.