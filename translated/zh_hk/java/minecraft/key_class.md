本節會比較原版 Minecraft 中的關鍵類別，以及模組 ID 為 `test-mod` 的模組中與之對應的類別。

## 物品
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMItemIds | ItemIds | net.minecraft.references | 註冊物品的 ID |
| TMItems | Items | net.minecraft.world.item | 註冊物品 |

## 方塊
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMBlockItemIds | BlockItemIds | net.minecraft.references | 註冊方塊物品的 ID |
| TMBlockIds | BlockIds | net.minecraft.references | 註冊方塊的 ID |
| TMBlocks | Blocks | net.minecraft.world.level.block | 註冊方塊物品和方塊 |
::: tip 小貼士
* `BlockItemIds` 包含方塊物品的 ID，玩家可以透過相應的方塊物品取得及放置大部分方塊。
* `BlockIds` 包含方塊本身的 ID，當中亦包括沒有相應方塊物品的方塊，
    例如水、熔岩及火焰。
:::

## 實體
| 模組類別 / 方法 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMEntityIds | EntityTypeIds | net.minecraft.world.entity | 註冊實體的 ID |
| TMEntities | EntityTypes | net.minecraft.world.entity | 註冊實體 |
| TMModelLayers | ModelLayers | net.minecraft.client.model.geom | 註冊模型圖層 |
| TMClient.registerEntityRenderers() | EntityRenderers | net.minecraft.client.renderer.entity | 註冊實體渲染器 |
| TMClient.registerLayerDefinitions() | LayerDefinitions | net.minecraft.client.model.geom | 註冊實體圖層 |

## 音效
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMSounds | SoundEvents | net.minecraft.sounds | 註冊音效事件 |

## 標籤
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMItemTags | ItemTags | net.minecraft.tags | 註冊物品的標籤 |
| TMBlockTags | BlockTags | net.minecraft.tags | 註冊方塊的標籤 |

## 其他
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMVillagerTrades | VillagerTrades | net.minecraft.world.item.trading | 註冊村民交易 |

## 生成器
| 模組類別 / 方法 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMModelProvider.generateItemModels() | ItemModelGenerators | net.minecraft.client.data.models | 生成物品模型 |
| TMModelProvider.generateBlockStateModels() | BlockModelGenerators | net.minecraft.client.data.models | 生成方塊模型 |
| TMRecipeProvider | VanillaRecipeProvider | net.minecraft.data.recipes.packs | 生成配方 |
| TMBlockLoot | VanillaBlockLoot | net.minecraft.data.loot.packs | 生成方塊戰利品表 |
| TMItemTagsProvider | VanillaItemTagsProvider | net.minecraft.data.tags | 生成物品標籤 |
| TMBlockItemTagsProvider | VanillaBlockItemTagsProvider | net.minecraft.data.tags | 生成方塊物品標籤 |
| TMVillagerTradesTagsProvider | VillagerTradesTagsProvider | net.minecraft.data.tags | 生成村民交易標籤 |
| TMCreativeModeTabs | CreativeModeTabs | net.minecraft.world.item | 生成創造模式物品欄 |

## 元件
| 模組類別 | 原版類別 | 原版套件 | 描述 |
| --- | --- | --- | --- |
| TMComponents | DataComponents | net.minecraft.core.component | 註冊元件 |
