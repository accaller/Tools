# accaller 小工具

个人开发的小工具统一在这里发布。**下载全部走 Releases**，仓库里只放说明和源码，不提交编译产物。

## 工具索引

| 工具     | 最新版本        | 平台          | 下载  |
| ------ | ----------- | ----------- | --- |
| 金价油价查询 | v1.0.0（待发布） | Windows x64 | 待发布 |

发新版时同步更新这张表。

## 命名规则

| 项          | 格式                                  | 示例                               |
| ---------- | ----------------------------------- | -------------------------------- |
| Tag        | `<slug>-vX.Y.Z`（slug 小写 ASCII，全局唯一） | `gold-oil-monitor-v1.0.0`        |
| Release 标题 | `中文名 vX.Y.Z`                        | `金价油价查询 v1.0.0`                  |
| 附件         | `英文名-版本-win64.exe`（无空格）             | `GoldOilMonitor-1.0.0-win64.exe` |
| 测试版        | 勾选 **Pre-release**                  | `gold-oil-monitor-v1.1.0-rc1`    |

## 下载地址

```text
https://github.com/accaller/accaller-tools/releases/download/<tag>/<文件名>
```

网页端新建 Release 时会自动生成这个链接，直接复制即可。

## 发布流程

见 [RELEASING.md](RELEASING.md)，正文模板见 [templates/release-body.md](templates/release-body.md)。

