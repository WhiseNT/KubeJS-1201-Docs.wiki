# KubeJS Global API 完整文档

## 1. BlockPos 类

**继承关系**: 继承自 `Vec3i`
**用途**: 表示三维世界中的方块坐标位置

### 构造函数
```typescript
constructor(arg0: Vec3i_)
constructor(arg0: number, arg1: number, arg2: number)
```

### 实例方法
```typescript
// 坐标操作
mutable(): Internal.BlockPos$MutableBlockPos
south(): this
above(): this
offset(arg0: number, arg1: number, arg2: number): this
getY(): number
toShortString(): string
notify(): void
compareTo(arg0: any): number
east(arg0: number): Vec3i
relative(arg0: Internal.Direction_): Vec3i
asLong(): number
multiply(arg0: number): Vec3i
closerThan(arg0: Vec3i_, arg1: number): boolean
below(arg0: number): Vec3i
west(): Vec3i
getCenter(): Vec3d
cross(arg0: Vec3i_): this
distToCenterSqr(arg0: number, arg1: number, arg2: number): number
north(): Vec3i
getClass(): typeof any
distToCenterSqr(arg0: Internal.Position_): number
getX(): number
south(arg0: number): Vec3i
east(): this
above(arg0: number): Vec3i
north(arg0: number): this
atY(arg0: number): this
west(arg0: number): Vec3i
distToLowCornerSqr(arg0: number, arg1: number, arg2: number): number
rotate(arg0: Internal.Rotation_): this
relative(arg0: Internal.Direction_, arg1: number): this
getZ(): number
immutable(): this
toString(): string
below(): Vec3i
notifyAll(): void
distManhattan(arg0: Vec3i_): number
get(arg0: Internal.Direction$Axis_): number
offset(arg0: Vec3i_): Vec3i
withinManhattan(arg0: BlockPos_, arg1: number, arg2: number, arg3: number): Internal.Iterable<BlockPos>
hashCode(): number
relative(arg0: Internal.Direction$Axis_, arg1: number): this
compareTo(arg0: Vec3i_): number
subtract(arg0: Vec3i_): this
equals(arg0: any): boolean
closerToCenterThan(arg0: Internal.Position_, arg1: number): boolean

// Getter 属性
get y(): number
get center(): Vec3d
get class(): typeof any
get x(): number
get z(): number
```

### 静态方法
```typescript
static offsetCodec(arg0: number): Internal.Codec<Vec3i>
static betweenClosed(arg0: number, arg1: number, arg2: number, arg3: number, arg4: number, arg5: number): Internal.Iterable<BlockPos>
static getY(arg0: number): number
static betweenClosedStream(arg0: BlockPos_, arg1: BlockPos_): Internal.Stream<BlockPos>
static "betweenClosedStream(net.minecraft.world.level.levelgen.structure.BoundingBox)"(arg0: Internal.BoundingBox_): Internal.Stream<BlockPos>
static offset(arg0: number, arg1: number, arg2: number, arg3: number): number
static spiralAround(arg0: BlockPos_, arg1: number, arg2: Internal.Direction_, arg3: Internal.Direction_): Internal.Iterable<Internal.BlockPos$MutableBlockPos>
static randomInCube(arg0: Internal.RandomSource_, arg1: number, arg2: BlockPos_, arg3: number): Internal.Iterable<BlockPos>
static breadthFirstTraversal(arg0: BlockPos_, arg1: number, arg2: number, arg3: Internal.BiConsumer_<BlockPos, Internal.Consumer<BlockPos>>, arg4: Internal.Predicate_<BlockPos>): number
static betweenClosed(arg0: BlockPos_, arg1: BlockPos_): Internal.Iterable<BlockPos>
static offset(arg0: number, arg1: Internal.Direction_): number
static containing(arg0: Internal.Position_): BlockPos
static findClosestMatch(arg0: BlockPos_, arg1: number, arg2: number, arg3: Internal.Predicate_<BlockPos>): Internal.Optional<BlockPos>
static getX(arg0: number): number
static getZ(arg0: number): number
static "betweenClosedStream(net.minecraft.world.phys.AABB)"(arg0: Internal.AABB_): Internal.Stream<BlockPos>
static betweenClosedStream(arg0: number, arg1: number, arg2: number, arg3: number, arg4: number, arg5: number): Internal.Stream<BlockPos>
static randomBetweenClosed(arg0: Internal.RandomSource_, arg1: number, arg2: number, arg3: number, arg4: number, arg5: number, arg6: number, arg7: number): Internal.Iterable<BlockPos>
static withinManhattanStream(arg0: BlockPos_, arg1: number, arg2: number, arg3: number): Internal.Stream<BlockPos>
static asLong(arg0: number, arg1: number, arg2: number): number
static getFlatIndex(arg0: number): number
static of(arg0: number): BlockPos
/**
 * @deprecated
 */
static squareOutSouthEast(arg0: BlockPos_): Internal.Stream<BlockPos>
static withinManhattan(arg0: BlockPos_, arg1: number, arg2: number, arg3: number): Internal.Iterable<BlockPos>
static containing(arg0: number, arg1: number, arg2: number): BlockPos
static betweenClosedStream(arg0: Internal.AABB_): Internal.Stream<BlockPos>
```

### 静态属性
```typescript
static readonly PACKED_Y_LENGTH: (12) & (number)
static readonly CODEC: Internal.Codec<BlockPos>
static readonly ZERO: (BlockPos) & (BlockPos)
```

### 类型定义
```typescript
type BlockPos_ = Vec3d_ | [number, number, number] | BlockPos
```

---

## 2. BlockStatePredicate 接口

**实现接口**: `Internal.ReplacementMatch`, `Internal.Predicate<Internal.BlockState>`
**用途**: 方块状态匹配和测试

### 方法
```typescript
fromString(s: string): this
asRuleTest(): Internal.RuleTest
ruleTestOf(o: any): Internal.RuleTest
getBlockIds(): Internal.Set<ResourceLocation>
not<T>(arg0: Internal.Predicate_<T>): Internal.Predicate<T>
check(targetStates: Internal.List_<Internal.OreConfiguration$TargetBlockState>): boolean
abstract test(arg0: Internal.BlockState_): boolean
getBlockStates(): Internal.Collection<Internal.BlockState>
getBlocks(): Internal.Collection<Internal.Block>
isEqual<T>(arg0: any): Internal.Predicate<T>
testBlock(block: Internal.Block_): boolean
of(o: BlockStatePredicate_): this
test(arg0: any): boolean
and(arg0: Internal.Predicate_<Internal.BlockState>): Internal.Predicate<Internal.BlockState>
abstract "test(net.minecraft.world.level.block.state.BlockState)"(arg0: Internal.BlockState_): boolean
or(arg0: Internal.Predicate_<Internal.BlockState>): Internal.Predicate<Internal.BlockState>
negate(): Internal.Predicate<Internal.BlockState>
"test(java.lang.Object)"(arg0: any): boolean
```

### Getter 属性
```typescript
get blockIds(): Internal.Set<ResourceLocation>
get blockStates(): Internal.Collection<Internal.BlockState>
get blocks(): Internal.Collection<Internal.Block>
```

### 常量
```typescript
readonly AIR_ID: (ResourceLocation) & (ResourceLocation)
```

