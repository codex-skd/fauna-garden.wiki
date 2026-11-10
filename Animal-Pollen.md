# Animal Pollen

**Animal Pollen** (`fauna_garden:pollen`) converts a living animal into the seed or spore that grows that mob.

## Obtaining pollen

- Breaking short grass, fern, tall grass (lower half) or large fern (lower half) without shears has a 1% base chance to drop pollen. This is enabled by default with `grassDrops.animal_pollen`.
- Pollen is included in the **Fauna Garden** creative tab.
- Pollen is compostable (0.5).

## Using pollen

Right-click a supported living entity while holding Animal Pollen. If the entity is in `#fauna_garden:pollen_reactive` and in one of the four plantable type tags, the mod creates the matching item and gives it to you:

| Entity tag | Item created |
|---|---|
| `#fauna_garden:plantable/animal_crops` | `fauna_garden:seeds` |
| `#fauna_garden:plantable/anemonemals` | `fauna_garden:anemonemal` |
| `#fauna_garden:plantable/animal_shrooms` | `fauna_garden:spores` |
| `#fauna_garden:plantable/magnemones` | `fauna_garden:magnemone` |

The created item stores the entity ID in the `fauna_garden:entity` data component.

In survival, one pollen is consumed. In creative, the pollen is not consumed. If your inventory is full, the created item is dropped on the ground. When you use a stack, one pollen is used and the created item is placed in your inventory.

The use plays the nether wart break sound and mycelium particles around the entity.

## The `action` config

The server config option `general.action` controls what happens to the animal after the seed is created:

| Value | Effect |
|---|---|
| `DAMAGE` (default) | The entity takes 4 damage (2 hearts) using the cactus damage source, and damage indicator particles appear. It may die if this damage is lethal. |
| `CONSUME` | The entity is removed as killed and drops no items; poof particles appear. |
| `NONE` | The entity is not harmed. |

The seed or spore is created before the action is applied, so all three values give you the item.

## The `pollen_reactive` tag

`#fauna_garden:pollen_reactive` controls which entities pollen works on. It defaults to `#fauna_garden:plantable`, which is the union of the four plantable type tags.

If the entity is not in `pollen_reactive`, or if it is in `pollen_reactive` but not in any of the four plantable type tags, the message `No seeds available for <mob>` is shown in the action bar and the pollen is not consumed.
