## 物品
| 类 | 包名 | 描述 |
| --- | --- | --- |
| ItemIds | net.minecraft.references | 注册原版物品的 ID |
| Items | net.minecraft.world.item | 注册原版物品 |

## 方块
| 类 | 包名 | 描述 |
| --- | --- | --- |
| BlockItemIds | net.minecraft.references | 注册原版方块物品的 ID |
| BlockIds | net.minecraft.references | 注册原版方块的 ID |
| Blocks | net.minecraft.world.level.block | 注册原版方块物品和方块 |
::: tip 小贴士
* `BlockItemIds` 包含方块物品的 ID，玩家可以通过对应的方块物品获取并放置大多数方块。
* `BlockIds` 包含方块自身的 ID，其中也包括没有对应方块物品的方块，
    例如水、岩浆和火焰。
:::

## 实体
| 类 | 包名 | 描述 |
| --- | --- | --- |
| EntityTypeIds | net.minecraft.world.entity | 注册原版实体的 ID |
| EntityTypes | net.minecraft.world.entity | 注册原版实体 |
| ModelLayers | net.minecraft.client.model.geom | 注册原版模型图层 |

## 标签
| 类 | 包名 | 描述 |
| --- | --- | --- |
| ItemTags | net.minecraft.tags | 注册原版物品的标签 |
| BlockTags | net.minecraft.tags | 注册原版方块的标签 |

## 其他
| 类 | 包名 | 描述 |
| --- | --- | --- |
| VillagerTrades | net.minecraft.world.item.trading | 注册原版村民交易 |

## 生成器
| 类 | 包名 | 描述 |
| --- | --- | --- |
| ItemModelGenerators | net.minecraft.client.data.models | 生成原版物品模型 |
| BlockModelGenerators | net.minecraft.client.data.models | 生成原版方块模型 |
| VanillaRecipeProvider | net.minecraft.data.recipes.packs | 生成原版配方 |
| VanillaBlockLoot | net.minecraft.data.loot.packs | 生成原版方块战利品表 |
| VanillaItemTagsProvider | net.minecraft.data.tags | 生成原版物品标签 |
| VanillaBlockItemTagsProvider | net.minecraft.data.tags | 生成原版方块物品标签 |
| VillagerTradesTagsProvider | net.minecraft.data.tags | 生成原版村民交易标签 |
| CreativeModeTabs | net.minecraft.world.item | 生成原版创造模式物品栏 |

## 组件
| 类 | 包名 | 描述 |
| --- | --- | --- |
| DataComponents | net.minecraft.core.component | 注册原版组件 |
