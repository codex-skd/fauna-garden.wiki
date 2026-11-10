# Crops and Seeds

Fauna Garden adds four growing blocks. Each crop block stores the entity it will spawn in a block entity, and copies that entity ID from the seed item when it is planted.

## The four crops

| Crop | Block ID | Item | Item ID | Plant on / in | Entity tag |
|---|---|---|---|---|---|
| Animal Crops | `fauna_garden:crops` | Animal Seeds | `fauna_garden:seeds` | Grass block or podzol | `#fauna_garden:plantable/animal_crops` |
| Anemonemals | `fauna_garden:anemonemal` | Anemonemal Seeds | `fauna_garden:anemonemal` | Full water source block above a sturdy block that is not magma | `#fauna_garden:plantable/anemonemals` |
| Animal Shrooms | `fauna_garden:shrooms` | Animal Spores | `fauna_garden:spores` | Soul soil or soul sand | `#fauna_garden:plantable/animal_shrooms` |
| Magnemones | `fauna_garden:magnemone` | Magnemones Spores | `fauna_garden:magnemone` | Full lava source block above a sturdy block that is not magma | `#fauna_garden:plantable/magnemones` |

Item names follow the stored mob: `<Mob> Seeds` for Animal Crops and Anemonemals, and `<Mob> Spores` for Animal Shrooms and Magnemones. Items without a stored mob use the default names `Animal Seeds`, `Anemonemal Seeds`, `Animal Spores` and `Magnemones Spores`.

The stored entity ID is kept in the `fauna_garden:entity` data component on the item and in the crop's block entity.

## Placement

- **Animal Crops** require the block below to be in `#fauna_garden:crops_soil` (grass block or podzol by default).
- **Animal Shrooms** require the block below to be in `#fauna_garden:shroom_soil` (soul soil or soul sand by default). They override the vanilla light check, so they do not need light to survive or grow.
- **Anemonemals** and **Magnemones** must be placed in a full source block of water or lava (fluid amount 8, not flowing). The block below must have a sturdy top face and must not be a magma block. They do not use a soil tag.

The crops are instant-break blocks with no collision (`strength(0)`). Like vanilla crops, they break when their supporting block is removed.

## Colors

Seed/spore items and crop blocks register color handlers that resolve the stored mob's spawn egg colors. The primary and secondary spawn egg colors are applied to the tinted model layers, so each variant visually matches its mob. When no entity is stored, the handlers return no tint.

## Growth stages

Block states use `age=0` through `age=7` (eight stages). Growth happens on random ticks:

- Animal Crops and Anemonemals use the vanilla crop growth rules.
- Magnemones inherit the Anemonemal base and behave the same way.
- Animal Shrooms use their own random tick: no light requirement and a 1-in-10 chance to advance one stage.

With the default client settings, the growing baby animal is rendered inside the crop from `age=1` onward. Its scale is `age / 7`, so it reaches full size at `age=7`; at `age=0` nothing is rendered. The optional Simple Fauna Garden resource pack turns this rendering off.

Bone meal only works if `general.bonemeal` is enabled (default `false`). Animal Fertilizer works regardless of that setting.

## Ripe crops and breaking

- Breaking a crop before `age=7` drops the matching seed or spore item and copies the stored entity component, so it can be replanted as the same mob.
- Breaking a crop at `age=7` spawns the stored baby animal. The seed or spore is dropped only with a 10% chance.

When an animal is spawned:

- It is created from the stored entity ID and placed at the center of the crop block.
- If it is a `Mob`, it is marked as a baby; slimes larger than size 2 are reduced to size 2.
- Entities are flagged as touching water when the crop is in water.
- The mob is finalized with `MobSpawnType.SPAWN_EGG` and plays its ambient sound.
- The entity is rotated to a random horizontal direction; the direction is stored in the block entity.

## Entity tags

The entity tags control which mobs are available. The default tags live under `data/fauna_garden/tags/`.

### Entity type tags

| Tag file | Purpose | Default contents |
|---|---|---|
| `data/fauna_garden/tags/entity_type/plantable.json` | Master list of entities that can be stored in a seed or spore and planted | The four plantable type tags |
| `data/fauna_garden/tags/entity_type/plantable/animal_crops.json` | Valid entities for Animal Crops | `#fauna_garden:droppable/animal_crops` |
| `data/fauna_garden/tags/entity_type/plantable/anemonemals.json` | Valid entities for Anemonemals | `#fauna_garden:droppable/anemonemals` |
| `data/fauna_garden/tags/entity_type/plantable/animal_shrooms.json` | Valid entities for Animal Shrooms | `#fauna_garden:droppable/animal_shrooms` |
| `data/fauna_garden/tags/entity_type/plantable/magnemones.json` | Valid entities for Magnemones | `#fauna_garden:droppable/magnemones` |
| `data/fauna_garden/tags/entity_type/droppable/animal_crops.json` | Mobs that can be chosen for grass drops | Chicken, cow, mooshroom, pig, rabbit, sheep, bee, cat, fox, ocelot, parrot, wolf, donkey, horse, mule, llama, panda, polar bear, villager, and the optional `waddles:adelie_penguin` |
| `data/fauna_garden/tags/entity_type/droppable/anemonemals.json` | Mobs that can be chosen for seagrass drops | Cod, pufferfish, salmon, tropical fish, dolphin, squid, turtle |
| `data/fauna_garden/tags/entity_type/droppable/animal_shrooms.json` | Mobs that can be chosen for Nether sprout drops | Hoglin, piglin |
| `data/fauna_garden/tags/entity_type/droppable/magnemones.json` | Mobs that can be chosen for Nether sprout drops | Strider |
| `data/fauna_garden/tags/entity_type/pollen_reactive.json` | Entities that Animal Pollen can convert | `#fauna_garden:plantable` |

The plantable type tags decide which seeds are valid for each crop and which item Animal Pollen creates. The droppable tags decide which mobs the random grass drops can choose. By default, each plantable type tag includes the matching droppable tag, so the two lists stay in sync.

The master `plantable` tag is the union of the four plantable type tags. It is the tag checked when a seed is placed. The creative tab uses the four type tags directly.

### Block tags

| Tag file | Purpose | Default contents |
|---|---|---|
| `data/fauna_garden/tags/block/crops_soil.json` | Blocks valid below Animal Crops | `minecraft:grass_block`, `minecraft:podzol` |
| `data/fauna_garden/tags/block/shroom_soil.json` | Blocks valid below Animal Shrooms | `minecraft:soul_soil`, `minecraft:soul_sand` |

### Extending the tags

Data packs can add entity IDs to these tags. Adding a mob to a `plantable/<type>` tag makes its seed valid for that crop even if it is not in the matching droppable tag. Adding it to a `droppable/<type>` tag also makes it plantable, because the plantable tag includes the droppable tag, and allows it to be chosen for grass drops.

For Animal Pollen to work on an entity, the entity must be in `pollen_reactive`. The default value includes all plantable entities.