### 类型定义
```typescript
type BlockStatePredicate_ = RegExp | "-" | `#${Special.BlockTag}` | BlockStatePredicate_[] | Internal.Block_ | Internal.BlockState_ | "*" | BlockStatePredicate | {not?: BlockStatePredicate_, or?: BlockStatePredicate_}
```

### 实例声明
```typescript
declare const BlockStatePredicate: BlockStatePredicate
```

---

## 3. Block 类

**注释**: Various block related helper functions
**用途**: 方块相关的辅助功能

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static id(id: ResourceLocation_): Internal.BlockIDPredicate
static entity(id: ResourceLocation_): Internal.BlockEntityPredicate
/**
 * Gets a blocks id from the Block
 */
static getId(block: Internal.Block_): ResourceLocation
/**
 * Get a map of direction name to Direction. Functionally identical to Direction.ALL
 */
static getFacing(): Internal.Map<string, Internal.Direction>
static id(id: ResourceLocation_, properties: Internal.Map_<string, any>): Internal.BlockIDPredicate
/**
 * Gets a list of all blocks with tags
 */
static getTaggedIds(tag: ResourceLocation_): Internal.List<ResourceLocation>
/**
 * Gets a Block from a block id
 */
static getBlock(id: ResourceLocation_): Internal.Block
static custom(predicate: Internal.BlockPredicate_): Internal.BlockPredicate
/**
 * Gets a list of the classname of all registered blocks
 */
static getTypeList(): Internal.List<string>
```

### Getter 属性
```typescript
get class(): typeof any
/**
 * Get a map of direction name to Direction. Functionally identical to Direction.ALL
 */
get facing(): Internal.Map<string, Internal.Direction>
/**
 * Gets a list of the classname of all registered blocks
 */
get typeList(): Internal.List<string>
```

### 类型定义
```typescript
type Block_ = Block
```

---

## 4. Vec3d 类

**实现接口**: `Internal.Position`
**用途**: 三维双精度浮点向量

### 构造函数
```typescript
constructor(arg0: number, arg1: number, arg2: number)
constructor(arg0: Vec3f_)
```

### 实例方法
```typescript
lengthSqr(): number
distanceToSqr(arg0: Vec3d_): number
notify(): void
yRot(arg0: number): this
z(): number
xRot(arg0: number): this
x(): number
align(arg0: Internal.EnumSet_<Internal.Direction$Axis>): this
closerThan(arg0: Internal.Position_, arg1: number): boolean
subtract(arg0: Vec3d_): this
scale(arg0: number): this
reverse(): this
wait(): void
length(): number
distanceToSqr(arg0: number, arg1: number, arg2: number): number
subtract(arg0: number, arg1: number, arg2: number): this
zRot(arg0: number): this
horizontalDistance(): number
normalize(): this
get(arg0: Internal.Direction$Axis_): number
lerp(arg0: Vec3d_, arg1: number): this
getClass(): typeof any
relative(arg0: Internal.Direction_, arg1: number): this
add(arg0: number, arg1: number, arg2: number): this
cross(arg0: Vec3d_): this
add(arg0: Vec3d_): this
"with"(arg0: Internal.Direction$Axis_, arg1: number): this
horizontalDistanceSqr(): number
dot(arg0: Vec3d_): number
multiply(arg0: number, arg1: number, arg2: number): this
y(): number
vectorTo(arg0: Vec3d_): this
offsetRandom(arg0: Internal.RandomSource_, arg1: number): this
toString(): string
notifyAll(): void
multiply(arg0: Vec3d_): this
distanceTo(arg0: Vec3d_): number
hashCode(): number
toVector3f(): Vec3f
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static atLowerCornerWithOffset(arg0: Vec3i_, arg1: number, arg2: number, arg3: number): Vec3d
static upFromBottomCenterOf(arg0: Vec3i_, arg1: number): Vec3d
static directionFromRotation(arg0: Internal.Vec2_): Vec3d
static atCenterOf(arg0: Vec3i_): Vec3d
static atBottomCenterOf(arg0: Vec3i_): Vec3d
static atLowerCornerOf(arg0: Vec3i_): Vec3d
static fromRGB24(arg0: number): Vec3d
static directionFromRotation(arg0: number, arg1: number): Vec3d
```

### Getter 属性
```typescript
get class(): typeof any
readonly z: number
readonly x: number
readonly y: number
```

### 静态属性
```typescript
static readonly ZERO: (Vec3d) & (Vec3d)
static readonly CODEC: Internal.Codec<Vec3d>
```

### 类型定义
```typescript
type Vec3d_ = [number, number, number] | Vec3d
```

---

## 5. KMath 类

