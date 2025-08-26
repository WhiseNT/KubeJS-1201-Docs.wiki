# KubeJS Events 文档

KubeJS 提供了丰富的事件系统，允许您在 Minecraft 的各种时机执行自定义逻辑。以下文档详细列出了每个事件及其包含的属性。

## 1. ServerEvents (服务端事件)

服务端事件主要在服务端触发，用于处理配方、战利品表、命令等服务端逻辑。

### 事件列表：

1. `recipes(handler: (event: Internal.RecipesEventJS) => void)` - 处理配方相关事件
2. `specialRecipeSerializers(handler: (event: Internal.SpecialRecipeSerializerManager) => void)` - 特殊配方序列化器
3. `compostableRecipes(handler: (event: Internal.CompostableRecipesEventJS) => void)` - 堆肥配方
4. `entityLootTables(handler: (event: Internal.EntityLootEventJS) => void)` - 实体战利品表
5. `tick(handler: (event: Internal.ServerEventJS) => void)` - 服务端每刻执行
6. `command(extra: string, handler: (event: Internal.CommandEventJS) => void)` - 命令执行事件（可取消）
7. `blockLootTables(handler: (event: Internal.BlockLootEventJS) => void)` - 方块战利品表
8. `loaded(handler: (event: Internal.ServerEventJS) => void)` - 服务端加载完成
9. `customCommand(extra: string, handler: (event: Internal.CustomCommandEventJS) => void)` - 自定义命令（可取消）
10. `giftLootTables(handler: (event: Internal.GiftLootEventJS) => void)` - 礼物战利品表
11. `commandRegistry(handler: (event: Internal.CommandRegistryEventJS) => void)` - 命令注册
12. `afterRecipes(handler: (event: Internal.AfterRecipesLoadedEventJS) => void)` - 配方加载后执行
13. `chestLootTables(handler: (event: Internal.ChestLootEventJS) => void)` - 箱子战利品表
14. `unloaded(handler: (event: Internal.ServerEventJS) => void)` - 服务端卸载
15. `lowPriorityData(handler: (event: Internal.DataPackEventJS) => void)` - 低优先级数据包
16. `fishingLootTables(handler: (event: Internal.FishingLootEventJS) => void)` - 钓鱼战利品表
17. `genericLootTables(handler: (event: Internal.GenericLootEventJS) => void)` - 通用战利品表
18. `highPriorityData(handler: (event: Internal.DataPackEventJS) => void)` - 高优先级数据包

### Tag 相关事件：

- `tags(type: "item", handler: (event: TagEvent.Item) => void)`
- `tags(type: "block", handler: (event: TagEvent.Block) => void)`
- `tags(type: "fluid", handler: (event: TagEvent.Fluid) => void)`
- `tags(type: "entity_type", handler: (event: TagEvent.EntityType) => void)`
- `tags(type: "game_event", handler: (event: TagEvent.GameEvent) => void)`
- 以及更多...

## 2. ItemEvents (物品事件)

物品事件处理与物品相关的各种操作。

### 事件列表：

1. `rightClicked(extra: Internal.Item_, handler: (event: Internal.ItemClickedEventJS) => void)` - 物品右键点击（可取消）
   - extra: 特定物品
   - event.player: 玩家实体
   - event.hand: 手（主手或副手）
   - event.item: 物品堆

2. `crafted(extra: Internal.Item_, handler: (event: Internal.ItemCraftedEventJS) => void)` - 物品合成
   - extra: 特定物品
   - event.player: 玩家实体
   - event.item: 合成的物品
   - event.grid: 合成网格

3. `dropped(extra: Internal.Item_, handler: (event: Internal.ItemDroppedEventJS) => void)` - 物品丢弃（可取消）
   - extra: 特定物品
   - event.player: 玩家实体
   - event.item: 丢弃的物品

4. `tooltip(handler: (event: Internal.ItemTooltipEventJS) => void)` - 物品提示信息
   - event.item: 物品堆
   - event.entity: 实体（如果有）
   - event.advanced: 是否为高级提示

5. `modelProperties(handler: (event: Internal.ItemModelPropertiesEventJS) => void)` - 物品模型属性

6. `firstRightClicked(extra: Internal.Item_, handler: (event: Internal.ItemClickedEventJS) => void)` - 物品首次右键点击
   - extra: 特定物品
   - event.player: 玩家实体
   - event.hand: 手（主手或副手）
   - event.item: 物品堆

