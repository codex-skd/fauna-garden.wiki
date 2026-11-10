# Getting Started

## Install

Fauna Garden must be installed on both the client and the server. Pick the file that matches your Minecraft version and loader (see the version table on the home page). Forge and NeoForge builds have no mod dependencies; Fabric builds require Fabric API.

## Obtain seeds, spores or pollen

Seed-like items store the mob they will grow as a data component. Two items with the same item ID but different stored mobs are different stacks and are named after their mob (for example, "Cow Seeds" and "Pig Seeds").

### Creative tab

The **Fauna Garden** creative tab contains:

- one Animal Seed variant for every entity in `#fauna_garden:plantable/animal_crops`
- one Anemonemal Seed variant for every entity in `#fauna_garden:plantable/anemonemals`
- one Animal Spore variant for every entity in `#fauna_garden:plantable/animal_shrooms`
- one Magnemone Spore variant for every entity in `#fauna_garden:plantable/magnemones`
- Animal Pollen and Animal Fertilizer

### Drops from vanilla plants

The mod adds global loot modifiers to vanilla plants. As with vanilla, using shears prevents these drops.

| Source blocks | Drop | Chance | Config key | Default |
|---|---|---|---|---|
| Short grass, fern, tall grass (lower half), large fern (lower half) | Animal Pollen | 1% | `grassDrops.animal_pollen` | enabled |
| Short grass, fern, tall grass (lower half), large fern (lower half) | Animal Seeds (random mob) | 1% | `grassDrops.animal_seeds` | disabled |
| Seagrass, tall seagrass (lower half) | Anemonemal Seeds (random mob) | 2% | `grassDrops.anemonemal` | disabled |
| Nether sprouts | Animal Spores (random mob) | 2% | `grassDrops.animal_shrooms` | disabled |
| Nether sprouts | Magnemone Spores (random mob) | 2% | `grassDrops.magnemones` | disabled |

Animal Pollen drops also receive the vanilla Fortune bonus (uniform bonus count, multiplier 2). For the four crop drops, the config option must be enabled **and** the matching droppable tag must not be empty; the default tags are populated.

### Use Animal Pollen

Right-click a supported animal with Animal Pollen to receive the matching seed or spore carrying that mob. See [Animal Pollen](Animal-Pollen).

## Plant

Right-click the correct block with the seed or spore:

| Crop | Item | Plant on / in |
|---|---|---|
| Animal Crops | Animal Seeds | Grass block or podzol |
| Anemonemals | Anemonemal Seeds | A full water source block above a sturdy block that is not magma |
| Animal Shrooms | Animal Spores | Soul soil or soul sand |
| Magnemones | Magnemone Spores | A full lava source block above a sturdy block that is not magma |

For Anemonemals and Magnemones the clicked position must already be a full source block of the matching fluid (flowing fluid will not work). The plant block itself then acts as that fluid source.

## Grow

All four crops have eight growth stages, `age=0` through `age=7`. They grow on random block ticks:

- Animal Crops and Anemonemals use the vanilla crop growth rules.
- Magnemones share the Anemonemal base class and grow the same way.
- Animal Shrooms ignore the light requirement and have a 1-in-10 chance to advance one stage per random tick.

Bone meal only works if `general.bonemeal` is enabled (default `false`). Animal Fertilizer always works, advancing the crop by 1 to 3 stages. See [Animal Fertilizer](Animal-Fertilizer).

## Harvest

When a crop reaches `age=7`, the baby animal is fully visible inside it with the default client settings. Breaking the ripe crop removes the plant and spawns the baby animal.

The seed or spore drop depends on the age at which the crop is broken:

- Before `age=7`: the crop always drops its seed or spore, including the stored mob.
- At `age=7`: the crop has a 10% chance to drop its seed or spore.

Crops are very fragile (`strength(0)`) and break instantly. Like vanilla crops, they also break if their supporting block is removed.