**用途**: 数学计算工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
notify(): void
wait(arg0: number, arg1: number): void
toString(): string
notifyAll(): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static block(x: number, y: number, z: number): BlockPos
static deg(value: number): number
static v3d(x: number, y: number, z: number): Internal.Vector3d
static ceil(value: number): number
static map(value: number, min0: number, max0: number, min1: number, max1: number): number
static clamp(value: number, min: number, max: number): number
static v4f(x: number, y: number, z: number, w: number): Vec4f
static rad(value: number): number
static degreesDifference(current: number, target: number): number
static floor(value: number): number
static lerp(value: number, min: number, max: number): number
static v3f(x: number, y: number, z: number): Vec3f
static rotateIfNecessary(current: number, target: number, max: number): number
static m4f(): Matrix4f
static v3(x: number, y: number, z: number): Vec3d
static quaternion(x: number, y: number, z: number, w: number): Quaternionf
static wrapDegrees(d: number): number
static m3f(): Matrix3f
static clampedLerp(value: number, min: number, max: number): number
static approachDegrees(current: number, target: number, speed: number): number
static approach(current: number, target: number, speed: number): number
static isPowerOfTwo(value: number): boolean
```

### Getter 属性
```typescript
get class(): typeof any
```

### 静态常量
```typescript
static readonly PI: (3.141592653589793) & (number)
static readonly RADIANS_TO_DEGREES: (57.29577951308232) & (number)
static readonly DEGREES_TO_RADIANS: (0.017453292519943295) & (number)
static readonly E: (2.718281828459045) & (number)
```

### 类型定义
```typescript
type KMath_ = KMath
```

---

## 6. RotationAxis 类

**继承关系**: 继承自 `Internal.Enum<RotationAxis>`
**用途**: 旋转轴枚举和操作

### 实例方法
```typescript
deg(f: number): Quaternionf
static valueOf<T extends Internal.Enum<T>>(arg0: T, arg1: string): T
getClass(): typeof any
toString(): string
notifyAll(): void
static valueOf(name: string): RotationAxis
notify(): void
wait(arg0: number, arg1: number): void
compareTo(arg0: any): number
name(): string
static values(): RotationAxis[]
hashCode(): number
rad(f: number): Quaternionf
getDeclaringClass(): typeof RotationAxis
ordinal(): number
wait(): void
"compareTo(dev.latvian.mods.kubejs.util.RotationAxis)"(arg0: RotationAxis_): number
wait(arg0: number): void
compareTo(arg0: RotationAxis_): number
"compareTo(java.lang.Object)"(arg0: any): number
equals(arg0: any): boolean
describeConstable(): Internal.Optional<Internal.Enum$EnumDesc<RotationAxis>>
```

### Getter 属性
```typescript
get class(): typeof any
get declaringClass(): typeof RotationAxis
readonly vec: Vec3f
```

### 静态枚举值
```typescript
static readonly XN: (RotationAxis) & (RotationAxis)
static readonly ZP: (RotationAxis) & (RotationAxis)
static readonly YN: (RotationAxis) & (RotationAxis)
static readonly XP: (RotationAxis) & (RotationAxis)
static readonly YP: (RotationAxis) & (RotationAxis)
static readonly ZN: (RotationAxis) & (RotationAxis)
```

### 类型定义
```typescript
type RotationAxis_ = "yp" | "xp" | "yn" | "xn" | "zp" | RotationAxis | "zn"
```

---

## 7. ResourceLocation 类

**实现接口**: `Internal.SpecialEquality`, `Internal.Comparable<ResourceLocation>`
**用途**: Minecraft 资源定位符（如 `minecraft:stone`）

### 构造函数
```typescript
constructor(arg0: string, arg1: string)
constructor(arg0: string)
```

### 实例方法
```typescript
static isValidNamespace(arg0: string): boolean
getClass(): typeof any
compareTo(arg0: ResourceLocation_): number
toLanguageKey(arg0: string): string
static checkSpecialEquality(o: any, o1: any, shallow: boolean): boolean
static validNamespaceChar(arg0: string): boolean
static read(arg0: string): Internal.DataResult<ResourceLocation>
toShortLanguageKey(): string
static isValidPath(arg0: string): boolean
notify(): void
wait(arg0: number, arg1: number): void
compareTo(arg0: any): number
static tryBuild(arg0: string, arg1: string): ResourceLocation
"withPath(java.lang.String)"(arg0: string): this
static isAllowedInResourceLocation(arg0: string): boolean
static tryParse(arg0: string): ResourceLocation
withPath(arg0: string): this
static validPathChar(arg0: string): boolean
toLanguageKey(arg0: string, arg1: string): string
toDebugFileName(): string
getPath(): string
getNamespace(): string
static of(arg0: string, arg1: string): ResourceLocation
compareNamespaced(arg0: ResourceLocation_): number
"compareTo(net.minecraft.resources.ResourceLocation)"(arg0: ResourceLocation_): number
toString(): string
withSuffix(arg0: string): this
notifyAll(): void
specialEquals(o: any, shallow: boolean): boolean
static read(arg0: Internal.StringReader_): ResourceLocation
toLanguageKey(): string
static isValidResourceLocation(arg0: string): boolean
"withPath(java.util.function.UnaryOperator)"(arg0: Internal.UnaryOperator_<string>): this
static "read(com.mojang.brigadier.StringReader)"(arg0: Internal.StringReader_): ResourceLocation
hashCode(): number
static "read(java.lang.String)"(arg0: string): Internal.DataResult<ResourceLocation>
wait(): void
withPath(arg0: Internal.UnaryOperator_<string>): this
wait(arg0: number): void
withPrefix(arg0: string): this
"compareTo(java.lang.Object)"(arg0: any): number
equals(arg0: any): boolean
```

### Getter 属性
```typescript
get class(): typeof any
get path(): string
get namespace(): string
```

### 静态属性
```typescript
static readonly REALMS_NAMESPACE: ("realms") & (string)
static readonly CODEC: Internal.Codec<ResourceLocation>
static readonly NAMESPACE_SEPARATOR: (":") & (string)
static readonly DEFAULT_NAMESPACE: ("minecraft") & (string)
```

### 类型定义
```typescript
type ResourceLocation_ = string | ResourceLocation | Special.CustomStat
```

---

## 8. Items 类

**用途**: 物品注册和管理工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static registerBlock(arg0: Internal.Block_, ...arg1: Internal.Block_[]): Internal.Item
static "registerItem(net.minecraft.resources.ResourceKey,net.minecraft.world.item.Item)"(arg0: Internal.ResourceKey_<Internal.Item>, arg1: Internal.Item_): Internal.Item
static "registerItem(net.minecraft.resources.ResourceLocation,net.minecraft.world.item.Item)"(arg0: ResourceLocation_, arg1: Internal.Item_): Internal.Item
static registerBlock(arg0: Internal.Block_): Internal.Item
static "registerBlock(net.minecraft.world.level.block.Block,net.minecraft.world.item.Item)"(arg0: Internal.Block_, arg1: Internal.Item_): Internal.Item
static "registerBlock(net.minecraft.world.item.BlockItem)"(arg0: Internal.BlockItem_): Internal.Item
static registerItem(arg0: Internal.ResourceKey_<Internal.Item>, arg1: Internal.Item_): Internal.Item
static "registerBlock(net.minecraft.world.level.block.Block)"(arg0: Internal.Block_): Internal.Item
static registerItem(arg0: ResourceLocation_, arg1: Internal.Item_): Internal.Item
static "registerItem(java.lang.String,net.minecraft.world.item.Item)"(arg0: string, arg1: Internal.Item_): Internal.Item
static registerBlock(arg0: Internal.Block_, arg1: Internal.Item_): Internal.Item
static registerItem(arg0: string, arg1: Internal.Item_): Internal.Item
static registerBlock(arg0: Internal.BlockItem_): Internal.Item
static "registerBlock(net.minecraft.world.level.block.Block,net.minecraft.world.level.block.Block[])"(arg0: Internal.Block_, ...arg1: Internal.Block_[]): Internal.Item
```

### Getter 属性
```typescript
get class(): typeof any
```

### 静态物品常量（部分示例）
```typescript
static POWERED_RAIL: (Internal.BlockItem) & (Internal.Item)
static GUARDIAN_SPAWN_EGG: (Internal.SpawnEggItem) & (Internal.Item)
static QUARTZ: (Internal.Item) & (Internal.Item)
static TUBE_CORAL: (Internal.BlockItem) & (Internal.Item)
// ... 数百个原版物品常量
static ZOMBIE_HORSE_SPAWN_EGG: (Internal.SpawnEggItem) & (Internal.Item)
```

### 类型定义
```typescript
type Items_ = Items
```

---

## 9. NBTIO 接口

**用途**: NBT 数据的读写操作

### 方法
```typescript
write(path: Internal.Path_, nbt: Internal.CompoundTag_): void
read(path: Internal.Path_): Internal.CompoundTag
```

### 类型定义
```typescript
type NBTIO_ = NBTIO
```

### 实例声明
```typescript
declare const NBTIO: NBTIO
```

---

## 10. SoundType 类

**用途**: 方块声音类型定义

### 构造函数
```typescript
constructor(arg0: number, arg1: number, arg2: Internal.SoundEvent_, arg3: Internal.SoundEvent_, arg4: Internal.SoundEvent_, arg5: Internal.SoundEvent_, arg6: Internal.SoundEvent_)
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
getHitSound(): Internal.SoundEvent
getStepSound(): Internal.SoundEvent
notify(): void
wait(arg0: number, arg1: number): void
getFallSound(): Internal.SoundEvent
getPlaceSound(): Internal.SoundEvent
getVolume(): number
hashCode(): number
getPitch(): number
wait(): void
wait(arg0: number): void
getBreakSound(): Internal.SoundEvent
equals(arg0: any): boolean
```

### Getter 属性
```typescript
get class(): typeof any
get hitSound(): Internal.SoundEvent
get stepSound(): Internal.SoundEvent
get fallSound(): Internal.SoundEvent
get placeSound(): Internal.SoundEvent
get volume(): number
get pitch(): number
get breakSound(): Internal.SoundEvent
```