7. `modification(handler: (event: Internal.ItemModificationEventJS) => void)` - 物品修改

8. `pickedUp(extra: Internal.Item_, handler: (event: Internal.ItemPickedUpEventJS) => void)` - 物品拾取
   - extra: 特定物品
   - event.player: 玩家实体
   - event.item: 拾取的物品

9. `destroyed(extra: Internal.Item_, handler: (event: Internal.ItemDestroyedEventJS) => void)` - 物品销毁
   - extra: 特定物品
   - event.player: 玩家实体

10. `entityInteracted(extra: Internal.Item_, handler: (event: Internal.ItemEntityInteractedEventJS) => void)` - 实体交互（可取消）
    - extra: 特定物品
    - event.player: 玩家实体
    - event.entity: 被交互的实体
    - event.hand: 手（主手或副手）

11. `toolTierRegistry(handler: (event: Internal.ItemToolTierRegistryEventJS) => void)` - 工具等级注册

12. `foodEaten(extra: Internal.Item_, handler: (event: Internal.FoodEatenEventJS) => void)` - 食物食用（可取消）
    - extra: 特定物品
    - event.player: 玩家实体
    - event.item: 食用的食物

13. `firstLeftClicked(extra: Internal.Item_, handler: (event: Internal.ItemClickedEventJS) => void)` - 物品首次左键点击
    - extra: 特定物品
    - event.player: 玩家实体
    - event.hand: 手（主手或副手）
    - event.item: 物品堆

14. `armorTierRegistry(handler: (event: Internal.ItemArmorTierRegistryEventJS) => void)` - 护甲等级注册

15. `canPickUp(extra: Internal.Item_, handler: (event: Internal.ItemPickedUpEventJS) => void)` - 可否拾取（可取消）
    - extra: 特定物品
    - event.player: 玩家实体

16. `smelted(extra: Internal.Item_, handler: (event: Internal.ItemSmeltedEventJS) => void)` - 物品冶炼
    - extra: 特定物品
    - event.player: 玩家实体
    - event.item: 冶炼的物品

## 3. LevelEvents (世界事件)

处理与游戏世界相关的事件。

### 事件列表：

1. `loaded(extra: string, handler: (event: Internal.SimpleLevelEventJS) => void)` - 世界加载
   - extra: 资源位置
   - event.level: 世界对象

2. `unloaded(extra: string, handler: (event: Internal.SimpleLevelEventJS) => void)` - 世界卸载
   - extra: 资源位置
   - event.level: 世界对象

3. `beforeExplosion(handler: (event: Internal.ExplosionEventJS$Before) => void)` - 爆炸前（可取消）
   - event.level: 世界对象
   - event.explosion: 爆炸对象
   - event.position: 爆炸位置

4. `tick(extra: string, handler: (event: Internal.SimpleLevelEventJS) => void)` - 世界每刻执行
   - extra: 资源位置
   - event.level: 世界对象

5. `afterExplosion(handler: (event: Internal.ExplosionEventJS$After) => void)` - 爆炸后
   - event.level: 世界对象
   - event.explosion: 爆炸对象
   - event.position: 爆炸位置

## 4. WorldgenEvents (世界生成事件)

处理世界生成相关事件。

### 事件列表：

1. `add(handler: (event: Internal.AddWorldgenEventJS) => void)` - 添加世界生成
2. `remove(handler: (event: Internal.RemoveWorldgenEventJS) => void)` - 移除世界生成

## 5. NetworkEvents (网络事件)

处理网络数据包相关事件。

### 事件列表：

1. `dataReceived(extra: string, handler: (event: Internal.NetworkEventJS) => void)` - 数据接收（可取消）
   - extra: 字符串标识符
   - event.data: 接收的数据

## 6. EntityEvents (实体事件)

处理实体相关事件。

### 事件列表：

1. `spawned(extra: Internal.EntityType_<any>, handler: (event: Internal.EntitySpawnedEventJS) => void)` - 实体生成（可取消）
   - extra: 特定实体类型
   - event.entity: 生成的实体

2. `drops(extra: Internal.EntityType_<any>, handler: (event: Internal.LivingEntityDropsEventJS) => void)` - 实体掉落（可取消）
   - extra: 特定实体类型
   - event.entity: 死亡的实体
   - event.drops: 掉落物品列表
   - event.damageSource: 伤害来源

3. `checkSpawn(extra: Internal.EntityType_<any>, handler: (event: Internal.CheckLivingEntitySpawnEventJS) => void)` - 检查生成（可取消）
   - extra: 特定实体类型
   - event.entity: 生成的实体

