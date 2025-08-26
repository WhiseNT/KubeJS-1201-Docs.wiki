
# LightningBolt 类文档

## 类名
LightningBolt

## 类路径
- ProbeJS Legacy版本路径：`packages/net/minecraft/world/entity/$LightningBolt`
- ProbeJS 6版本路径：`net.minecraft.world.entity.LightningBolt`

## 类描述
LightningBolt 类表示 Minecraft 中的闪电实体。当雷暴天气中发生雷击时，会生成此类的实例。闪电可以点燃方块、对实体造成伤害，并触发与雷击相关的游戏机制。

## 属性

| 属性名 | 类型 | 描述 |
|--------|------|------|
| seed | long | 闪电的种子值 |
| block | BlockContainerJS | 闪电击中的方块 |
| blocksSetOnFire | integer | 被闪电点燃的方块数量 |
| cause | ServerPlayer | 引起闪电的玩家（如果有的话） |
| damage | float | 闪电造成的伤害值 |
| displayName | Component | 显示名称 |
| facing | Direction | 朝向 |
| hitEntities | Stream<Entity> | 被闪电击中的实体流 |
| item | ItemStack | 相关物品堆 |
| level | Level | 所在世界 |
| motionX | double | X轴运动速度 |
| motionY | double | Y轴运动速度 |
| motionZ | double | Z轴运动速度 |
| name | Component | 名称 |
| nbt | CompoundTag | NBT数据 |
| parts | PartEntity<any>[] | 实体部件 |
| passengers | EntityArrayList | 乘坐的实体列表 |
| profile | GameProfile | 游戏配置文件 |
| scriptType | ScriptType | 脚本类型 |
| server | MinecraftServer | 服务器实例 |
| stepHeight | float | 步高 |
| teamId | string | 队伍ID |
| type | string | 实体类型 |
| ambientCreature | boolean | 是否为环境生物 |
| animal | boolean | 是否为动物 |
| frame | boolean | 是否为物品展示框 |
| living | boolean | 是否为活体 |
| monster | boolean | 是否为怪物 |
| multipartEntity | boolean | 是否为多部分实体 |
| peacefulCreature | boolean | 是否为和平生物 |
| player | boolean | 是否为玩家 |
| waterCreature | boolean | 是否为水生生物 |

## 方法

### 构造方法

在 KubeJS 中创建 LightningBolt 实体，推荐使用以下方式：
```javascript
const bolt = event.level.createEntity('lightning_bolt')
```

如果需要直接使用 Java 类，可以使用以下方式：
```javascript
const $LightningBolt = Java.loadClass("net.minecraft.world.entity.LightningBolt")
const bolt = new $LightningBolt(entityType, level)
```

参数说明：
- entityType: EntityType<LightningBolt> - 实体类型
- level: Level - 世界实例

### 公共方法