### 静态声音类型常量
```typescript
static readonly EMPTY: (SoundType) & (SoundType)
static readonly SAND: (SoundType) & (SoundType)
static readonly DECORATED_POT: (SoundType) & (SoundType)
static readonly TUFF: (SoundType) & (SoundType)
static readonly GRAVEL: (SoundType) & (SoundType)
static readonly SHROOMLIGHT: (SoundType) & (SoundType)
static readonly MOSS: (SoundType) & (SoundType)
readonly pitch: number
static readonly GRASS: (SoundType) & (SoundType)
static readonly SOUL_SOIL: (SoundType) & (SoundType)
static readonly WEEPING_VINES: (SoundType) & (SoundType)
static readonly ANCIENT_DEBRIS: (SoundType) & (SoundType)
static readonly SCULK_SENSOR: (SoundType) & (SoundType)
static readonly POINTED_DRIPSTONE: (SoundType) & (SoundType)
static readonly ROOTED_DIRT: (SoundType) & (SoundType)
static readonly FROGSPAWN: (SoundType) & (SoundType)
static readonly NETHER_ORE: (SoundType) & (SoundType)
static readonly COPPER: (SoundType) & (SoundType)
static readonly LANTERN: (SoundType) & (SoundType)
static readonly BONE_BLOCK: (SoundType) & (SoundType)
static readonly FROGLIGHT: (SoundType) & (SoundType)
static readonly SNOW: (SoundType) & (SoundType)
static readonly SCULK_VEIN: (SoundType) & (SoundType)
static readonly CHERRY_WOOD: (SoundType) & (SoundType)
static readonly POLISHED_DEEPSLATE: (SoundType) & (SoundType)
static readonly NYLIUM: (SoundType) & (SoundType)
static readonly DEEPSLATE: (SoundType) & (SoundType)
static readonly SPORE_BLOSSOM: (SoundType) & (SoundType)
static readonly BASALT: (SoundType) & (SoundType)
static readonly CHERRY_WOOD_HANGING_SIGN: (SoundType) & (SoundType)
static readonly SMALL_AMETHYST_BUD: (SoundType) & (SoundType)
static readonly CANDLE: (SoundType) & (SoundType)
static readonly FLOWERING_AZALEA: (SoundType) & (SoundType)
static readonly ANVIL: (SoundType) & (SoundType)
static readonly SCAFFOLDING: (SoundType) & (SoundType)
static readonly DEEPSLATE_BRICKS: (SoundType) & (SoundType)
static readonly CORAL_BLOCK: (SoundType) & (SoundType)
static readonly BAMBOO_SAPLING: (SoundType) & (SoundType)
static readonly LILY_PAD: (SoundType) & (SoundType)
static readonly MOSS_CARPET: (SoundType) & (SoundType)
static readonly LADDER: (SoundType) & (SoundType)
static readonly LARGE_AMETHYST_BUD: (SoundType) & (SoundType)
static readonly GLOW_LICHEN: (SoundType) & (SoundType)
static readonly CROP: (SoundType) & (SoundType)
static readonly PINK_PETALS: (SoundType) & (SoundType)
static readonly AZALEA_LEAVES: (SoundType) & (SoundType)
static readonly POWDER_SNOW: (SoundType) & (SoundType)
static readonly METAL: (SoundType) & (SoundType)
static readonly HONEY_BLOCK: (SoundType) & (SoundType)
static readonly NETHER_BRICKS: (SoundType) & (SoundType)
static readonly SUSPICIOUS_SAND: (SoundType) & (SoundType)
static readonly GILDED_BLACKSTONE: (SoundType) & (SoundType)
static readonly HARD_CROP: (SoundType) & (SoundType)
static readonly SCULK_CATALYST: (SoundType) & (SoundType)
static readonly DEEPSLATE_TILES: (SoundType) & (SoundType)
static readonly PACKED_MUD: (SoundType) & (SoundType)
static readonly SCULK: (SoundType) & (SoundType)
static readonly VINE: (SoundType) & (SoundType)
static readonly BAMBOO: (SoundType) & (SoundType)
static readonly GLASS: (SoundType) & (SoundType)
static readonly DRIPSTONE_BLOCK: (SoundType) & (SoundType)
static readonly CHERRY_SAPLING: (SoundType) & (SoundType)
static readonly CALCITE: (SoundType) & (SoundType)
static readonly MUD_BRICKS: (SoundType) & (SoundType)
static readonly STEM: (SoundType) & (SoundType)
static readonly BAMBOO_WOOD: (SoundType) & (SoundType)
static readonly SOUL_SAND: (SoundType) & (SoundType)
static readonly MUD: (SoundType) & (SoundType)
static readonly BIG_DRIPLEAF: (SoundType) & (SoundType)
static readonly BAMBOO_WOOD_HANGING_SIGN: (SoundType) & (SoundType)
static readonly TWISTING_VINES: (SoundType) & (SoundType)
static readonly NETHERRACK: (SoundType) & (SoundType)
static readonly AMETHYST_CLUSTER: (SoundType) & (SoundType)
static readonly SLIME_BLOCK: (SoundType) & (SoundType)
static readonly SCULK_SHRIEKER: (SoundType) & (SoundType)
static readonly CHAIN: (SoundType) & (SoundType)
static readonly WOOD: (SoundType) & (SoundType)
static readonly AZALEA: (SoundType) & (SoundType)
static readonly MANGROVE_ROOTS: (SoundType) & (SoundType)
static readonly CHISELED_BOOKSHELF: (SoundType) & (SoundType)
static readonly NETHER_GOLD_ORE: (SoundType) & (SoundType)
static readonly CHERRY_LEAVES: (SoundType) & (SoundType)
static readonly AMETHYST: (SoundType) & (SoundType)
static readonly DECORATED_POT_CRACKED: (SoundType) & (SoundType)
static readonly CAVE_VINES: (SoundType) & (SoundType)
static readonly SUSPICIOUS_GRAVEL: (SoundType) & (SoundType)
static readonly LODESTONE: (SoundType) & (SoundType)
readonly volume: number
static readonly FUNGUS: (SoundType) & (SoundType)
static readonly SMALL_DRIPLEAF: (SoundType) & (SoundType)
static readonly HANGING_ROOTS: (SoundType) & (SoundType)
static readonly SWEET_BERRY_BUSH: (SoundType) & (SoundType)
static readonly NETHER_WOOD: (SoundType) & (SoundType)
static readonly NETHER_WART: (SoundType) & (SoundType)
static readonly STONE: (SoundType) & (SoundType)
static readonly NETHER_WOOD_HANGING_SIGN: (SoundType) & (SoundType)
static readonly HANGING_SIGN: (SoundType) & (SoundType)
static readonly WET_GRASS: (SoundType) & (SoundType)
static readonly NETHERITE_BLOCK: (SoundType) & (SoundType)
static readonly MEDIUM_AMETHYST_BUD: (SoundType) & (SoundType)
static readonly MUDDY_MANGROVE_ROOTS: (SoundType) & (SoundType)
static readonly WOOL: (SoundType) & (SoundType)
static readonly ROOTS: (SoundType) & (SoundType)
static readonly WART_BLOCK: (SoundType) & (SoundType)
static readonly NETHER_SPROUTS: (SoundType) & (SoundType)
```

### 类型定义
```typescript
type SoundType_ = SoundType
```

---

## 11. Stats 类

