# Block Heat Properties

Block Heat Properties recipes allow custom heat properties (temperature & thermal resistance) to be assigned to any block in the game, including non-tile entity blocks. For example, default recipes define Lava and Magma as having a very high temperature, and Ice/Packed Ice/Blue Ice as having a low temperature. PneumaticCraft: Repressurized blocks & machines which support the concept of temperature (e.g. the Refinery, Thermopneumatic Processing Plant or Heat Pipe) will heat up or cool down when adjacent to such blocks.

Additionally, _block transforms_ can be defined; when too much heat is added or removed, the block should transform to a different one. For example Lava transforms to Obsidian when too much heat is removed (e.g. absorbed by a Refinery), and Ice transforms to Water when too much heat is added (e.g. placed next to a hot advanced compressor).

It's also important to note that such blocks don't directly exchange heat with each other since they have no heat logic of their own. To force heat exchange, a ticking PneumaticCraft tile entity with heat logic must be placed between them, e.g. a Heat Pipe.

An example (default) heat properties entry, for Magma Blocks:

```json
{
  "type": "pneumaticcraft:heat_properties",
  "block": "minecraft:magma_block",
  "temperature": 1300,
  "thermalResistance": 500,
  "transformCold": {
    "block": "minecraft:netherrack"
  },
  "heatCapacity": 10000
}
```