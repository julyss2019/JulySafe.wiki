# 倒计时通知配置

倒计时通知配置作用于以下模块：

* 实体清理
* 掉落物清理
* 重启

## BossBar 倒计时通知

```yaml
  countdown_notifaction:
    type: BOSSBAR # 倒计时类型
    # 参数
    properties:
      color: YELLOW # 颜色
      style: SOLID # 类型
```

颜色枚举：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html

类型枚举：https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarStyle.html

## 消息倒计时通知

```yaml
  countdown_notifaction:
    type: MESSAGE
    # 无参数
    properties: {}
```

