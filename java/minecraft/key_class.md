## Items
| Class | Package | Description |
| --- | --- | --- |
| ItemIds | net.minecraft.references | Register vanilla items ids |
| Items | net.minecraft.world.item | Register vanilla items |

## Blocks
| Class | Package | Description |
| --- | --- | --- |
| BlockItemIds | net.minecraft.references | Register vanilla block items ids |
| BlockIds | net.minecraft.references | Register vanilla blocks ids |
| Blocks | net.minecraft.world.level.block | Register vanilla block items and blocks |
::: tip
* `BlockItemIds` contains the IDs of block items, which allow players to obtain and place most blocks.
* `BlockIds` contains the IDs of blocks themselves, including blocks without a corresponding block item,
    such as water, lava, and fire.
:::

## Entities
| Class | Package | Description |
| --- | --- | --- |
| EntityTypeIds | net.minecraft.world.entity | Register vanilla entity ids |
| EntityTypes | net.minecraft.world.entity | Register vanilla entities |
| ModelLayers | net.minecraft.client.model.geom | Register vanilla model layers |

## Tags
| Class | Package | Description |
| --- | --- | --- |
| ItemTags | net.minecraft.tags | Register vanilla item tags |
| BlockTags | net.minecraft.tags | Register vanilla block tags |

## Other
| Class | Package | Description |
| --- | --- | --- |
| VillagerTrades | net.minecraft.world.item.trading | Register vanilla villager trades |

## Generators
| Class | Package | Description |
| --- | --- | --- |
| ItemModelGenerators | net.minecraft.client.data.models | Generate vanilla item models |
| BlockModelGenerators | net.minecraft.client.data.models | Generate vanilla block models |
| VanillaRecipeProvider | net.minecraft.data.recipes.packs | Generate vanilla recipes |
| VanillaBlockLoot | net.minecraft.data.loot.packs | Generate vanilla block loot tables |
| VanillaItemTagsProvider | net.minecraft.data.tags | Generate vanilla item tags |
| VanillaBlockItemTagsProvider | net.minecraft.data.tags | Generate vanilla block item tags |
| VillagerTradesTagsProvider | net.minecraft.data.tags | Generate vanilla villager trades tags |
| CreativeModeTabs | net.minecraft.world.item | Generate vanilla creative mode tabs |

## Components
| Class | Package | Description |
| --- | --- | --- |
| DataComponents | net.minecraft.core.component | Register vanilla components |
