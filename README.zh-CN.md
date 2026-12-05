# DSH Ops Workbench（AI 宝塔）— @liangjiehappy/dsh-ops

[English](README.md) · [繁體中文](README.zh.md)

跑在 DSH 里的开发运维工作台：检查站点的健康、SEO、GEO、代码与安全，
并提供快照、部署、回滚，失败自动恢复。

**21 个工具 + 1 个技能。含 BAOVOO 托管发布（`ops_publish_hosted`）与迁移验收。**

## 和别的插件有什么不同

- 不是只读检查器：能部署、能回滚、能在失败时自动恢复
- 部署前先算影响（会删哪些文件），不是直接覆盖
- 检查器分档：免费 8 项，Pro 27 项，内部再含 sitemap 覆盖率与 Bing 数据
- 流量看板免费（国别 / 来路 / 落地页）

## 安装

```bash
dsh plugin --profile web add @liangjiehappy/dsh-ops
dsh plugin config dsh-ops --set api_key=<你的 key>
```

API key 在 <https://dshio.org/me/> 生成，也可用环境变量 `DSH_OPS_KEY`。

## 常用工具

| 工具 | 做什么 | 会改系统吗 |
|---|---|---|
| ops_status | 所有站点状态摘要 | 否 |
| ops_check | 跑检查器（分档） | 否 |
| ops_issues | 未解决问题 | 否 |
| ops_traffic | 真实流量（今天 vs 昨天） | 否 |
| ops_snapshot | 打快照 | 是（只增） |
| ops_deploy | 部署（含影响分析） | 是 |
| ops_rollback | 回滚到快照 | 是 |
| ops_restart | 重启服务 | 是 |
| ops_doctor | 环境体检 | 否 |

完整工具表见 [README.md](README.md)。

## 权限与套餐

```
免费   状态、体检、问题清单、基础检查 8 项、快照、流量看板
Pro    完整检查器 27 项、读日志、部署、回滚、重启、白名单执行
合作方 只读（同 Pro 查看权，不可写），无配额
内部   额外含 sitemap 覆盖率与 Bing 数据
```

## 许可

见仓库 LICENSE。

## 常见问题

**网站被 Bing 收录不了怎么办？**
先看 sitemap 是否可访问、robots 是否误挡，再看日志里 Bingbot 是否来过。OPS 的检查器会给出“从未被抓取”的比例，
并支持 IndexNow 推送新页面。

**部署后出问题怎么快速回滚？**
部署前会先打快照并做影响分析（会删哪些文件）；出问题时 `ops_rollback` 回到指定快照即可。

**宝塔面板和 OPS 有什么区别？**
宝塔偏服务器面板，OPS 偏站点运维：检查、部署、回滚、流量一体，且能在 DSH 对话里直接执行。

**免费能用哪些？**
站点状态、体检、问题清单、基础检查 8 项、快照、流量看板（国别/来路/落地页）都免费。
