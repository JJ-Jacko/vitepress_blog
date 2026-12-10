## 物品
### ItemIds
注册原版物品的 ID
* `net.minecraft.references`
### Items
注册原版物品
* `net.minecraft.world.item`

## 方块
::: tip 小贴士
* `BlockItemIds` 包含方块物品的 ID，玩家可以通过对应的方块物品获取并放置大多数方块。
* `BlockIds` 包含方块自身的 ID，其中也包括没有对应方块物品的方块，
    例如水、岩浆和火焰。
:::
### BlockItemIds
注册原版方块物品的 ID
* `net.minecraft.references`
### BlockIds
注册原版方块的 ID
* `net.minecraft.references`
### Blocks
注册原版方块物品和方块  
* `net.minecraft.world.level.block`

## 实体
### EntityTypeIds
注册原版实体的 ID
* `net.minecraft.world.entity`
### EntityTypes
注册原版实体
* `net.minecraft.world.entity`
### ModelLayers
注册原版模型图层
* `net.minecraft.client.model.geom`

## 标签
### ItemTags
注册原版物品的标签
* `net.minecraft.tags`
### BlockTags
注册原版方块的标签
* `net.minecraft.tags`

## 其他
### VillagerTrades
注册原版村民交易
* `net.minecraft.world.item.trading`

## 生成器
### ItemModelGenerators
生成原版的物品模型
* `net.minecraft.client.data.models`
### BlockModelGenerators
生成原版的方块模型
* `net.minecraft.client.data.models`
### VanillaRecipeProvider
生成原版的配方
* `net.minecraft.data.recipes.packs`
### VanillaBlockLoot
生成原版的方块战利品表
* `net.minecraft.data.loot.packs`
### VanillaItemTagsProvider
生成原版的物品标签
* `net.minecraft.data.tags`
### VanillaBlockItemTagsProvider
生成原版的方块物品标签
* `net.minecraft.data.tags`
### VillagerTradesTagsProvider
生成原版村民交易标签
* `net.minecraft.data.tags`
### CreativeModeTabs
生成原版的创造模式物品栏
* `net.minecraft.world.item`

## 组件
### DataComponents
注册原版组件
* `net.minecraft.core.component`