**用途**: 游戏统计信息常量

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
hashCode(): number
toString(): string
wait(): void
notifyAll(): void
wait(arg0: number): void
equals(arg0: any): boolean
notify(): void
wait(arg0: number, arg1: number): void
```

### Getter 属性
```typescript
get class(): typeof any
```

### 静态统计常量
```typescript
static readonly SWIM_ONE_CM: (ResourceLocation) & (ResourceLocation)
static readonly FLY_ONE_CM: (ResourceLocation) & (ResourceLocation)
static readonly CLEAN_SHULKER_BOX: (ResourceLocation) & (ResourceLocation)
static readonly TOTAL_WORLD_TIME: (ResourceLocation) & (ResourceLocation)
static readonly TUNE_NOTEBLOCK: (ResourceLocation) & (ResourceLocation)
static readonly DAMAGE_RESISTED: (ResourceLocation) & (ResourceLocation)
static readonly ITEM_DROPPED: Internal.StatType<Internal.Item>
static readonly PLAYER_KILLS: (ResourceLocation) & (ResourceLocation)
static readonly INTERACT_WITH_BREWINGSTAND: (ResourceLocation) & (ResourceLocation)
static readonly INTERACT_WITH_CAMPFIRE: (ResourceLocation) & (ResourceLocation)
static readonly INSPECT_DISPENSER: (ResourceLocation) & (ResourceLocation)
static readonly INTERACT_WITH_FURNACE: (ResourceLocation) & (ResourceLocation)
static readonly OPEN_ENDERCHEST: (ResourceLocation) & (ResourceLocation)
static readonly ANIMALS_BRED: (ResourceLocation) & (ResourceLocation)
static readonly POT_FLOWER: (ResourceLocation) & (ResourceLocation)
static readonly INTERACT_WITH_STONECUTTER: (ResourceLocation) & (ResourceLocation)
static readonly ITEM_PICKED_UP: Internal.StatType<Internal.Item>
static readonly FALL_ONE_CM: (ResourceLocation) & (ResourceLocation)
static readonly DAMAGE_ABSORBED: (ResourceLocation) & (ResourceLocation)
static readonly FISH_CAUGHT: (ResourceLocation) & (ResourceLocation)
static readonly INTERACT_WITH_ANVIL: (ResourceLocation) & (ResourceLocation)
static readonly BOAT_ONE_CM: (ResourceLocation) & (ResourceLocation)
static readonly PLAY_RECORD: (ResourceLocation) & (ResourceLocation)
static readonly DAMAGE_DEALT_RESISTED: (ResourceLocation) & (ResourceLocation)
static readonly RAID_WIN: (ResourceLocation) & (ResourceLocation)
static readonly DAMAGE_DEALT: (ResourceLocation) & (ResourceLocation)

## 12. Duration 类

**实现接口**: `Internal.TemporalAmount`, `Internal.Comparable<Duration>`, `Internal.Serializable`
**用途**: 时间持续时间处理

### 实例方法
```typescript
"dividedBy(java.time.Duration)"(arg0: Duration_): number
static parse(arg0: Internal.CharSequence_): Duration
notify(): void
compareTo(arg0: any): number
minusHours(arg0: number): this
plusMillis(arg0: number): this
toNanosPart(): number
getUnits(): Internal.List<Internal.TemporalUnit>
multipliedBy(arg0: number): this
dividedBy(arg0: number): this
get(arg0: Internal.TemporalUnit_): number
minusNanos(arg0: number): this
static ofSeconds(arg0: number): Duration
minus(arg0: Duration_): this
isNegative(): boolean
static ofMinutes(arg0: number): Duration
static ofNanos(arg0: number): Duration
toDays(): number
toHoursPart(): number
minusDays(arg0: number): this
toSecondsPart(): number
static ofMillis(arg0: number): Duration
wait(): void
plusNanos(arg0: number): this
"compareTo(java.lang.Object)"(arg0: any): number
minusSeconds(arg0: number): this
toMinutes(): number
plus(arg0: number, arg1: Internal.TemporalUnit_): this
getClass(): typeof any
toMillis(): number
toHours(): number
getSeconds(): number
static ofSeconds(arg0: number, arg1: number): Duration
toMinutesPart(): number
isZero(): boolean
wait(arg0: number, arg1: number): void
static of(arg0: number, arg1: Internal.TemporalUnit_): Duration
withSeconds(arg0: number): this
static between(arg0: Internal.Temporal_, arg1: Internal.Temporal_): Duration
plusSeconds(arg0: number): this
plusMinutes(arg0: number): this
toNanos(): number
negated(): this
static ofDays(arg0: number): Duration
addTo(arg0: Internal.Temporal_): Internal.Temporal
compareTo(arg0: Duration_): number
toString(): string
minus(arg0: number, arg1: Internal.TemporalUnit_): this
plus(arg0: Duration_): this
notifyAll(): void
toDaysPart(): number
"compareTo(java.time.Duration)"(arg0: Duration_): number
plusDays(arg0: number): this
static from(arg0: Internal.TemporalAmount_): Duration
getNano(): number
truncatedTo(arg0: Internal.TemporalUnit_): this
plusHours(arg0: number): this
subtractFrom(arg0: Internal.Temporal_): Internal.Temporal
hashCode(): number
minusMillis(arg0: number): this
wait(arg0: number): void
dividedBy(arg0: Duration_): number
equals(arg0: any): boolean
abs(): this
minusMinutes(arg0: number): this
static ofHours(arg0: number): Duration
withNanos(arg0: number): this
"dividedBy(long)"(arg0: number): this
toSeconds(): number
toMillisPart(): number
```

### Getter 属性
```typescript
get units(): Internal.List<Internal.TemporalUnit>
get negative(): boolean
get class(): typeof any
get seconds(): number
get zero(): boolean
get nano(): number
```

### 静态属性
```typescript
static readonly ZERO: (Duration) & (Duration)
```

### 类型定义
```typescript
type Duration_ = Duration
```

---

## 13. OutputItem 类

**实现接口**: `Internal.OutputReplacement`
**用途**: 配方输出项

### 实例方法
```typescript
getClass(): typeof any
getCount(): number
withRolls(rolls: Internal.IntProvider_): this
static of(from: any): OutputItem
isEmpty(): boolean
notify(): void
withCount(count: number): this
wait(arg0: number, arg1: number): void
weakNBT(): InputItem
strongNBT(): InputItem
replaceOutput(recipe: Internal.RecipeJS_, match: Internal.ReplacementMatch_, original: Internal.OutputReplacement_): any
withChance(chance: number): this
withRolls(min: number, max: number): this
getNbt(): Internal.CompoundTag
toString(): string
transform(transformer: Internal.OutputReplacementTransformer_): Internal.OutputReplacementTransformer$Replacement
notifyAll(): void
getChance(): number
static of(item: Internal.ItemStack_, chance: number): OutputItem
hashCode(): number
wait(): void
wait(arg0: number): void
hasChance(): boolean
equals(arg0: any): boolean
/**
 * @deprecated
 */
ignoreNBT(): InputItem
```

### Getter 属性
```typescript
get class(): typeof any
get count(): number
get empty(): boolean
get nbt(): Internal.CompoundTag
get chance(): number
```

### 静态属性
```typescript
static readonly EMPTY: (OutputItem) & (OutputItem)
```

### 字段
```typescript
readonly item: Internal.ItemStack
readonly rolls: Internal.IntProvider
readonly chance: number
```

### 类型定义
```typescript
type OutputItem_ = Internal.ItemStack_ | OutputItem
```

---

## 14. Fluid 类

