本节将对比原版 Minecraft 中的关键类与模组 ID 为 `test-mod` 的模组中的对应类。

## 物品
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMItemIds | ItemIds | net.minecraft.references | 注册物品的 ID |
| TMItems | Items | net.minecraft.world.item | 注册物品 |

## 方块
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMBlockItemIds | BlockItemIds | net.minecraft.references | 注册方块物品的 ID |
| TMBlockIds | BlockIds | net.minecraft.references | 注册方块的 ID |
| TMBlocks | Blocks | net.minecraft.world.level.block | 注册方块物品和方块 |
::: tip 小贴士
* `BlockItemIds` 包含方块物品的 ID，玩家可以通过对应的方块物品获取并放置大多数方块。
* `BlockIds` 包含方块自身的 ID，其中也包括没有对应方块物品的方块，
    例如水、岩浆和火焰。
:::

## 实体
| 模组类 / 方法 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMEntityIds | EntityTypeIds | net.minecraft.world.entity | 注册实体的 ID |
| TMEntities | EntityTypes | net.minecraft.world.entity | 注册实体 |
| TMModelLayers | ModelLayers | net.minecraft.client.model.geom | 注册模型图层 |
| TMClient.registerEntityRenderers() | EntityRenderers | net.minecraft.client.renderer.entity | 注册实体渲染器 |
| TMClient.registerLayerDefinitions() | LayerDefinitions | net.minecraft.client.model.geom | 注册实体图层 |

## 音效
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMSounds | SoundEvents | net.minecraft.sounds | 注册音效事件 |

## 标签
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMItemTags | ItemTags | net.minecraft.tags | 注册物品的标签 |
| TMBlockTags | BlockTags | net.minecraft.tags | 注册方块的标签 |

## 其他
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMVillagerTrades | VillagerTrades | net.minecraft.world.item.trading | 注册村民交易 |

## 生成器
| 模组类 / 方法 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMModelProvider.generateItemModels() | ItemModelGenerators | net.minecraft.client.data.models | 生成物品模型 |
| TMModelProvider.generateBlockStateModels() | BlockModelGenerators | net.minecraft.client.data.models | 生成方块模型 |
| TMRecipeProvider | VanillaRecipeProvider | net.minecraft.data.recipes.packs | 生成配方 |
| TMBlockLoot | VanillaBlockLoot | net.minecraft.data.loot.packs | 生成方块战利品表 |
| TMItemTagsProvider | VanillaItemTagsProvider | net.minecraft.data.tags | 生成物品标签 |
| TMBlockItemTagsProvider | VanillaBlockItemTagsProvider | net.minecraft.data.tags | 生成方块物品标签 |
| TMVillagerTradesTagsProvider | VillagerTradesTagsProvider | net.minecraft.data.tags | 生成村民交易标签 |
| TMCreativeModeTabs | CreativeModeTabs | net.minecraft.world.item | 生成创造模式物品栏 |

## 组件
| 模组类 | 原版类 | 原版包名 | 描述 |
| --- | --- | --- | --- |
| TMComponents | DataComponents | net.minecraft.core.component | 注册组件 |
