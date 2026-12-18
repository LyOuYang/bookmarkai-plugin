# BookmarkAI

**中文** · [English](vscode-en.md)

**用 AI 从代码生成时序图和书签。双击图中节点或书签，直达对应代码行。**

在 BookmarkAI 中点击**安装技能**并初始化项目。在 Claude Code 中输入下方命令，在 Codex 中把 `/` 换成 `$`。

| Skill | 生成内容 |
| --- | --- |
| `/bookmarkai-sequence` | 业务时序图，可切换为流程图 |
| `/bookmarkai-workflow` | 指定业务流程的关键代码书签 |
| `/bookmarkai-full` | 按模块分组的项目书签 |
| `/bookmarkai-changes` | 未提交改动的审查书签 |

## 下单流程示例

### 时序图

从下单到支付，按顺序查看服务之间的调用。

![下单时序图，展示预留库存、扣款和确认订单的调用顺序](sequence.png)

### 流程图

在时序图中切换到**流程图**，对照缺货、支付失败和下单成功三条路径。

![下单流程图，展示三条分支及其处理逻辑](flow.png)

### 书签

双击「Release stock」书签，直达 `checkout.ts` 第 11 行的 `releaseStock(hold)`。

![左侧选中释放库存书签，右侧定位到支付失败后释放库存的代码行](bookmarks.png)

---

Git 分支隔离 · Markdown 笔记 · VS Code 与 JetBrains 共享项目数据 · 图表导出（Pro）

[问题反馈](https://github.com/LyOuYang/bookmarkai-plugin/issues) · [bookmarkai@outlook.com](mailto:bookmarkai@outlook.com) · QQ 群 613256990

- **中文教程视频**: https://www.bilibili.com/video/BV1UFEh6EEuY/
- 加QQ群参与活动，可获高折扣或免费激活码。
