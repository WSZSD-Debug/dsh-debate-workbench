# dsh-debate-workbench

辩论备赛工作台（debate-arena）的 **DeepSeek-Harness（DSH）插件**：让你在 DSH 输入框里用斜杠命令一步步走完备赛闭环——**设定辩题 → 论点提纲 → 证据检索建议与共享资料 → 模拟开赛（模型辩手检索资料库、引用校验） → 培训验证（8 指标） → 复盘与导出**。不启动网站。

![辩论备赛工作台示意：正反双方的对话气泡经由提纲、资料、模拟开赛连到培训验证与复盘](docs/preview.svg)

## 它能做什么（入口一览）

| 入口 | 在 DSH 里怎么用 |
|---|---|
| **斜杠菜单 `/workbench`** | 在输入框输入 `/` 就能在列表里看到中文标题「辩论备赛」+ 图标（与 `/context` 同一机制）。在斜杠列表里直接列出常用备赛动作（总览 / 智能引导 / 生成提纲 / 模拟开赛 / 培训验证 / 复盘等），点选后把对应的 `/wb …` 命令填入输入框，再按一次回车即执行并在会话里显示「命令」结果卡片。 |
| **参数命令 `/wb`** | Host 全局斜杠命令，支持传入任意工作台 CLI 参数，如 `/wb guide`、`/wb room list`、`/wb materials list`、`/wb outline generate`、`/wb --mock debate run --preset quick`。 |
| **技能 `/debate-workbench`** | 输入 `/debate-workbench`（或在 `/` 列表里选 `debate-workbench`），把「第 0–8 步一步步备赛」的操作说明注入当前对话，DSH 里的 Agent 会按步骤带你完成整个闭环。 |
| **模型工具 `debate_workbench`** | Agent 在对话里直接调用。参数 `args` 是工作台 CLI 参数数组（如 `["status"]`、`["guide"]`、`["outline","generate"]`、`["debate","run","--preset","quick"]`），可选 `mock:true` 离线演示、`room` 临时指定房间。 |
| **插件详情页** | 自带中英文标题/描述、图标和详情页配图。 |

## 前置依赖（重要）

本插件是 **DSH 接入层**，真正干活的是 [`debate-arena`](https://github.com/WSZSD-Debug/debate-arena) 仓库里的终端备赛工作台（`workbench/cli.js`）。所以电脑上必须先有 `debate-arena` 仓库：

```bash
git clone https://github.com/WSZSD-Debug/debate-arena.git
```

运行环境：Node.js 22+（使用 DSH 内置 Electron 运行时也可）；需要备赛模型 Key 时由工作台自行从环境变量 / `debate-arena/backend/.env` 读取（插件本身不读取、不保存、不打印 Key）。

## 安装

1. **在 DSH 桌面版里安装**
   - 打开 **插件** 页 → **添加插件**，填写本仓库地址 `https://github.com/WSZSD-Debug/dsh-debate-workbench`；
   - 或者在任意 DSH 会话里直接对 Agent 说：

     > 用 `plugin_manager` 安装 `https://github.com/WSZSD-Debug/dsh-debate-workbench` 这个 bundle

   插件不带安装脚本，无需 `allowBuilds` 审批。

2. **告诉插件 `debate-arena` 仓库在哪**

   如果插件目录恰好放在 `debate-arena/workbench/dsh-plugin/`，插件会自动识别；从 GitHub 单独安装时目录通常在 `$DSH_HOME/profiles/<profile>/node_modules/...`，需要指定路径（二选一）：

   - 在 profile 的 `cordis.patch.yml` 中修改对应行：

     ```yaml
     - id: debate-workbench
       name: dsh-debate-workbench
       config:
         repoRoot: 'E:/你的路径/debate-arena'   # 改成你的 debate-arena 根目录
     ```

   - 或设置环境变量 `DEBATE_ARENA_ROOT` 为 `debate-arena` 仓库绝对路径。

3. **让斜杠菜单立即生效**

   在 DSH **插件** 页找到 `dsh-debate-workbench`，**关闭再开启一次**（或重启 DSH）。然后新建/打开一个会话，输入 `/` 即可看到「辩论备赛」。

> 更新插件代码后同理：在插件页关闭再开启（或重启）即可重新加载 Host 与客户端代码。

## 使用流程示例

1. 在输入框输入 `/` → 选「辩论备赛」（或直接输 `/workbench` 回车）→ 在动作面板里选「环境自检 doctor」。
2. 新建房间并指定持方：

   ```text
   /wb room create "年轻人热衷于找搭子是一种社交降级" --side affirmative --format 华辩 --name "集训实战队"
   ```

3. 再依次执行 `/wb outline generate` → `/wb suggestions generate` →（手动补资料 `/wb materials add ...`）→ `/wb debate run --preset quick` → `/wb validate` → `/wb review`（也可在斜杠列表里选对应的「辩论备赛 · …」动作）。
4. 如果想让 AI 讲解、替你填资料、结合辩论情况调整打法，直接输入 `/debate-workbench` 注入技能说明，剩下的用自然语言聊就行。

## 开发自测

```bash
npm test
# 插件不在 debate-arena 仓库内时，设置 DEBATE_ARENA_ROOT 指定仓库以运行子进程测试：
# PowerShell: $env:DEBATE_ARENA_ROOT = 'E:/path/to/debate-arena'
```

测试使用离线 `--mock` 与临时目录，不联网、不消耗 API Key、不读写你的真实备赛数据。

## 边界与注意

- 提纲、检索建议、模拟辩手发言都是模型草稿，引用数据与出处必须人工核实。
- 模拟开赛为顺序发言，不含真实计时与自由辩抢麦；验证报告是自动体检指标，不替代人工评委 rubric。
- 工作台数据保存在 `debate-arena/backend/data/`，与 `debate-arena` 的 Web 版共享同一份 `prep-state.json`（不要两边同时大量写入）。

## License

MIT
