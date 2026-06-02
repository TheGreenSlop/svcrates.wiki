Crates are data-driven and can be added through a Data Pack and a Resource Pack!
This page will only contain how to make the contents of a data pack that interacts with the mod, other things like data pack creation will not be mentioned here outside of resource links.

## Registering a Crate
First of all, create a basic working data pack. ([Minecraft Wiki - Creating a data pack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack))

Once that's done, inside of the data pack, create a new .json file under the path: `<YourDataPack>/data/svcrates/crates/<your_file>.json`

The .json file structure for a custom crate is like this:
```json
{
  "<crate>": ["<loot_table_id>", ["<biome id or biome tag>"], ["<texture1>", "<texture2>"], <weight>]
}
```
Multiple JSON lines can be added to register various crates, multiple files also works but it is very redundant to do so.

Example:
```json
{
  "magic": ["chests/village/village_cartographer", ["#c:is_magical", "minecraft:dark_forest"], ["magic_crate_side", "magic_crate_top"], 15],
}
```

### Crate Parameters
The values shown above cannot be anything, so here's a breakdown on how they work:

`<crate>` = String, cannot contain spaces, special characters aside of _ and - and must be lowercase, make sure you're not adding a crate that already exists, or else there is a chance this or the other crate will end up being overwritten. These rules apply to every other value. Eg: `"magic":`

`<loot_table_id>` = String, takes in a loot table id, can be vanilla, modded or your own one, just make sure that the loot table you're referencing actually exists in your world. Eg: `"chests/village/village_cartographer"`
[Loot Table Generator](https://misode.github.io/loot-table/) - This site lets you generate a usable loot table for your data pack.
[Minecraft Wiki - Loot Table](https://minecraft.wiki/w/Loot_table)
