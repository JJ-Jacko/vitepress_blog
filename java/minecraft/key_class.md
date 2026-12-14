This section compares the key classes in vanilla Minecraft with their counterparts in a mod with the ID `test-mod`.

## Item
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMItemIds | ItemIds | net.minecraft.references | Register items ids |
| TMItems | Items | net.minecraft.world.item | Register items |

## Block
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMBlockItemIds | BlockItemIds | net.minecraft.references | Register block items ids |
| TMBlockIds | BlockIds | net.minecraft.references | Register blocks ids |
| TMBlocks | Blocks | net.minecraft.world.level.block | Register block items and blocks |
::: tip
* `BlockItemIds` contains the IDs of block items, which allow players to obtain and place most blocks.
* `BlockIds` contains the IDs of blocks themselves, including blocks without a corresponding block item,
    such as water, lava, and fire.
:::

## Entity
| Mod Class / Method | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMEntityIds | EntityTypeIds | net.minecraft.world.entity | Register entity ids |
| TMEntities | EntityTypes | net.minecraft.world.entity | Register entities |
| TMModelLayers | ModelLayers | net.minecraft.client.model.geom | Register model layers |
| TMClient.registerEntityRenderers() | EntityRenderers | net.minecraft.client.renderer.entity | Register entity renderers |
| TMClient.registerLayerDefinitions() | LayerDefinitions | net.minecraft.client.model.geom | Register entity layers |

## Sound
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMSounds | SoundEvents | net.minecraft.sounds | Register sound events |

## Tag
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMItemTags | ItemTags | net.minecraft.tags | Register item tags |
| TMBlockTags | BlockTags | net.minecraft.tags | Register block tags |

## Other
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMVillagerTrades | VillagerTrades | net.minecraft.world.item.trading | Register villager trades |

## Generator
| Mod Class / Method | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMModelProvider.generateItemModels() | ItemModelGenerators | net.minecraft.client.data.models | Generate item models |
| TMModelProvider.generateBlockStateModels() | BlockModelGenerators | net.minecraft.client.data.models | Generate block models |
| TMRecipeProvider | VanillaRecipeProvider | net.minecraft.data.recipes.packs | Generate recipes |
| TMBlockLoot | VanillaBlockLoot | net.minecraft.data.loot.packs | Generate block loot tables |
| TMItemTagsProvider | VanillaItemTagsProvider | net.minecraft.data.tags | Generate item tags |
| TMBlockItemTagsProvider | VanillaBlockItemTagsProvider | net.minecraft.data.tags | Generate block item tags |
| TMVillagerTradesTagsProvider | VillagerTradesTagsProvider | net.minecraft.data.tags | Generate villager trades tags |
| TMCreativeModeTabs | CreativeModeTabs | net.minecraft.world.item | Generate creative mode tabs |

## Component
| Mod Class | Vanilla Class | Vanilla Package | Description |
| --- | --- | --- | --- |
| TMComponents | DataComponents | net.minecraft.core.component | Register components |