4. `death(extra: Internal.EntityType_<any>, handler: (event: Internal.LivingEntityDeathEventJS) => void)` - 实体死亡（可取消）
   - extra: 特定实体类型
   - event.entity: 死亡的实体
   - event.damageSource: 伤害来源

5. `hurt(extra: Internal.EntityType_<any>, handler: (event: Internal.LivingEntityHurtEventJS) => void)` - 实体受伤（可取消）
   - extra: 特定实体类型
   - event.entity: 受伤的实体
   - event.damageSource: 伤害来源
   - event.amount: 伤害值

## 7. ClientEvents (客户端事件)

处理客户端相关事件。

### 事件列表：

1. `init(handler: (event: Internal.ClientInitEventJS) => void)` - 客户端初始化
2. `rightDebugInfo(handler: (event: Internal.DebugInfoEventJS) => void)` - 右侧调试信息
3. `leftDebugInfo(handler: (event: Internal.DebugInfoEventJS) => void)` - 左侧调试信息
4. `loggedIn(handler: (event: Internal.ClientEventJS) => void)` - 登录游戏
5. `atlasSpriteRegistry(extra: string, handler: (event: Internal.AtlasSpriteRegistryEventJS) => void)` - 图集精灵注册
   - extra: 字符串标识符
6. `loggedOut(handler: (event: Internal.ClientEventJS) => void)` - 登出游戏
7. `paintScreen(handler: (event: Internal.PaintScreenEventJS) => void)` - 屏幕绘制
8. `tick(handler: (event: Internal.ClientEventJS) => void)` - 客户端每刻执行
9. `painterUpdated(handler: (event: Internal.ClientEventJS) => void)` - 绘制器更新
10. `lang(extra: string, handler: (event: Internal.LangEventJS) => void)` - 语言文件
    - extra: 语言标识符
11. `highPriorityAssets(handler: (event: Internal.GenerateClientAssetsEventJS) => void)` - 高优先级资源

## 8. StartupEvents (启动事件)

处理游戏启动时的事件。

### 事件列表：