**用途**: 流体操作工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
static of(o: Internal.FluidStackJS_): Internal.FluidStackJS
getClass(): typeof any
static getEmpty(): Internal.FluidStackJS
static getType(id: ResourceLocation_): Internal.Fluid
static of(o: Internal.FluidStackJS_, nbt: Internal.CompoundTag_): Internal.FluidStackJS
toString(): string
static of(o: Internal.FluidStackJS_, amount: number, nbt: Internal.CompoundTag_): Internal.FluidStackJS
static "of(dev.latvian.mods.kubejs.fluid.FluidStackJS,net.minecraft.nbt.CompoundTag)"(o: Internal.FluidStackJS_, nbt: Internal.CompoundTag_): Internal.FluidStackJS
notifyAll(): void
static of(o: Internal.FluidStackJS_, amount: number): Internal.FluidStackJS
static lava(amount: number): Internal.FluidStackJS
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
static lava(): Internal.FluidStackJS
static getTypes(): Internal.List<string>
static "of(dev.latvian.mods.kubejs.fluid.FluidStackJS,int)"(o: Internal.FluidStackJS_, amount: number): Internal.FluidStackJS
wait(): void
static getId(fluid: Internal.Fluid_): ResourceLocation
wait(arg0: number): void
static water(amount: number): Internal.FluidStackJS
static exists(id: ResourceLocation_): boolean
equals(arg0: any): boolean
static water(): Internal.FluidStackJS
```

### Getter 属性
```typescript
get class(): typeof any
get empty(): Internal.FluidStackJS
get types(): Internal.List<string>
```

### 静态常量
```typescript
static readonly LAVA_ID: (ResourceLocation) & (ResourceLocation)
static readonly WATER_ID: (ResourceLocation) & (ResourceLocation)
```

### 类型定义
```typescript
type Fluid_ = Fluid
```

---

## 15. InputItem 类

**实现接口**: `Internal.InputReplacement`, `Internal.IngredientSupplierKJS`, `Internal.JsonSerializable`
**用途**: 配方输入项

### 实例方法
```typescript
replaceInput(recipe: Internal.RecipeJS_, match: Internal.ReplacementMatch_, original: Internal.InputReplacement_): any
getClass(): typeof any
toString(): string
notifyAll(): void
isEmpty(): boolean
notify(): void
withCount(count: number): this
toJson(): Internal.JsonElement
wait(arg0: number, arg1: number): void
static of(o: InputItem_): InputItem
static of(ingredient: Internal.Ingredient_, count: number): InputItem
validForMatching(): boolean
toJson(alwaysNett: boolean): Internal.JsonElement
hashCode(): number
unwrap(): Internal.List<InputItem>
wait(): void
wait(arg0: number): void
transform(transformer: Internal.InputReplacementTransformer_): Internal.InputReplacementTransformer$Replacement
equals(arg0: any): boolean
kjs$asIngredient(): Internal.Ingredient
```

### Getter 属性
```typescript
get class(): typeof any
get empty(): boolean
```

### 字段
```typescript
readonly ingredient: Internal.Ingredient
readonly count: number
```

### 静态属性
```typescript
static readonly EMPTY: (InputItem) & (InputItem)
static readonly PARSE_CACHE: ({}) & (Internal.Map<string, InputItem>)
```

### 类型定义
```typescript
type InputItem_ = Internal.Ingredient_ | InputItem
```

---

## 16. DamageSource 类

**用途**: 伤害来源表示

### 构造函数
```typescript
constructor(arg0: Internal.Holder_<Internal.DamageType>)
constructor(arg0: Internal.Holder_<Internal.DamageType>, arg1: Internal.Entity_, arg2: Internal.Entity_)
constructor(arg0: Internal.Holder_<Internal.DamageType>, arg1: Internal.Entity_)
constructor(arg0: Internal.Holder_<Internal.DamageType>, arg1: Vec3d_)
constructor(arg0: Internal.Holder_<Internal.DamageType>, arg1: Internal.Entity_, arg2: Internal.Entity_, arg3: Vec3d_)
```

### 实例方法
```typescript
getClass(): typeof any
getSourcePosition(): Vec3d
scalesWithDifficulty(): boolean
typeHolder(): Internal.Holder<Internal.DamageType>
"is(net.minecraft.tags.TagKey)"(arg0: Internal.TagKey_<Internal.DamageType>): boolean
notify(): void
getLocalizedDeathMessage(arg0: Internal.LivingEntity_): Internal.Component
wait(arg0: number, arg1: number): void
is(arg0: Internal.TagKey_<Internal.DamageType>): boolean
type(): Internal.DamageType
"is(net.minecraft.resources.ResourceKey)"(arg0: Internal.ResourceKey_<Internal.DamageType>): boolean
getType(): string
getActual(): Internal.Entity
getPlayer(): Internal.Player
toString(): string
isIndirect(): boolean
getImmediate(): Internal.Entity
notifyAll(): void
getFoodExhaustion(): number
sourcePositionRaw(): Vec3d
is(arg0: Internal.ResourceKey_<Internal.DamageType>): boolean
hashCode(): number
isCreativePlayer(): boolean
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### Getter 属性
```typescript
get class(): typeof any
get sourcePosition(): Vec3d
get type(): string
get actual(): Internal.Entity
get player(): Internal.Player
get indirect(): boolean
get immediate(): Internal.Entity
get foodExhaustion(): number
get creativePlayer(): boolean
```

### 类型定义
```typescript
type DamageSource_ = DamageSource
```

---

## 17. Color 接口

**用途**: 颜色处理和常量

### 方法
```typescript
of(o: any): Internal.Color
rgba(r: number, g: number, b: number, a: number): Internal.Color
createMapped(o: any, ...names: string[]): Internal.Color
```

