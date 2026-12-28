# OTAPI 个人引擎适配库

保留 OTAPI 名称。现有构建工具引用 OTAPI.Upcoming 3.3.18，服务端消费 OTAPI.USP 1.2.2-terraria.1.4.6.2。两者版本号用途不同。上游原始说明、许可证及项目历史保留。

## 客户端更新后的核对顺序

1. 核实 Terraria 客户端版本、协议号和对应上游 OTAPI 发布，记录来源、版本与文件 SHA256。没有匹配版本时保留现役包。
2. 在独立分支更新底层引用。逐项核对多世界实例化、静态字段、图格、网络包、弹幕、断线和客户端切图。禁止把未改造的上游 DLL 直接替换到运行服。
3. 在仓库根运行下方测试。为新引擎生成独立包版本，在 AurCore.Server 更新精确包引用。重建宿主和控制台并验证旧插件兼容。
4. 管理器用隔离引擎清单复核摘要和依赖。主城、生存和 RPG 逐一验证启动、保存、回退。另验 PC、PE 进服、切图和背包。引擎换版走维护，不走业务模块热重载。

~~~text
dotnet test src/OTAPI.UnifiedServerProcess.UnitTests -c Release -p:DisableGitVersion=true
~~~
