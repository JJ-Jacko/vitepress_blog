## Item
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| ItemIds | net.minecraft.references | Register items ids |
| Items | net.minecraft.world.item | Register items |

## Block
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| BlockItemIds | net.minecraft.references | Register block items ids |
| BlockIds | net.minecraft.references | Register blocks ids |
| Blocks | net.minecraft.world.level.block | Register block items and blocks |
::: tip
* `BlockItemIds` contains the IDs of block items, which allow players to obtain and place most blocks.
* `BlockIds` contains the IDs of blocks themselves, including blocks without a corresponding block item,
    such as water, lava, and fire.
:::

## Entity
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| EntityTypeIds | net.minecraft.world.entity | Register entity ids |
| EntityTypes | net.minecraft.world.entity | Register entities |
| ModelLayers | net.minecraft.client.model.geom | Register model layers |

## Tag
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| ItemTags | net.minecraft.tags | Register item tags |
| BlockTags | net.minecraft.tags | Register block tags |

## Other
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| VillagerTrades | net.minecraft.world.item.trading | Register villager trades |

## Generator
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| ItemModelGenerators | net.minecraft.client.data.models | Generate item models |
| BlockModelGenerators | net.minecraft.client.data.models | Generate block models |
| VanillaRecipeProvider | net.minecraft.data.recipes.packs | Generate recipes |
| VanillaBlockLoot | net.minecraft.data.loot.packs | Generate block loot tables |
| VanillaItemTagsProvider | net.minecraft.data.tags | Generate item tags |
| VanillaBlockItemTagsProvider | net.minecraft.data.tags | Generate block item tags |
| VillagerTradesTagsProvider | net.minecraft.data.tags | Generate villager trades tags |
| CreativeModeTabs | net.minecraft.world.item | Generate creative mode tabs |

## Component
| Vanilla Class | Vanilla Package | Description |
| --- | --- | --- |
| DataComponents | net.minecraft.core.component | Register components |
