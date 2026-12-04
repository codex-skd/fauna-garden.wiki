# Configuration

Where the options live depends on the loader.

- **Forge and NeoForge**: a **server** config. It is stored per world at `serverconfig/fauna_garden-server.toml` inside the world save and synced to connected clients. The file is created with the defaults the first time a world is loaded. On **NeoForge 26.3.0.115 and newer** the config is registered as synced and lives at `config/fauna_garden-synced.toml` (it can be overridden per world in `serverconfig/fauna_garden-synced.toml`).
- **Fabric**: a JSON file at `config/fauna_garden.json`, created with the defaults on first launch. The option names and sections (`general`, `grassDrops`) are the same as below, written as JSON objects.

## Server config

All options below are in `fauna_garden-server.toml` (Forge, NeoForge) or `config/fauna_garden.json` (Fabric).

### `[general]`

| Key | Default | Meaning |
|---|---|---|
| `bonemeal` | `false` | Whether vanilla bone meal can be used on Animal Crops, Anemonemals, Animal Shrooms and Magnemones. |
| `action` | `DAMAGE` | What happens to an animal when Animal Pollen is used on it. Accepted values: `CONSUME`, `DAMAGE`, `NONE`. |

### `[grassDrops]`

| Key | Default | Meaning |
|---|---|---|
| `animal_pollen` | `true` | Whether grass plants can rarely drop Animal Pollen. |
| `animal_seeds` | `false` | Whether grass plants can rarely drop a random Animal Seed. |
| `anemonemal` | `false` | Whether seagrass can rarely drop a random Anemonemal Seed. |
| `animal_shrooms` | `false` | Whether Nether sprouts can rarely drop random Animal Spores. |
| `magnemones` | `false` | Whether Nether sprouts can rarely drop random Magnemone Spores. |

The four crop-drop options also require the matching `droppable` entity tag to be non-empty. The default tags are populated, so enabling the option is enough in a vanilla setup.

## Client model settings

The client-side rendering of the growing animal is controlled by a JSON file in resource packs, not by the mod config:

`assets/fauna_garden/models/settings.json`

| Key | Default | Meaning |
|---|---|---|
| `render_crop_entity` | `true` | Render the stored baby animal inside Animal Crops. |
| `render_anemonemal_entity` | `true` | Render the stored baby animal inside Anemonemals. |
| `render_shroom_entity` | `true` | Render the stored baby animal inside Animal Shrooms. |
| `render_magnemone_entity` | `true` | Render the stored baby animal inside Magnemones. |

The file is read on every resource reload. If several resource packs define the same key, the highest-priority pack wins. A missing key keeps its default of `true`.

The built-in **Simple Fauna Garden** resource pack sets all four keys to `false` and replaces the crop models with simpler ones. See [Resource Pack](Resource-Pack).
