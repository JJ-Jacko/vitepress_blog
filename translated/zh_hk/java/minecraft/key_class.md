## 物品
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| ItemIds | net.minecraft.references | 註冊原版物品的 ID |
| Items | net.minecraft.world.item | 註冊原版物品 |

## 方塊
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| BlockItemIds | net.minecraft.references | 註冊原版方塊物品的 ID |
| BlockIds | net.minecraft.references | 註冊原版方塊的 ID |
| Blocks | net.minecraft.world.level.block | 註冊原版方塊物品和方塊 |
::: tip 小貼士
* `BlockItemIds` 包含方塊物品的 ID，玩家可以透過相應的方塊物品取得及放置大部分方塊。
* `BlockIds` 包含方塊本身的 ID，當中亦包括沒有相應方塊物品的方塊，
    例如水、熔岩及火焰。
:::

## 實體
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| EntityTypeIds | net.minecraft.world.entity | 註冊原版實體的 ID |
| EntityTypes | net.minecraft.world.entity | 註冊原版實體 |
| ModelLayers | net.minecraft.client.model.geom | 註冊原版模型圖層 |

## 標籤
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| ItemTags | net.minecraft.tags | 註冊原版物品的標籤 |
| BlockTags | net.minecraft.tags | 註冊原版方塊的標籤 |

## 其他
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| VillagerTrades | net.minecraft.world.item.trading | 註冊原版村民交易 |

## 生成器
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| ItemModelGenerators | net.minecraft.client.data.models | 生成原版物品模型 |
| BlockModelGenerators | net.minecraft.client.data.models | 生成原版方塊模型 |
| VanillaRecipeProvider | net.minecraft.data.recipes.packs | 生成原版配方 |
| VanillaBlockLoot | net.minecraft.data.loot.packs | 生成原版方塊戰利品表 |
| VanillaItemTagsProvider | net.minecraft.data.tags | 生成原版物品標籤 |
| VanillaBlockItemTagsProvider | net.minecraft.data.tags | 生成原版方塊物品標籤 |
| VillagerTradesTagsProvider | net.minecraft.data.tags | 生成原版村民交易標籤 |
| CreativeModeTabs | net.minecraft.world.item | 生成原版創造模式物品欄 |

## 元件
| 類別 | 套件 | 描述 |
| --- | --- | --- |
| DataComponents | net.minecraft.core.component | 註冊原版元件 |
