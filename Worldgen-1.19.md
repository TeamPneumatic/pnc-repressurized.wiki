# Oil Lake Generation in PNC:R 4.x (for Minecraft 1.19)

In Minecraft 1.19, world generation is very much data-driven, with nearly everything defined in JSON files. PneumaticCraft oil lake genertion is no exception to this, and is almost completely controlled by datapack and JSON files. This page explains how oil lake generation can be configured and modified.

## JSON files

### Configured Feature

This file defines Oil lakes as a configured feature, using the generation code from `minecraft:lake`, and can be found in `data/pneumaticcraft/worldgen/configured_feature/oil_lake.json`:
```json
{
  "type": "minecraft:lake",
  "config": {
    "barrier": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "minecraft:air"
      }
    },
    "fluid": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "pneumaticcraft:oil",
        "Properties": {
          "level": "0"
        }
      }
    }
  }
}
```
You probably won't want to make any changes here, although you could give oil lakes a custom barrier block if you wanted to (vanilla water lakes have no barrier block, while vanilla lava lakes use Stone as a barrier).