| 方法签名 | 返回类型 | 描述 |
|----------|----------|------|
| alwaysAccepts() | boolean | 是否总是接受某些条件 |
| attack(hp: float) | void | 对实体进行攻击 |
| canBeRiddenUnderFluidType(fluidType0: FluidType, entity1: Entity) | boolean | 检查在流体类型下是否可以被骑乘 |
| canFluidExtinguish(fluidType0: FluidType) | boolean | 检查流体是否能熄灭此实体 |
| canHydrateInFluidType(fluidType0: FluidType) | boolean | 检查在指定流体类型中是否能保持湿润 |
| canRiderInteract() | boolean | 检查骑手是否可以交互 |
| canStartSwimming() | boolean | 检查是否可以开始游泳 |
| canSwimInFluidType(fluidType0: FluidType) | boolean | 检查是否可以在指定流体类型中游泳 |
| deserializeNBT(compoundTag0: CompoundTag) | void | 从NBT数据反序列化 |
| getBlock() | BlockContainerJS | 获取方块容器 |
| getBlocksSetOnFire() | integer | 获取被点燃的方块数量 |
| getCapability<T>(capability0: Capability<T>) | LazyOptional<T> | 获取能力 |
| getCause() | ServerPlayer | 获取引起闪电的玩家 |
| getClassification(boolean0: boolean) | MobCategory | 获取生物分类 |
| getDamage() | float | 获取伤害值 |
| getDisplayName() | Component | 获取显示名称 |
| getDistance(x: double, y: double, z: double) | double | 获取到指定坐标的距离 |
| getDistance(pos: BlockPos) | double | 获取到指定位置的距离 |
| getDistanceSq(pos: BlockPos) | double | 获取到指定位置的距离平方 |
| getEyeHeightForge(pose0: Pose, entityDimensions1: EntityDimensions) | float | 获取Forge的视线高度 |
| getFacing() | Direction | 获取朝向 |
| getFluidFallDistanceModifier(fluidType0: FluidType) | float | 获取流体坠落距离修正值 |
| getFluidMotionScale(fluidType0: FluidType) | double | 获取流体运动比例 |
| getHitEntities() | Stream<Entity> | 获取被击中的实体流 |
| getItem() | ItemStack | 获取物品堆 |
| getLevel() | Level | 获取所在世界 |
| getMotionX() | double | 获取X轴运动速度 |
| getMotionY() | double | 获取Y轴运动速度 |
| getMotionZ() | double | 获取Z轴运动速度 |
| getName() | Component | 获取名称 |
| getNbt() | CompoundTag | 获取NBT数据 |
| getParts() | PartEntity<any>[] | 获取实体部件 |
| getPassengers() | EntityArrayList | 获取乘坐的实体列表 |
| getPickedResult(hitResult0: HitResult) | ItemStack | 获取拾取结果 |
| getProfile() | GameProfile | 获取游戏配置文件 |
| getScriptType() | ScriptType | 获取脚本类型 |
| getServer() | MinecraftServer | 获取服务器实例 |
| getSoundFromFluidType(fluidType0: FluidType, soundAction1: SoundAction) | SoundEvent | 获取流体类型的声音 |
| getStepHeight() | float | 获取步高 |
| getTeamId() | string | 获取队伍ID |
| getType() | string | 获取实体类型 |
| handler$zzg000$handleLightning(ci: CallbackInfo, list: List<any>) | void | 处理闪电的事件处理器 |
| hasCustomOutlineRendering(player0: Player) | boolean | 检查是否有自定义轮廓渲染 |
| isAmbientCreature() | boolean | 检查是否为环境生物 |
| isAnimal() | boolean | 检查是否为动物 |
| isEyeInFluidType(fluidType0: FluidType) | boolean | 检查视线是否在指定流体类型中 |
| isFrame() | boolean | 检查是否为物品展示框 |
| isInFluidType(biPredicate0: BiPredicate<FluidType, double>) | boolean | 检查是否在流体类型中 |
| isInFluidType(fluidType0: FluidType) | boolean | 检查是否在指定流体类型中 |
| isInFluidType(fluidState0: FluidState) | boolean | 检查是否在流体状态中 |
| isLiving() | boolean | 检查是否为活体 |
| isMonster() | boolean | 检查是否为怪物 |
| isMultipartEntity() | boolean | 检查是否为多部分实体 |
| isOnScoreboardTeam(teamId: string) | boolean | 检查是否在指定记分板队伍中 |
| isPeacefulCreature() | boolean | 检查是否为和平生物 |
| isPlayer() | boolean | 检查是否为玩家 |
| isPushedByFluid(fluidType0: FluidType) | boolean | 检查是否被流体推动 |
| isWaterCreature() | boolean | 检查是否为水生生物 |
| mergeNbt(tag: CompoundTag) | Entity | 合并NBT数据 |
| playSound(id: SoundEvent, volume: float, pitch: float) | void | 播放声音 |
| playSound(id: SoundEvent) | void | 播放声音 |
| rayTrace(distance: double) | RayTraceResultJS | 射线追踪 |
| rayTrace(distance: double, fluids: boolean) | RayTraceResultJS | 射线追踪（可选择是否包含流体） |
| runCommand(command: string) | integer | 运行命令 |
| runCommandSilent(command: string) | integer | 静默运行命令 |
| self() | Entity | 获取自身实例 |
| serializeNBT() | CompoundTag | 序列化为NBT数据 |
| setCause(serverPlayer0: ServerPlayer) | void | 设置引起闪电的玩家 |
| setDamage(float0: float) | void | 设置伤害值 |
| setMotionX(x: double) | void | 设置X轴运动速度 |
| setMotionY(y: double) | void | 设置Y轴运动速度 |
| setMotionZ(z: double) | void | 设置Z轴运动速度 |
| setNbt(nbt: CompoundTag) | void | 设置NBT数据 |
| setPosition(block: BlockContainerJS) | void | 设置位置 |
| setPosition(x: double, y: double, z: double) | void | 设置位置 |
| setPositionAndRotation(x: double, y: double, z: double, yaw: float, pitch: float) | void | 设置位置和旋转 |
| setRotation(yaw: float, pitch: float) | void | 设置旋转 |
| setStatusMessage(message: Component) | void | 设置状态消息 |
| setVisualOnly(boolean0: boolean) | void | 设置仅为视觉效果 |
| setX(x: double) | void | 设置X坐标 |
| setY(y: double) | void | 设置Y坐标 |
| setZ(z: double) | void | 设置Z坐标 |
| shouldRiderSit() | boolean | 检查骑手是否应坐下 |
| shouldUpdateFluidWhileBoating(fluidState0: FluidState, boat1: Boat) | boolean | 检查划船时是否应更新流体 |
| spawn() | void | 生成实体 |
| teleportTo(dimension: ResourceLocation, x: double, y: double, z: double, yaw: float, pitch: float) | void | 传送到指定维度和位置 |
| tell(message: Component) | void | 发送消息给实体 |

