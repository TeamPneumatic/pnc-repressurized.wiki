# Amadron and Datapacks

As of 1.14.4, the Amadron system has moved to using [[datapacks|Datapack Overview]] for all core Amadron trades.

## 1.14.4

You can add or modify Amadron offers by adding JSON files to your datapack, under `data/<MODID>/pneumaticcraft/amadron_offers/`.

See https://github.com/TeamPneumatic/pnc-repressurized/tree/1.14/src/main/resources/data/pneumaticcraft/pneumaticcraft/amadron_offers for the default Amadron offers added by the mod.

## 1.15.2+

In 1.15.2, the Amadron offers have been more closely integrated with the vanilla recipe system.

You can add or modify Amadron offers by adding JSON files to your datapack, under `data/<MODID>/recipes/amadron/`.

See https://github.com/TeamPneumatic/pnc-repressurized/tree/1.15/src/generated/resources/data/pneumaticcraft/recipes/amadron for the default Amadron offers added by the mod.

## JSON format

In 1.15.2, the `type` field is mandatory and *must* be `pneumaticcraft:amadron`.  In 1.14.4, it can be omitted.

Example offer:
```
{
  "type": "pneumaticcraft:amadron",
  "static": true,
  "input": {
    "type": "ITEM",
    "id": "minecraft:emerald",
    "amount": 8
  },
  "output": {
    "type": "ITEM",
    "id": "pneumaticcraft:pcb_blueprint",
    "amount": 1
  },
  "level": 0
}
```

* The `static` field *must* be present, and may be `true` (offer always appears in the Amadron tablet), or `false` (offer appears at random intervals).
* The `input` and `output` fields *must* be present, and *must* contain a `type` field which is either `ITEM` or `FLUID`.
  * The `id` field must be the registry name of an item or fluid, respectively.
  * The `amount` field is optional and defaults to 1.
* The `level` field *may* be present and defaults to 1 if omitted.  It is ignored when `static` is true (you may also see a `level: 0` in this case).  When `static` is false, the level defines the rarity of the trade's appearance; 1 being common, and 5 being very rare.

20 (by default) non-static trades are randomly chosen from the available list of all trades once per Minecraft day (by default).  The level of each trade is a weighted random, according to the table below.

* Both the reshuffle time and the number of periodic trades are configurable in mod config; see the `Amadron` section in `config/pneumaticcraft-common.toml`.

Level rarities table:
* 1: 50%
* 2: 25%
* 3: 15%
* 4: 7%
* 5: 3%

## Non-Datapack Offers

There are two other types of offer which do not come from the datapack:

* Villager trades.  PNC:R will scan all villager trades at startup and add non-static offers for each trade it finds.  The offer `level` is taken from the villager trade level, so level 5 villager trades can appear at random, but very rarely.
* Player <-> Player trades.  These are added by players via the Amadron Tablet GUI.  Such offers are stored separately per-world, under `saves/<world>/pneumaticcraft/AmadronPlayerOffers.cfg` (SSP) or `world/pneumaticcraft/AmadronPlayerOffers.cfg` (SMP); this is also a JSON file. These trades are static, and always appear in the tablet. Offers in this file are in a format similar to the above, but have several extra fields needed for tracking these trades.  In general, you should not directly edit this file.  If you need to, stop the server first, then edit the file, then restart the server.