### 颜色常量
```typescript
readonly DARK_PURPLE: (Internal.ChatFormatting) & (Internal.Color)
readonly YELLOW: (Internal.ChatFormatting) & (Internal.Color)
readonly CYAN_DYE: (Internal.DyeColor) & (Internal.Color)
readonly GRAY: (Internal.ChatFormatting) & (Internal.Color)
readonly BROWN_DYE: (Internal.DyeColor) & (Internal.Color)
readonly LIGHT_PURPLE: (Internal.ChatFormatting) & (Internal.Color)
readonly PURPLE_DYE: (Internal.DyeColor) & (Internal.Color)
readonly DARK_AQUA: (Internal.ChatFormatting) & (Internal.Color)
readonly GREEN: (Internal.ChatFormatting) & (Internal.Color)
readonly LIGHT_GRAY_DYE: (Internal.DyeColor) & (Internal.Color)
readonly WHITE: (Internal.ChatFormatting) & (Internal.Color)
readonly MAGENTA_DYE: (Internal.DyeColor) & (Internal.Color)
readonly RED: (Internal.ChatFormatting) & (Internal.Color)
readonly BLACK_DYE: (Internal.DyeColor) & (Internal.Color)
readonly TEXT: ({"dark_red": Internal.ChatFormatting, "green": Internal.ChatFormatting, "underline": Internal.ChatFormatting, "dark_green": Internal.ChatFormatting, "black": Internal.ChatFormatting, "yellow": Internal.ChatFormatting, "bold": Internal.ChatFormatting, "italic": Internal.ChatFormatting, "dark_blue": Internal.ChatFormatting, "dark_purple": Internal.ChatFormatting, "gold": Internal.ChatFormatting, "red": Internal.ChatFormatting, "aqua": Internal.ChatFormatting, "gray": Internal.ChatFormatting, "light_purple": Internal.ChatFormatting, "blue": Internal.ChatFormatting, "white": Internal.ChatFormatting, "dark_aqua": Internal.ChatFormatting, "dark_gray": Internal.ChatFormatting, "reset": Internal.ChatFormatting, "strikethrough": Internal.ChatFormatting, "obfuscated": Internal.ChatFormatting}) & (Internal.Map<string, Internal.ChatFormatting>)
readonly RED_DYE: (Internal.DyeColor) & (Internal.Color)
readonly GRAY_DYE: (Internal.DyeColor) & (Internal.Color)
readonly DARK_GRAY: (Internal.ChatFormatting) & (Internal.Color)
readonly NONE: (Internal.NoColor) & (Internal.Color)
readonly ORANGE_DYE: (Internal.DyeColor) & (Internal.Color)
readonly WHITE_DYE: (Internal.DyeColor) & (Internal.Color)
readonly DYE: ({"magenta": Internal.DyeColor, "pink": Internal.DyeColor, "green": Internal.DyeColor, "lime": Internal.DyeColor, "light_gray": Internal.DyeColor, "yellow": Internal.DyeColor, "black": Internal.DyeColor, "light_blue": Internal.DyeColor, "brown": Internal.DyeColor, "cyan": Internal.DyeColor, "orange": Internal.DyeColor, "red": Internal.DyeColor, "gray": Internal.DyeColor, "white": Internal.DyeColor, "blue": Internal.DyeColor, "purple": Internal.DyeColor}) & (Internal.Map<string, Internal.DyeColor>)
readonly BLACK: (Internal.ChatFormatting) & (Internal.Color)
readonly BLUE: (Internal.ChatFormatting) & (Internal.Color)
readonly DARK_GREEN: (Internal.ChatFormatting) & (Internal.Color)
readonly DARK_RED: (Internal.ChatFormatting) & (Internal.Color)
readonly GOLD: (Internal.ChatFormatting) & (Internal.Color)
readonly MAP: ({"": Internal.NoColor, "light_blue_dye": Internal.DyeColor, "BLUE_DYE": Internal.DyeColor, "purple_dye": Internal.DyeColor, "dark_red": Internal.ChatFormatting, "lightGrayDye": Internal.DyeColor, "DARK_AQUA": Internal.ChatFormatting, "none": Internal.NoColor, "green_dye": Internal.DyeColor, "blackDye": Internal.DyeColor, "dark_blue": Internal.ChatFormatting, "red": Internal.ChatFormatting, "pink_dye": Internal.DyeColor, "aqua": Internal.ChatFormatting, "white": Internal.ChatFormatting, "WHITE_DYE": Internal.DyeColor, "dark_gray": Internal.ChatFormatting, "LIGHT_PURPLE": Internal.ChatFormatting, "BROWN_DYE": Internal.DyeColor, "BLACK": Internal.ChatFormatting, "darkPurple": Internal.ChatFormatting, "NONE": Internal.NoColor, "LIGHT_BLUE_DYE": Internal.DyeColor, "AQUA": Internal.ChatFormatting, "lightBlueDye": Internal.DyeColor, "limeDye": Internal.DyeColor, "PURPLE_DYE": Internal.DyeColor, "GREEN_DYE": Internal.DyeColor, "magenta_dye": Internal.DyeColor, "-": Internal.NoColor, "lime_dye": Internal.DyeColor, "yellowDye": Internal.DyeColor, "grayDye": Internal.DyeColor, "purpleDye": Internal.DyeColor, "DARK_PURPLE": Internal.ChatFormatting, "ORANGE_DYE": Internal.DyeColor, "darkGray": Internal.ChatFormatting, "brownDye": Internal.DyeColor, "YELLOW": Internal.ChatFormatting, "LIME_DYE": Internal.DyeColor, "blueDye": Internal.DyeColor, "white_dye": Internal.DyeColor, "pinkDye": Internal.DyeColor, "blue_dye": Internal.DyeColor, "cyanDye": Internal.DyeColor, "GOLD": Internal.ChatFormatting, "GRAY": Internal.ChatFormatting, "MAGENTA_DYE": Internal.DyeColor, "BLUE": Internal.ChatFormatting, "yellow": Internal.ChatFormatting, "darkBlue": Internal.ChatFormatting, "transparent": Internal.NoColor, "orange_dye": Internal.DyeColor, "red_dye": Internal.DyeColor, "dark_purple": Internal.ChatFormatting, "gold": Internal.ChatFormatting, "gray": Internal.ChatFormatting, "light_purple": Internal.ChatFormatting, "darkRed": Internal.ChatFormatting, "greenDye": Internal.DyeColor, "D

## 18. ItemStack 类

**实现接口**: `Internal.OutputReplacement`, `Internal.InputReplacement`, `Internal.IngredientSupplierKJS`, `Internal.JsonSerializable`
**用途**: 物品堆栈操作

### 构造函数
```typescript
constructor(arg0: Internal.Item_, arg1: number, arg2: Internal.CompoundTag_)
constructor(arg0: Internal.Item_, arg1: number)
constructor(arg0: Internal.Item_)
```

### 实例方法
```typescript
getClass(): typeof any
getItem(): Internal.Item
getCount(): number
getTag(): Internal.CompoundTag
setTag(arg0: Internal.CompoundTag_): void
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### Getter 属性
```typescript
get class(): typeof any
get item(): Internal.Item
get count(): number
get tag(): Internal.CompoundTag
```

### 静态方法
```typescript
static of(o: any): Internal.ItemStack
static of(item: Internal.Item_, count: number, nbt: Internal.CompoundTag_): Internal.ItemStack
static of(item: Internal.Item_, count: number): Internal.ItemStack
static of(item: Internal.Item_): Internal.ItemStack
```

### 类型定义
```typescript
type ItemStack_ = Internal.ItemStack_ | ItemStack
```

---

## 19. Ingredient 类

**实现接口**: `Internal.IngredientSupplierKJS`, `Internal.JsonSerializable`
**用途**: 配方成分匹配

### 实例方法
```typescript
getClass(): typeof any
test(arg0: Internal.ItemStack_): boolean
toJson(): Internal.JsonElement
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
kjs$asIngredient(): Internal.Ingredient
```

### Getter 属性
```typescript
get class(): typeof any
```

### 静态方法
```typescript
static of(o: any): Internal.Ingredient
static of(item: Internal.Item_, count: number): Internal.Ingredient
static of(item: Internal.Item_): Internal.Ingredient
```

### 类型定义
```typescript
type Ingredient_ = Internal.Ingredient_ | Ingredient
```

---

## 20. Recipe 类

