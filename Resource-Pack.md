# Resource Pack

Fauna Garden ships an optional client-side resource pack named **Simple Fauna Garden** (internal pack ID `mod/fauna_garden:simple_crops`). It is built into the mod jar under `resourcepacks/simple_crops`, so it appears in Minecraft's resource pack list as a built-in pack without any extra download.

## What it does

- Replaces the fancy crop block models with simpler models.
- Sets all four client model settings to `false`:
  - `render_crop_entity`
  - `render_anemonemal_entity`
  - `render_shroom_entity`
  - `render_magnemone_entity`
- This stops the mod from rendering the growing baby animal inside the crop, which saves client resources.

The pack description is "Simplifies the Fauna Garden renderer to save resources". Its pack format matches the Minecraft version of the build.

## How to enable it

1. Open **Options** > **Resource Packs**.
2. Find **Simple Fauna Garden** in the list of available built-in packs.
3. Click the arrow to move it to the **Selected** column.
4. Click **Done**.

Disable it the same way by moving it back to the available column. The pack is client-side only and does not change gameplay or server behavior.
