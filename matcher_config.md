# 目标匹配器的配置

目标匹配器是本插件的一大亮点，例如你可能需要以下需求：

* 清理所有怪物，但不清理凋零。
* 清理所有怪物，但不清理有名字的。
* 清理所有掉落物，但不清理有 lore 的，有名字的。

目标匹配器都可以帮你实现。



本插件以下模块用到了匹配器：

* clean_entity

  实体清理。

* clean_drop

  掉落物清理。

* anti_entity_farm

  密集实体清理。

目标匹配器又分为两大类：

* EntityTargetMatcher

  实体目标匹配器。

* DropTargetMatcher

  掉落物目标匹配器。

## 匹配器的结构与格式

```yaml
  target:
    includes: # 包含
      '1':
        type: CLASS
        classes:
          - 'Monster'
    excludes: # 除外（优先级高）
      '1':
        type: METADATA
        names:
          - 'MyPet'
          - 'NPC'
      '2':
        type: CUSTOM_NAME
        regexes:
          - '.*'
      '3':
        type: ENUM
        regexes:
          - 'ENDER_DRAGON'
          - 'ZOMBIE_VILLAGER'
```

上述是一个实体匹配器的实例。

匹配器分为两大块：

* includes

  被包含的目标。
* excludes

  不被包含的目标。

内部格式为：

```yaml
      '唯一键名':
        type: 类型名
  		参数名: 参数值
```

### 注意

**当被匹配者（实体，掉落物）同时匹配到两大目标（被包含，不被包含）时，算作未匹配成功。即不被包含的目标优先级高于被包含的目标。**

**掉落物匹配器与实体匹配器的格式一致。**

## 掉落物目标匹配器

### 枚举匹配器

该匹配器主要用于匹配一个或多个掉落物。

#### 什么是枚举

枚举就是类型，例如在 MC 里苹果的枚举是 `APPLE`，石头的枚举是 `STONE`。

#### 格式

```yaml
type: ENUM
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

标准枚举名列表：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

**枚举严格区分大小写**。

#### 样例

```yaml
type: ENUM
regexes:
- 'APPLE'
- 'DIAMOND'
- 'BLUE_.*'
```

以上匹配了苹果、钻石、所有蓝色的物品（床、羊毛等）。

### 附魔匹配器

#### 格式

```yaml
type: ENCHANTMENT
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

标准附魔名列表：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html

#### 样例

```yaml
type: ENCHANTMENT
regexes:
- 'DAMAGE_ALL'
```

以上匹配了锋利附魔。

### lore 匹配器

#### 格式

```yaml
type: LORE
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

#### 样例

```yaml
type: LORE
regexes:
- '不清理'
```

以上匹配了包含 `不清理` lore 的物品。、

### 物品名匹配器

#### 格式

```yaml
type: CUSTOM_NAME
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

#### 样例

```yaml
type: CUSTOM_NAME
regexes:
- '§[a-zA-Z0-9]已绑定'
```

这里匹配了包含已绑定lore（+颜色代码）的物品。

## 实体目标匹配器

### 枚举匹配器

该匹配器主要用于匹配一个或多个实体。

#### 格式

```yaml
type: ENUM
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

标准枚举名列表：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html

#### 样例

```yaml
type: ENUM
regexes:
- 'ZOMBIE.*'
- 'PIG'
```

首先第一个正则是是 `ZOMBIE.*`，规则匹配到了 `ZOMBIE` 和 `ZOMBIE_VILLAGER` 类型，第二个参数 `PIG` 就是单个类型。

所以最终匹配到了僵尸、僵尸村民，猪。

### 类匹配器

如果要选择一类实体（如动物，怪物，Boss）要怎么做？一个个打实体类型是不是太麻烦了（这有好几十个），使用 Class 匹配器即可。

#### 格式

```yaml
type: CLASS
classes:                   
- '类名1'
- '类名2'
- '...'
```

类名存在以下可用参数：

可用类型：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Entity.html

**类名严格区分大小写。**

常用类：

* Monster

  怪物
* Animals

  动物
* Boss

  末影龙，凋零

#### 样例

```yaml
type: CLASS
classes:
- 'Animals'
```

这里匹配了所有动物。

### 实体名匹配器

该匹配器主要用于匹配 Mod 实体。

#### 格式

```yaml
type: NAME
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

使用 `/jsafe helper toggleEntityHelper` 来开启实体帮助者，右键实体来获取实体名（name）。

### 自定义实体名匹配器

#### 格式

```yaml
type: CUSTOM_NAME
regexes:
- '正则表达式1'
- '正则表达式2'
- '...'
```

#### 样例

```yaml
type: CUSTOM_NAME
regexes:
- 'Zombie'
```

这里匹配了 `僵尸` 实体。

### Metadata 匹配器

该匹配器主要用于匹配实体自定义标签，不常用，一般用于匹配 MyPet 和 Citzen 的实体，使其不被误清除。

#### 格式

```yaml
type: METADATA
metadata:
- 'data1'
- 'data2'
- '...'
```

#### 样例

```yaml
type: METADATA
metadata:
- 'MyPet'
- 'NPC'
```

这里匹配了 MyPet 实体和 Citzen 实体。