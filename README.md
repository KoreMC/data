# Vanilla Data

The game's own item, block state and biome definitions, creative inventory and recipes, which clients expect Kore to agree with. Kore reads these files on start from `data/` in its working directory, so check this repository out there.

The files are copied unmodified from four projects, but for `voxel_shapes.json` and `probed_block_states.json`, which Kore's tools write, from Mojang's own samples and from what Mojang's dedicated server says:

- [CloudburstMC/Data](https://github.com/CloudburstMC/Data), whose files are covered by its Apache 2.0 license, included here as [LICENSE-CloudburstMC](LICENSE-CloudburstMC);
- PrismarineJS's [minecraft-data](https://github.com/PrismarineJS/minecraft-data), whose `blocks.json`, `items.json` and `enchantments.json` are covered by the MIT license its README declares;
- PocketMine's [BedrockData](https://github.com/pmmp/BedrockData), whose `item_tags.json` is dedicated to the public domain under CC0 1.0;
- AllayMC's [BedrockData](https://github.com/AllayMC/BedrockData), dumped from the game's dedicated server, whose `block_states.json` is dedicated to the public domain under CC0 1.0.

The rest of this repository is under its own [MIT license](LICENSE).

| File | What it holds |
| --- | --- |
| `runtime_item_states.json` | Every item's name, runtime ID and version, and whether components define it |
| `item_components.nbt` | Each item's component data, keyed by item name (gzipped big-endian NBT) |
| `block_palette.nbt` | Every block state: its name, properties and version (gzipped big-endian NBT) |
| `stripped_biome_definitions.json` | Every biome's climate, colours and tags, without world generation data |
| `creative_items.json` | The creative inventory: its groups, and every item in them with its block state and NBT |
| `data_driven_blocks.nbt` | Definitions of the vanilla blocks defined in data, like wool and concrete stairs and slabs (gzipped big-endian NBT) |
| `blocks.json` | From minecraft-data: every block's hardness, the tool that digs it quicker, and the tools that harvest it |
| `items.json` | From minecraft-data: how many of each item one slot holds, its English name, how many uses it has, what mends it and which kinds of enchantment it takes |
| `enchantments.json` | From minecraft-data: every enchantment up to Swift Sneak, by number, with its levels, rarity, costs and the enchantments it rules out |
| `recipes.json` | Every recipe: crafting, smelting, stonecutting, smithing, and brewing's potion and container mixes |
| `item_tags.json` | From BedrockData: the items each item tag takes in, which recipes name ingredients by |
| `block_states.json` | From AllayMC: every block state by network ID, with the colour it shows on maps, how biomes tint that, how much light it stops, and its shapes |
| `probed_block_states.json` | Written by Kore's `blockProbe` tool from what Mojang's dedicated server says of the blocks `block_states.json` doesn't name yet: each state's map colour, the light it stops and gives off, and what water does to it, as `block_states.json` has them. Tints and burning the server doesn't say, so they're left as nothing |
| `entities/` | From Mojang's bedrock-samples: the game's own entity files, unchanged, each entity's components, the component groups its events add and remove, its events and its properties, as behaviour packs write theirs |
| `experiments/offhand_parity/entities/` | From Mojang's dedicated server: the entity files of the Off-hand Parity experiment's own behaviour pack, unchanged, which take the game's place in a world with it on. Their `interaction_hand` tests ask what's in the hand the player interacts with |
| `entity_loot.json` | The game's loot tables but its blocks', by path, as `minecraft:loot`, structures, vaults and trial spawners name them: entities', chests', barrels', dispensers', decorated pots', trial spawners', mob equipment and gameplay's, each table's pools, entries, conditions and functions |
| `voxel_shapes.json` | Written by Kore's `voxelShapes` tool from the shapes in Mojang's bedrock-samples: each collision shape blocks name, as its boxes in sixteenths of a block |

**Sources:**
- CloudburstMC/Data commit [`dd2130a5`](https://github.com/CloudburstMC/Data/tree/dd2130a5f71c598cd6ce59e15bf4af29fdfe5be0), for 1.26.70 (protocol `2259`).
- BedrockData commit [`bdb44a48`](https://github.com/pmmp/BedrockData/tree/bdb44a48), its newest, for 1.26.30. Items with components name their own tags, and Kore gives newer items the tags of older ones of their family.
- AllayMC's BedrockData commit [`915f9fc8`](https://github.com/AllayMC/BedrockData/tree/915f9fc8185af45955c1f8aa9d30abfe52d99384), `1.26.60.6/block_states.json`, its newest until it dumps 1.26.70. Kore gives states it doesn't name what it says of another state of their block, and knows nothing of the blocks new in 1.26.70.
- Mojang's [bedrock-samples](https://github.com/Mojang/bedrock-samples) for 1.26.70, `behavior_pack/entities`, copied unchanged into `entities/`.
- Mojang's dedicated server 1.26.70.3, `behavior_packs/offhand_parity`, whose `entities.brarchive` was unpacked, file by file, unchanged, into `experiments/offhand_parity/entities/`.
- Mojang's dedicated server 1.26.70.3, `behavior_packs/vanilla*/loot_tables`, each table from the newest pack that has it, but `blocks/`, gathered into `entity_loot.json`, unchanged, as Basalt keeps it. Its entity tables are the same as bedrock-samples' for 1.26.60.
- Mojang's [bedrock-samples](https://github.com/Mojang/bedrock-samples) tag `v1.26.70.26-preview`, `behavior_pack/shapes`, which `voxel_shapes.json` keeps only the boxes of, written with `gradlew voxelShapes --args="v1.26.70.26-preview --write"` in Kore.
- Mojang's dedicated server 1.26.70.3, which `probed_block_states.json` was probed from, with `gradlew blockProbe --args="--server=26.70/bedrock_server --write"` in Kore, for the 28 blocks 1.26.70 adds that AllayMC doesn't name yet. Kore takes `block_states.json`'s word over it.
- minecraft-data commit [`9001b1ea`](https://github.com/PrismarineJS/minecraft-data/tree/9001b1ead1b14b554b88978ff97bcfe7233a2b31), `data/bedrock/1.26.30/blocks.json` and `items.json`, its newest Bedrock block and item data before its 1.26.60 data renamed the enchantment categories Kore reads, and `data/bedrock/1.19.1/enchantments.json`, its newest Bedrock enchantments. Kore fills in the blocks added since from older ones of their family, gives items added since a stack of 64, and adds the enchantments added since: Wind Burst, Density, Breach and Lunge.

## Updating

The data must match the client release Kore speaks, so it moves with `protocol` and `version` in Kore's `ServerConfig`:

1. Find the CloudburstMC/Data commit for the new release, minecraft-data's newest Bedrock block, item and enchantment data, BedrockData's newest item tags, and AllayMC's block states for the release.
2. Copy these files from them, unchanged, and update the commits above. Copy `behavior_pack/entities` from the release's bedrock-samples into `entities/`, and unpack the release's dedicated server's `behavior_packs/offhand_parity` entities into `experiments/offhand_parity/entities/`, while the experiment lasts. Rebuild `voxel_shapes.json` with Kore's `voxelShapes` tool at the release's bedrock-samples tag, and `probed_block_states.json` with its `blockProbe` tool and the release's dedicated server.
3. Run Kore's tests with the new data in `data/`. `BlockStatesTest` hashes every block state and compares it with the network ID the game itself gave that state, so it catches the palette and Kore's hashing drifting apart.
