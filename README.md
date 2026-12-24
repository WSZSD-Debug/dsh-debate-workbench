# dsh-debate-workbench

辩论备赛（debate-arena）的 **DeepSeek-Harness（DSH）主面板插件**：交互参照「画廊」插件——安装后在 **DSH 左侧栏出现「辩论备赛」图标**，点开后**整个中间主区域变成备赛工作台面板**，一站式走完 **辩题 → 论点提纲 → 共享资料 → 模拟开赛 → 培训验证 → 复盘导出**。不用敲命令，也不用离开面板来回切窗口。

![辩论备赛工作台示意](docs/preview.svg)

## 实机运行截图

| 总览与引导 | 验证与复盘 |
|---|---|
| ![总览与引导](docs/panel-overview.png) | ![验证与复盘](docs/panel-review.png) |

> 若「辩论备赛」默认收在左栏「更多」菜单里（与画廊默认折叠规则一致），点「更多」里该条目旁的图钉即可固定到左栏。

## 功能一览

- **左栏入口 + 主面板**：左栏「辩论备赛」（英文界面 `Debate`）一键切换主区域；再点聊天会话即可回到对话。
- **五个页签 + 顶栏工具**：
  1. **总览与引导**：当前辩题、持方/赛制、5 维得分与就绪度进度条、建议下一步卡片（点击直达对应页签）；
  2. **论点提纲**：生成 / 重新生成提纲，按论点卡片展示主张、机制、证据需求覆盖状态；
  3. **共享资料**：表单添加资料（标题/链接/摘录/类型/可信度/是否核实）、一键标为核实、二次确认删除；
  4. **模拟开赛**：快速 2 轮 / 标准 4 轮 / 全真 8 轮，按辩位展示发言，支持历史场次回看；
  5. **验证与复盘**：运行 `validate` 查看 8 项指标得分与达标线对比、低分项回补动作，一键导出复盘 Markdown，附 `doctor` 环境信息。
- **离线演示开关（`--mock`）**：开启后用假模型与假搜索在子进程里秒回，不花钱即可体验全流程（演示发言故意含一个编造的 `[S99]`，方便观察引用校验）。
- **与 Agent 联动**：顶部「让 AI 帮我推进 →」按钮自动把当前房间状态和最近操作整理成提示发给当前会话 Agent；同时保留模型工具 `debate_workbench`、手输命令 `/wb`、技能 `/debate-workbench`。

## 前置依赖

本插件是 DSH 接入层，业务逻辑在 [`debate-arena`](https://github.com/WSZSD-Debug/debate-arena) 仓库里：

```bash
git clone https://github.com/WSZSD-Debug/debate-arena.git
```

需要 Node.js 22+。模型 Key 由工作台自行从环境变量 / `backend/.env` 读取，插件不存储、不打印 Key。

## 安装

1. 在 DSH **插件 → 添加插件** 填本仓库地址 `https://github.com/WSZSD-Debug/dsh-debate-workbench`；或在会话里让 Agent 调 `plugin_manager` 的 `install_bundle` 安装该 URL。
2. **告诉插件 `debate-arena` 仓库在哪**（二选一）：
   - 编辑 profile 的 `cordis.patch.yml`，给插件行加 `config.repoRoot`：

     ```yaml
     - id: debate-workbench
       name: dsh-debate-workbench
       config:
         repoRoot: 'E:/你的路径/debate-arena'
     ```

   - 或设置环境变量 `DEBATE_ARENA_ROOT` 指向 `debate-arena` 目录。
3. **完全退出并重新打开 DSH**（新增浏览器半包与左栏插槽需在启动时加载）。重启后左侧栏点「辩论备赛」即可使用。

## 开发自测与同步

```bash
npm test
# 指定 debate-arena 路径可跑全部 12 项测试（含子进程 mock 端到端）：
# PowerShell: $env:DEBATE_ARENA_ROOT = 'E:/path/to/debate-arena'
```

> 本仓库由 `debate-arena` 的 `workbench/dsh-plugin/` 通过 `scripts/sync-plugin.mjs` 自动同步发布（README.md 为独立仓库说明），代码开发以 `debate-arena` 仓库为准。

## License

MIT