1. `init(handler: (event: Internal.StartupEventJS) => void)` - 初始化
2. `registry(type: string, handler: (event: Registry.*) => void)` - 注册表事件，支持多种类型：
   - `sound_event` - 声音事件
   - `fluid` - 流体
   - `mob_effect` - 生物效果
   - [block](file://d:\GAME\Minecraft\MC\.minecraft\versions\TEST1201\kubejs\probe\generated\internals\internal_25.d.ts#L1984-L1984) - 方块
   - `enchantment` - 附魔
   - [entity_type](file://d:\GAME\Minecraft\MC\.minecraft\versions\TEST1201\kubejs\probe\generated\internals\internal_25.d.ts#L1994-L1994) - 实体类型
   - [item](file://d:\GAME\Minecraft\MC\.minecraft\versions\TEST1201\kubejs\probe\generated\internals\internal_25.d.ts#L2007-L2007) - 物品
   - `potion` - 药水
   - `particle_type` - 粒子类型
   - 以及更多世界生成和Forge相关的注册类型...
3. `modifyCreativeTab(extra: string, handler: (event: Internal.CreativeTabEvent) => void)` - 修改创造模式物品栏
   - extra: 物品栏标识符
4. `recipeSchemaRegistry(handler: (event: Internal.RecipeSchemaRegistryEventJS) => void)` - 配方模式注册
5. `postInit(handler: (event: Internal.StartupEventJS) => void)` - 后初始化

## 9. BlockEvents (方块事件)

处理方块相关事件。

### 事件列表：

1. `broken(extra: Internal.Block_, handler: (event: Internal.BlockBrokenEventJS) => void)` - 方块破坏（可取消）
   - extra: 特定方块
   - event.block: 被破坏的方块
   - event.player: 破坏方块的玩家
   - event.item: 使用的物品

2. `detectorPowered(extra: string, handler: (event: Internal.DetectorBlockEventJS) => void)` - 检测器方块激活
   - extra: 字符串标识符
   - event.block: 检测器方块
   - event.level: 世界对象

3. `farmlandTrampled(extra: Internal.Block_, handler: (event: Internal.FarmlandTrampledEventJS) => void)` - 耕地践踏（可取消）
   - extra: 特定方块
   - event.block: 被践踏的方块
   - event.entity: 践踏的实体

4. `placed(extra: Internal.Block_, handler: (event: Internal.BlockPlacedEventJS) => void)` - 方块放置（可取消）
   - extra: 特定方块
   - event.block: 放置的方块
   - event.player: 放置方块的玩家
   - event.item: 使用的物品

5. `detectorUnpowered(extra: string, handler: (event: Internal.DetectorBlockEventJS) => void)` - 检测器方块失活
   - extra: 字符串标识符
   - event.block: 检测器方块
   - event.level: 世界对象

6. `leftClicked(extra: Internal.Block_, handler: (event: Internal.BlockLeftClickedEventJS) => void)` - 方块左键点击（可取消）
   - extra: 特定方块
   - event.block: 被点击的方块
   - event.player: 点击的玩家
   - event.item: 使用的物品
   - event.hand: 手（主手或副手）

7. `rightClicked(extra: Internal.Block_, handler: (event: Internal.BlockRightClickedEventJS) => void)` - 方块右键点击（可取消）
   - extra: 特定方块
   - event.block: 被点击的方块
   - event.player: 点击的玩家
   - event.item: 使用的物品
   - event.hand: 手（主手或副手）

8. `detectorChanged(extra: string, handler: (event: Internal.DetectorBlockEventJS) => void)` - 检测器方块变化
   - extra: 字符串标识符
   - event.block: 检测器方块
   - event.level: 世界对象

9. `modification(handler: (event: Internal.BlockModificationEventJS) => void)` - 方块修改

## 10. PlayerEvents (玩家事件)

处理玩家相关事件。

### 事件列表：

1. `decorateChat(handler: (event: Internal.PlayerChatDecorateEventJS) => void)` - 聊天装饰
   - event.player: 发送消息的玩家
   - event.username: 玩家名
   - event.message: 消息内容

2. `chestOpened(extra: Internal.MenuType_<any>, handler: (event: Internal.ChestEventJS) => void)` - 箱子打开
   - extra: 特定菜单类型
   - event.player: 玩家
   - event.block: 方块实体

3. `advancement(extra: string, handler: (event: Internal.PlayerAdvancementEventJS) => void)` - 进度获得（可取消）
   - extra: 资源位置
   - event.player: 玩家

4. `chat(handler: (event: Internal.PlayerChatDecorateEventJS) => void)` - 聊天（可取消）
   - event.player: 发送消息的玩家
   - event.username: 玩家名
   - event.message: 消息内容

5. `chestClosed(extra: Internal.MenuType_<any>, handler: (event: Internal.ChestEventJS) => void)` - 箱子关闭
   - extra: 特定菜单类型
   - event.player: 玩家
   - event.block: 方块实体

6. `loggedIn(handler: (event: Internal.SimplePlayerEventJS) => void)` - 玩家登录
   - event.player: 登录的玩家

7. `loggedOut(handler: (event: Internal.SimplePlayerEventJS) => void)` - 玩家登出
   - event.player: 登出的玩家

8. `inventoryClosed(extra: Internal.MenuType_<any>, handler: (event: Internal.InventoryEventJS) => void)` - 背包关闭
   - extra: 特定菜单类型
   - event.player: 玩家

9. `inventoryChanged(extra: Internal.Item_, handler: (event: Internal.InventoryChangedEventJS) => void)` - 背包变化
   - extra: 特定物品
   - event.player: 玩家
   - event.item: 变化的物品

10. `inventoryOpened(extra: Internal.MenuType_<any>, handler: (event: Internal.InventoryEventJS) => void)` - 背包打开
    - extra: 特定菜单类型
    - event.player: 玩家

11. `tick(handler: (event: Internal.SimplePlayerEventJS) => void)` - 玩家每刻执行
    - event.player: 玩家

12. `respawned(handler: (event: Internal.PlayerRespawnedEventJS) => void)` - 玩家重生
    - event.player: 重生的玩家

## 11. ProbeJSEvents (ProbeJS 事件)

处理与 ProbeJS 相关的事件。

### 事件列表：

1. `fileSaved(extra: string, handler: (event: Internal.VSCodeFileSavedEventJS) => void)` - 文件保存
   - extra: 字符串标识符
2. `generateDoc(handler: (event: Internal.DocGenerationEventJS) => void)` - 生成文档

以上是基于您提供的probe文件分析得出的KubeJS事件系统文档。每个事件都包含了其触发时机、参数类型、特殊属性（如是否可取消等）以及事件对象的属性。