**用途**: 配方操作工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static getType(id: ResourceLocation_): Internal.RecipeType
static getTypes(): Internal.List<string>
static getSerializer(id: ResourceLocation_): Internal.RecipeSerializer
static getSerializers(): Internal.List<string>
static get(id: ResourceLocation_): Internal.Recipe
static getAll(): Internal.List<Internal.Recipe>
static remove(id: ResourceLocation_): void
static removeByOutput(output: any): void
static removeByInput(input: any): void
static removeByMod(mod: string): void
static replaceInput(input: any, replacement: any): void
static replaceOutput(output: any, replacement: any): void
```

### Getter 属性
```typescript
get class(): typeof any
get types(): Internal.List<string>
get serializers(): Internal.List<string>
get all(): Internal.List<Internal.Recipe>
```

### 类型定义
```typescript
type Recipe_ = Recipe
```

---

## 21. World 类

**用途**: 世界操作工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static getDimension(id: ResourceLocation_): Internal.ResourceKey<Internal.Level>
static getDimensions(): Internal.List<string>
static getBiome(id: ResourceLocation_): Internal.Holder<Internal.Biome>
static getBiomes(): Internal.List<string>
static getStructure(id: ResourceLocation_): Internal.Holder<Internal.Structure>
static getStructures(): Internal.List<string>
static getFeature(id: ResourceLocation_): Internal.Holder<Internal.Feature>
static getFeatures(): Internal.List<string>
static getBlockState(pos: BlockPos_): Internal.BlockState
static setBlockState(pos: BlockPos_, state: Internal.BlockState_): void
static getBlockEntity(pos: BlockPos_): Internal.BlockEntity
static setBlockEntity(pos: BlockPos_, entity: Internal.BlockEntity_): void
static spawnEntity(entity: Internal.Entity_): void
static getEntities(pos: BlockPos_, radius: number): Internal.List<Internal.Entity>
static getPlayers(): Internal.List<Internal.Player>
static getTime(): number
static setTime(time: number): void
static getWeather(): string
static setWeather(weather: string): void
static getRainLevel(): number
static setRainLevel(level: number): void
static getThunderLevel(): number
static setThunderLevel(level: number): void
```

### Getter 属性
```typescript
get class(): typeof any
get dimensions(): Internal.List<string>
get biomes(): Internal.List<string>
get structures(): Internal.List<string>
get features(): Internal.List<string>
get players(): Internal.List<Internal.Player>
get time(): number
get weather(): string
get rainLevel(): number
get thunderLevel(): number
```

### 类型定义
```typescript
type World_ = World
```

---

## 22. Entity 类

**用途**: 实体操作工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static getType(id: ResourceLocation_): Internal.EntityType
static getTypes(): Internal.List<string>
static spawn(id: ResourceLocation_, pos: BlockPos_): Internal.Entity
static spawn(id: ResourceLocation_, pos: Vec3d_): Internal.Entity
static getNbt(entity: Internal.Entity_): Internal.CompoundTag
static setNbt(entity: Internal.Entity_, nbt: Internal.CompoundTag_): void
static getHealth(entity: Internal.Entity_): number
static setHealth(entity: Internal.Entity_, health: number): void
static getMaxHealth(entity: Internal.Entity_): number
static getPosition(entity: Internal.Entity_): Vec3d
static setPosition(entity: Internal.Entity_, pos: Vec3d_): void
static getRotation(entity: Internal.Entity_): Vec3d
static setRotation(entity: Internal.Entity_, rot: Vec3d_): void
static getVelocity(entity: Internal.Entity_): Vec3d
static setVelocity(entity: Internal.Entity_, vel: Vec3d_): void
static isOnGround(entity: Internal.Entity_): boolean
static setOnGround(entity: Internal.Entity_, onGround: boolean): void
static isInvulnerable(entity: Internal.Entity_): boolean
static setInvulnerable(entity: Internal.Entity_, invulnerable: boolean): void
static isSilent(entity: Internal.Entity_): boolean
static setSilent(entity: Internal.Entity_, silent: boolean): void
static isGlowing(entity: Internal.Entity_): boolean
static setGlowing(entity: Internal.Entity_, glowing: boolean): void
static isNoGravity(entity: Internal.Entity_): boolean
static setNoGravity(entity: Internal.Entity_, noGravity: boolean): void
```

### Getter 属性
```typescript
get class(): typeof any
get types(): Internal.List<string>
```

### 类型定义
```typescript
type Entity_ = Entity
```

---

## 23. Player 类

**用途**: 玩家操作工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static getByName(name: string): Internal.Player
static getByUuid(uuid: string): Internal.Player
static getInventory(player: Internal.Player_): Internal.Inventory
static getEnderChest(player: Internal.Player_): Internal.Inventory
static getExperience(player: Internal.Player_): number
static setExperience(player: Internal.Player_, exp: number): void
static getLevel(player: Internal.Player_): number
static setLevel(player: Internal.Player_, level: number): void
static getFoodLevel(player: Internal.Player_): number
static setFoodLevel(player: Internal.Player_, food: number): void
static getSaturation(player: Internal.Player_): number
static setSaturation(player: Internal.Player_, saturation: number): void
static getHealth(player: Internal.Player_): number
static setHealth(player: Internal.Player_, health: number): void
static getMaxHealth(player: Internal.Player_): number
static getGameMode(player: Internal.Player_): string
static setGameMode(player: Internal.Player_, mode: string): void
static isFlying(player: Internal.Player_): boolean
static setFlying(player: Internal.Player_, flying: boolean): void
static isCreative(player: Internal.Player_): boolean
static setCreative(player: Internal.Player_, creative: boolean): void
static isSpectator(player: Internal.Player_): boolean
static setSpectator(player: Internal.Player_, spectator: boolean): void
static isOp(player: Internal.Player_): boolean
static setOp(player: Internal.Player_, op: boolean): void
static giveItem(player: Internal.Player_, item: any): void
static takeItem(player: Internal.Player_, item: any): void
static clearInventory(player: Internal.Player_): void
static teleport(player: Internal.Player_, pos: BlockPos_): void
static teleport(player: Internal.Player_, pos: Vec3d_): void
```

### Getter 属性
```typescript
get class(): typeof any
```

### 类型定义
```typescript
type Player_ = Player
```

---

## 24. Event 类

**用途**: 事件系统工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static on(event: string, callback: Function): void
static off(event: string, callback: Function): void
static once(event: string, callback: Function): void
static emit(event: string, ...args: any[]): void
static hasListeners(event: string): boolean
static getListeners(event: string): Internal.List<Function>
static clearListeners(event: string): void
static clearAllListeners(): void
```

### Getter 属性
```typescript
get class(): typeof any
```

### 类型定义
```typescript
type Event_ = Event
```

---

## 25. Console 类

**用途**: 控制台输出工具类

### 构造函数
```typescript
constructor()
```

### 实例方法
```typescript
getClass(): typeof any
toString(): string
notifyAll(): void
notify(): void
wait(arg0: number, arg1: number): void
hashCode(): number
wait(): void
wait(arg0: number): void
equals(arg0: any): boolean
```

### 静态方法
```typescript
static log(...args: any[]): void
static info(...args: any[]): void
static warn(...args: any[]): void
static error(...args: any[]): void
static debug(...args: any[]): void
static trace(...args: any[]): void
static clear(): void
```

### Getter 属性
```typescript
get class(): typeof any
```

### 类型定义
```typescript
type Console_ = Console
```

---

## 总结

以上是 KubeJS Global API 的完整文档，涵盖了主要的类和接口。这些 API 提供了丰富的功能，包括：

1. **坐标操作** - BlockPos, Vec3d
2. **方块和物品** - Block, Items, ItemStack, Ingredient
3. **配方系统** - Recipe, InputItem, OutputItem
4. **流体处理** - Fluid
5. **世界和实体** - World, Entity, Player
6. **数学计算** - KMath, RotationAxis
7. **资源管理** - ResourceLocation
8. **事件系统** - Event
9. **工具类** - Color, Duration, SoundType, Stats, NBTIO, DamageSource, Console

每个类都提供了详细的构造函数、方法、属性和类型定义，方便开发者使用 KubeJS 进行模组开发和脚本编写。