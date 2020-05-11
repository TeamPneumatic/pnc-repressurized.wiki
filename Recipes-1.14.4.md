# Custom PNC:R Recipes in 1.14.4 release

Note: the 1.14.4 release is an interim release before 1.15.2 and will not be receiving any further new features (although much has been added since 1.12.2).  However, the intention is to make this release as stable as possible so it can be used in modpacks with confidence.

## Datapacks

The 1.14.4 release has moved to using [[Datapacks|https://minecraft.gamepedia.com/Data_pack]] for all recipe customisation, as well as for Amadron trades and block heat properties (e.g. the definitions that make Magma blocks able to fuel a Refinery).  You will need to be familiar with how datapacks in Minecraft 1.13+ work to carry out any customisation, and the linked document is required reading.

### Creating a datapack

To customise recipes, create yourself a datapack:

* On dedicated server, the pack will be in `<SERVER_ROOT>/world/datapacks/<PACK_NAME>/` 
* On single player, the pack will be in `<MINECRAFT_DIR>/saves/<WORLD_NAME>/datapacks/<PACK_NAME>/`

In both cases, the datapack folder should contain a `pack.mcmeta` file that looks like this:
```
{
    "pack": {
        "pack_format": 4,
        "description": "Any text you like can go here"
    }
}
```

### Adding Machine Recipes

To create or modify recipes for PNC:R machines, add JSON recipe files to the datapack, in the paths described below.  You can overwrite existing recipes, and even remove them by supplying a file with an empty JSON document: `{}`.

See https://github.com/TeamPneumatic/pnc-repressurized/tree/1.14/src/main/resources/data/pneumaticcraft/pneumaticcraft/machine_recipes for all of the default machine recipes added by the mod.

#### Assembly System

Path: `data/<MOD_ID>/pneumaticcraft/machine_recipes/assembly/<RECIPE_NAME>.json`

Example recipe:
```
{
  "input": {
    "tag": "forge:storage_blocks/quartz"
  },
  "result": {
    "item": "pneumaticcraft:aphorism_tile",
    "count": 4
  },
  "program": "laser"
}
```

* All of the `input`, `result` and `program` tags *must* be present.
* The `input` and `result` fields *must* contain an `item` OR `tag` field.
* The `input` and `result` fields *may* contain a `count` tag; if omitted, the count will be one.
* The `program` field *must* be one of `laser` or `drill`.

#### Explosion Crafting

Path: `data/<MOD_ID>/pneumaticcraft/machine_recipes/explosion_crafting/<RECIPE_NAME>.json`

Example recipe:
```
{
  "input": {
    "tag": "forge:ingots/iron"
  },
  "result": {
    "item": "pneumaticcraft:ingot_iron_compressed"
  },
  "loss_rate": 20
}
```
* All of the `input`, `result` and `loss_rate` tags *must* be present.
* The `input` and `result` fields *must* contain an `item` OR `tag` field.
* The `loss_rate` field defines the average number of input items destroyed in the explosion, as a percentage.