## 使用注意事项
1. ProbeJS Legacy版本需要使用`$LightningBolt_`形式引用类
2. ProbeJS 6版本需要使用[Internal.LightningBolt_](file://d:\GAME\Minecraft\MC\.minecraft\versions\TEST1201\kubejs\probe\generated\internals\internal_8.d.ts#L10543-L10543)形式引用类
3. 禁止直接实例化对象或调用方法
4. 实际使用这些类时必须通过`Java.loadClass('net.minecraft.world.entity.LightningBolt')`方式加载
5. 优先考虑使用KubeJS高级API而不是直接操作内部类
6. 在KubeJS中推荐使用`event.level.createEntity('lightning_bolt')`方式创建闪电实体

## 相关类
- [EntityType](#) - LightningBolt 的实体类型在 EntityType 类中以 LIGHTNING_BOLT 常量形式存在
- [Entity](#) - LightningBolt 继承自基础 Entity 类

# Entity 类文档

## 类名
Entity

## 类路径
- ProbeJS Legacy版本路径：`packages/net/minecraft/world/entity/$Entity`
- ProbeJS 6版本路径：`net.minecraft.world.entity.Entity`

## 类描述
Entity 类是Minecraft中所有实体的基类。它定义了实体的基本属性和行为，包括位置、运动、NBT数据处理等。所有游戏中的实体，如玩家、怪物、物品、载具等都继承自这个类。

## 属性

Entity类包含大量属性，这些属性可以通过getter和setter方法访问：

| 属性名 | 类型 | 描述 |
|--------|------|------|
| block | BlockContainerJS | 实体所在的方块位置 |
| displayName | Component | 实体的显示名称 |
| facing | Direction | 实体的朝向 |
| item | ItemStack | 与实体相关的物品堆 |
| level | Level | 实体所在的世界 |
| motionX | double | 实体在X轴上的运动速度 |
| motionY | double | 实体在Y轴上的运动速度 |
| motionZ | double | 实体在Z轴上的运动速度 |
| name | Component | 实体的名称 |
| nbt | CompoundTag | 实体的NBT数据 |
| parts | PartEntity<any>[] | 实体的部件（用于多部分实体） |
| passengers | EntityArrayList | 乘坐该实体的其他实体列表 |
| profile | GameProfile | 实体的游戏配置文件（主要用于玩家） |
| scriptType | ScriptType | 脚本类型 |
| server | MinecraftServer | 服务器实例 |
| stepHeight | float | 实体的步高 |
| teamId | string | 实体所属队伍的ID |
| type | string | 实体的类型字符串 |
| ambientCreature | boolean | 是否为环境生物 |
| animal | boolean | 是否为动物 |
| frame | boolean | 是否为物品展示框 |
| living | boolean | 是否为活体 |
| monster | boolean | 是否为怪物 |
| multipartEntity | boolean | 是否为多部分实体 |
| peacefulCreature | boolean | 是否为和平生物 |
| player | boolean | 是否为玩家 |
| waterCreature | boolean | 是否为水生生物 |

## 方法

Entity类提供了大量方法来操作和查询实体的状态：

### 构造方法
Entity类通常由Minecraft内部构造，一般不直接实例化。

### 公共方法

| 方法签名 | 返回类型 | 描述 |
|----------|----------|------|
| alwaysAccepts() | boolean | 是否总是接受某些条件 |
| attack(hp: float) | void | 对实体进行攻击 |
| canBeRiddenUnderFluidType(fluidType0: FluidType, entity1: Entity) | boolean | 检查在流体类型下是否可以被骑乘 |
| canFluidExtinguish(fluidType0: FluidType) | boolean | 检查流体是否能熄灭此实体 |
| canHydrateInFluidType(fluidType0: FluidType) | boolean | 检查在指定流体类型中是否能保持湿润 |
| canRiderInteract() | boolean | 检查骑手是否可以交互 |
| canStartSwimming() | boolean | 检查是否可以开始游泳 |
| canSwimInFluidType(fluidType0: FluidType) | boolean | 检查是否可以在指定流体类型中游泳 |
| deserializeNBT(compoundTag0: CompoundTag) | void | 从NBT数据反序列化 |
| getBlock() | BlockContainerJS | 获取方块容器 |
| getCapability<T>(capability0: Capability<T>) | LazyOptional<T> | 获取能力 |
| getClassification(boolean0: boolean) | MobCategory | 获取生物分类 |
| getDisplayName() | Component | 获取显示名称 |
| getDistance(x: double, y: double, z: double) | double | 获取到指定坐标的距离 |
| getDistance(pos: BlockPos) | double | 获取到指定位置的距离 |
| getDistanceSq(pos: BlockPos) | double | 获取到指定位置的距离平方 |
| getEyeHeightForge(pose0: Pose, entityDimensions1: EntityDimensions) | float | 获取Forge的视线高度 |
| getFacing() | Direction | 获取朝向 |
| getFluidFallDistanceModifier(fluidType0: FluidType) | float | 获取流体坠落距离修正值 |
| getFluidMotionScale(fluidType0: FluidType) | double | 获取流体运动比例 |
| getItem() | ItemStack | 获取物品堆 |
| getLevel() | Level | 获取所在世界 |
| getMotionX() | double | 获取X轴运动速度 |
| getMotionY() | double | 获取Y轴运动速度 |
| getMotionZ() | double | 获取Z轴运动速度 |
| getName() | Component | 获取名称 |
| getNbt() | CompoundTag | 获取NBT数据 |
| getParts() | PartEntity<any>[] | 获取实体部件 |
| getPassengers() | EntityArrayList | 获取乘坐的实体列表 |
| getPickedResult(hitResult0: HitResult) | ItemStack | 获取拾取结果 |
| getProfile() | GameProfile | 获取游戏配置文件 |
| getScriptType() | ScriptType | 获取脚本类型 |
| getServer() | MinecraftServer | 获取服务器实例 |
| getSoundFromFluidType(fluidType0: FluidType, soundAction1: SoundAction) | SoundEvent | 获取流体类型的声音 |
| getStepHeight() | float | 获取步高 |
| getTeamId() | string | 获取队伍ID |
| getType() | string | 获取实体类型 |
| hasCustomOutlineRendering(player0: Player) | boolean | 检查是否有自定义轮廓渲染 |
| isAmbientCreature() | boolean | 检查是否为环境生物 |
| isAnimal() | boolean | 检查是否为动物 |
| isEyeInFluidType(fluidType0: FluidType) | boolean | 检查视线是否在指定流体类型中 |
| isFrame() | boolean | 检查是否为物品展示框 |
| isInFluidType(biPredicate0: BiPredicate<FluidType, double>) | boolean | 检查是否在流体类型中 |
| isInFluidType(fluidType0: FluidType) | boolean | 检查是否在指定流体类型中 |
| isInFluidType(fluidState0: FluidState) | boolean | 检查是否在流体状态中 |
| isLiving() | boolean | 检查是否为活体 |
| isMonster() | boolean | 检查是否为怪物 |
| isMultipartEntity() | boolean | 检查是否为多部分实体 |
| isOnScoreboardTeam(teamId: string) | boolean | 检查是否在指定记分板队伍中 |
| isPeacefulCreature() | boolean | 检查是否为和平生物 |
| isPlayer() | boolean | 检查是否为玩家 |
| isPushedByFluid(fluidType0: FluidType) | boolean | 检查是否被流体推动 |
| isWaterCreature() | boolean | 检查是否为水生生物 |
| mergeNbt(tag: CompoundTag) | Entity | 合并NBT数据 |
| playSound(id: SoundEvent, volume: float, pitch: float) | void | 播放声音 |
| playSound(id: SoundEvent) | void | 播放声音 |
| rayTrace(distance: double) | RayTraceResultJS | 射线追踪 |
| rayTrace(distance: double, fluids: boolean) | RayTraceResultJS | 射线追踪（可选择是否包含流体） |
| runCommand(command: string) | integer | 运行命令 |
| runCommandSilent(command: string) | integer | 静默运行命令 |
| self() | Entity | 获取自身实例 |
| serializeNBT() | CompoundTag | 序列化为NBT数据 |
| setMotionX(x: double) | void | 设置X轴运动速度 |
| setMotionY(y: double) | void | 设置Y轴运动速度 |
| setMotionZ(z: double) | void | 设置Z轴运动速度 |
| setNbt(nbt: CompoundTag) | void | 设置NBT数据 |
| setPosition(block: BlockContainerJS) | void | 设置位置 |
| setPosition(x: double, y: double, z: double) | void | 设置位置 |
| setPositionAndRotation(x: double, y: double, z: double, yaw: float, pitch: float) | void | 设置位置和旋转 |
| setRotation(yaw: float, pitch: float) | void | 设置旋转 |
| setStatusMessage(message: Component) | void | 设置状态消息 |
| setX(x: double) | void | 设置X坐标 |
| setY(y: double) | void | 设置Y坐标 |
| setZ(z: double) | void | 设置Z坐标 |
| shouldRiderSit() | boolean | 检查骑手是否应坐下 |
| shouldUpdateFluidWhileBoating(fluidState0: FluidState, boat1: Boat) | boolean | 检查划船时是否应更新流体 |
| spawn() | void | 生成实体 |
| teleportTo(dimension: ResourceLocation, x: double, y: double, z: double, yaw: float, pitch: float) | void | 传送到指定维度和位置 |
| tell(message: Component) | void | 发送消息给实体 |

## 使用注意事项
1. ProbeJS Legacy版本需要使用`$Entity_`形式引用类
2. ProbeJS 6版本需要使用[Internal.Entity_](file://d:\GAME\Minecraft\MC\.minecraft\versions\TEST1201\kubejs\probe\generated\internals\internal_4.d.ts#L8857-L8857)形式引用类
3. 禁止直接实例化对象或调用方法
4. 实际使用这些类时必须通过`Java.loadClass('net.minecraft.world.entity.Entity')`方式加载
5. 优先考虑使用KubeJS高级API而不是直接操作内部类

## 相关类
- [LivingEntity](#) - 活体实体类，继承自Entity
- [Player](#) - 玩家实体类，继承自LivingEntity
- [Mob](#) - 生物实体类，继承自LivingEntity
- [ItemEntity](#) - 物品实体类，继承自Entity

以上是基于.probe文件中信息整理的Entity类文档，包含了详细的属性和方法列表。Entity作为所有实体的基类，提供了实体的基本功能和属性。