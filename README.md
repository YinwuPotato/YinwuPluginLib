# YinwuPluginLib · 插件共享库

**v1.0.4** · [下载 YinwuPluginLib-1.0.4.jar](https://github.com/YinwuPotato/YinwuPluginLib/releases/download/v1.0.4/YinwuPluginLib-1.0.4.jar) · [最新发布](https://github.com/YinwuPotato/YinwuPluginLib/releases/latest) · Java 21 · Paper / Folia 1.21.8 · [LGPL-3.0](LICENSE)

为 Yinwu 系列插件提供生命周期管理、Folia 调度、跨插件服务接口、界面与物品工具。

> 本库供插件开发者使用。使用本库的插件在构建时将其打包，服务器管理员无需把共享库放进 `plugins/`。

## v1.0.4 更新 · 配置数值读取与缓存

- 修复 YAML 中的整数通过 `getLong` 或 `getDouble` 读取时可能抛出的类型转换异常。缓存中的数值也按目标类型转换。
- 当缓存已包含适用的值时，读取过程直接返回结果。缺少缓存或类型不符时，交给 Bukkit 对应的配置读取方法处理。

开发者请将依赖更新为 `net.yinwu:YinwuPluginLib:1.0.4`，再重新打包引用它的插件。服务器管理员只需换用内嵌新版共享库的插件。

## 功能

| 模块 | 说明 |
|------|------|
| **YinwuPlugin** | 模板方法基类，封装 Folia 检测、配置加载、生命周期 |
| **SchedulerUtil** | Folia 调度器封装（Global/Region/Entity/Async） |
| **API 接口** | EnchantAPI / ForgeAPI / RaidAPI，通过 ServicesManager 调用；跨插件联动走 YinwuServiceBridge 反射桥 |
| **AbstractGUI** | GUI 框架模板，自动玩家跟踪、点击转发 |
| **ItemBuilder** | 流式 ItemStack 构建器 |
| **I18n** | 多语言支持（lang/*.yml） |
| **BaseConfigManager** | 配置管理器，支持并发缓存与数值类型转换 |
| **NamespacedKeyCache** | 热路径 NamespacedKey 缓存 |
| **ThreadSafe** | 线程安全集合工厂 |

## 架构

```
net.yinwu.lib
├── api/              # 跨模块 API 接口
│   ├── EnchantAPI            # 附魔系统接口
│   ├── ForgeAPI              # 锻造系统接口
│   ├── RaidAPI               # 袭击系统接口
│   └── YinwuServiceBridge    # 跨插件服务反射桥
├── config/           # 配置管理器
│   ├── BaseConfigManager
│   └── ConfigHolder
├── gui/              # GUI 框架
│   └── AbstractGUI
├── item/             # 物品工具
│   ├── ItemBuilder
│   └── NamespacedKeyCache
├── lang/             # 多语言
│   └── I18n
├── plugin/           # 插件基类
│   ├── YinwuPlugin
│   └── YinwuAPI
├── scheduler/        # 调度封装
│   └── SchedulerUtil
└── thread/           # 线程安全工具
    └── ThreadSafe
```

## 从源码构建

使用 JDK 21 和 Maven 3.9，按 Paper API 1.21.8 编译。仓库内的 [父 POM](parent/pom.xml) 管理编译和打包配置。

供其他插件使用时，先安装父 POM 和共享库。只生成 JAR 可在本仓库运行 `mvn clean package`。

```bash
git clone --branch v1.0.4 --depth 1 https://github.com/YinwuPotato/YinwuPluginLib.git
cd YinwuPluginLib
mvn -N -f parent/pom.xml install
mvn clean install
```

在插件的 `pom.xml` 中添加下列依赖，并使用 Maven Shade 打包。Paper API 由服务器提供，依赖范围设为 `provided`。

```xml
<dependency>
    <groupId>net.yinwu</groupId>
    <artifactId>YinwuPluginLib</artifactId>
    <version>1.0.4</version>
</dependency>
```

生成的文件为 `target/YinwuPluginLib-1.0.4.jar`。

## 设计原则

- **Folia First** — 调度和线程安全从设计之初即考虑
- **零 NMS** — 纯 Paper/Folia API
- **Java 21** — records、switch expressions、pattern matching

## 相关链接

- 仓库：[github.com/YinwuPotato/YinwuPluginLib](https://github.com/YinwuPotato/YinwuPluginLib)
- 关联模块：YinwuForge | YinwuRaid | YinwuEnchant
- 作者：Qumingjam

## 许可证

本项目采用 [GNU LGPL v3](LICENSE)。配套的 GNU GPL v3 全文见 [COPYING](COPYING)。
