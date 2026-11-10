# Animal Fertilizer

**Animal Fertilizer** (`fauna_garden:fertilizer`) advances any Fauna Garden crop, even when normal bone meal is disabled.

## Crafting

| Recipe type | Ingredients | Result |
|---|---|---|
| Shapeless crafting | 1 Bone Meal + 1 Rotten Flesh | 2 Animal Fertilizer |

The recipe ID is `fauna_garden:fertilizer`.

## Usage

Right-click any Fauna Garden crop that is not already at its maximum age:

- Adds 1 to 3 growth stages, capped at `age=7`.
- Consumes 1 fertilizer in survival. In creative it is not consumed.
- Plays the vanilla bone meal particles and sound.
- Does nothing and is not consumed if the target is not a Fauna Garden crop or is already mature.

It works on Animal Crops, Anemonemals, Animal Shrooms and Magnemones.

## Notes

- The `general.bonemeal` config controls whether vanilla bone meal works on Fauna Garden crops. Animal Fertilizer works regardless of that option.
- Animal Fertilizer is compostable (0.3).
