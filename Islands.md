# ~~`/skyblock generate`~~ THIS IS NOW OBSOLETE

This command always offloads the generation to a new thread, to not cause any overly large lag.<br>
Using this command you can generate some features:

<hr />
<img height="256px" src="https://user-images.githubusercontent.com/36593309/156897715-396d3235-0166-4790-90a5-680b4f4b66ed.png" alt="Starting Island Image" align=right>

### Starting island

The starting island has a grass/dirt layer 2-3 blocks deep, the rest of the island is stone and andesite (varied using simplex noise).<br>
The island also always has a "fancy" oak tree.

You can generate a starting island using the `/skyblock generate start_island` command.
<br><br><br><br><br><br>
<hr />

<img height="256px" src="https://user-images.githubusercontent.com/36593309/156897878-fe235c21-639c-49c8-9180-256bbafa0085.png" alt="Custom Island Image" align=right>

### Custom island

You can generate custom islands using the `/skyblock generate island <config>` command (see config options below).

The custom island cross section in the image is generated using this command:<br>
`/skyblock generate island {shape:{radius:8d,noiseMultiplier:0d},surface:{heightMultiplier:0.1d,noiseScale:0.0025d,blocks:["minecraft:diorite","minecraft:granite"]},base:{blocks:["minecraft:stone","minecraft:obsidian"]}}`

#### Config
The config is in NBT format, and you can get the default config using the `/skyblock getstructureconfig island` command.<br>
Note: Not all options have to be present in the config NBT, those which aren't there will be replaced with the defaults.

```json5
{
 // This defines options for the island's shape
 shape: {
  // Defines the radius of the island
  radius: 8d,
  // Defines the noisiness of the deformations for the shape of the island
  noiseScale: 0.1d,
  // Defines the amplitude of the noise used to deform the shape of the island (base noise scale ranges from -1 to 1 blocks)
  // Set this to 0d if you don't want any deformations and to keep it as a pure circle
  noiseMultiplier: 1.2d
 },
 // This defines options for the surface builder.
 surface: {
  // Defines the blocks that will be used.
  blocks: [
   // Blocks are in ascending order, the last block is the top block.
   "minecraft:coarse_dirt",
   "minecraft:dirt",
   "minecraft:grass_block"
  ],
  // Determines if blocks are random or layered.
  blocksAreRandom: 0b,
  // Scale of the noise used to generate the surface, anything between 0.1d and 0.0001d should be fine.
  noiseScale: 1.0d,
  // Multiplier of the height, set to 0d if you want a flat surface.
  heightMultiplier: 0.0d
 },
 // This defines options for the base builder, the options do the same thing.
 base: {
  blocks: [
   "minecraft:stone",
   "minecraft:cobblestone",
   "minecraft:mossy_cobblestone"
  ],
  blocksAreRandom: 1b,
  noiseScale: 0.0625d,
  depthMultiplier: 0.9d
 }
}
```

