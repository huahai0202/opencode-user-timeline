# opencode-user-timeline

![用户节点面板](docs/screenshot.png)

OpenCode 2 TUI 插件：在**会话侧边栏**显示当前会话的用户消息节点列表（类似对话时间线/大纲）。已适配 OpenCode **2.4.4**（opentui **0.9.x**），界面支持中文/英文。

> English: an OpenCode 2 TUI plugin that lists your messages of the current session
> in the sidebar — scroll through full history and click any node to jump to that
> message. Install: `opencode2 plugin add opencode-user-timeline`.
>
> UI language follows the system locale; force it with `locale: "zh"` or `locale: "en"`.

## 安装

```sh
opencode2 plugin add opencode-user-timeline
```

（也可以手动在 `cli.json` 的 `plugins` 数组里加 `"opencode-user-timeline"`。）

效果（每项 = 一条用户消息节点，最新一条高亮）：

```
◆ 用户节点 (3)
────────────────
── 08-29 ──
14:02 ─ 那之前的那个400多行的脚本移…
14:15 ─ 清理过程中发现 pnpm 缓存…
── 08-30 ──
14:31 ━ 桌面快捷方式仍指向补丁版…
```

## 功能

- 挂载在 `sidebar.content` 插槽，随会话切换自动刷新
- **固定显示 10 行，剩余历史滚轮滚动**：列表区是 `scrollbox`
  （`stickyScroll` 吸附底部），新消息进来始终停在最新一条
- **滚轮加速**：基础 3 行/格，快速连滚按宿主同款 `MacOSScrollAccel` 放大，
  最高 18 行/格；`scrollSpeed` / `scrollAcceleration` 可调
- **全量节点**：通过 `context.client.message.list` 分页向服务端拉取完整历史，
  不依赖 TUI 会话窗口的懒加载（刚打开会话无需手动上滚即可看到全部节点）；
  TUI 本地缓存只用于实时增量（新消息即时出现）。首次进入和 undo 才全量重建，
  正常新增只从最新页拉到首个已知节点；节点池仅保存 ID、时间和摘要
- **点击节点直达对应消息**：复用宿主内置导航命令，步数按宿主当前缓存计算
  （与宿主导航读同一数据源，落点精确）；目标已加载时零扰动直达；尚未加载时
  先盖全屏遮盖层（"◆ 正在定位消息…" + 目标预览），罩后直接逐页加载到目标，
  再触发宿主挂载完整 transcript；确认最终落点的 renderable 已出现后才执行回退定位，
  在罩下完成落位后再摘罩——看不到加载过程，也不会在首次行构建完成前提前导航。
  遮盖层用 slot + 绝对定位自绘，
  不走 dialog（宿主滚动命令会关闭 dialog）
- 被点击节点显示 `●` 高亮
- **回底自动清除高亮**：点击宿主 `Jump to latest ↓`、执行 `session.last`
  或手动滚回会话底部后，`●` 标记自动消失（只在“离开底部 → 回到底部”时触发，
  点击最新节点本身不会把刚出现的高亮清掉）
- **按日期分组**：跨日会话以日期标题分隔，节点行只显示当天的时分
- 监听服务端 message/session 事件实时更新，另有 20 秒低频本地轮询兜底
- 面板显隐状态持久化（`context.storage.store`），重启 TUI 后保留
- **中英文界面**：按 `locale` 选项或系统区域自动切换，命令名、面板、提示、遮盖层均覆盖
- 配色固定为 everforest 主题色（绿 `#a7c080`），见 `src/tui.tsx` 顶部 `COLORS`，可自行修改

## 操作

| 方式 | 命令 |
| --- | --- |
| 快捷键 | `Alt+U` |
| 命令面板 | `Ctrl+P` → "切换用户消息节点面板" |
| 斜杠命令 | `/nodes` |

如需改键位，在 `cli.json` 的 `keybinds` 里对 `user-timeline.toggle` 重新绑定。

## 安装 / 卸载

```sh
opencode2 plugin add opencode-user-timeline
opencode2 plugin remove opencode-user-timeline
```

也可以手动编辑 `cli.json` 的 `plugins` 数组，删除对应条目即可卸载。

## 选项（可选）

`cli.json` 中可传选项：

```json
{
  "plugins": [
    {
      "package": "opencode-user-timeline",
      "options": {
        "visibleRows": 10,
        "scroll": true,
        "scrollSpeed": 3,
        "scrollAcceleration": true,
        "locale": "zh"
      }
    }
  ]
}
```

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `visibleRows` | `10` | 面板可视行数 |
| `scroll` | `true` | `false` 关闭滚轮滚动区，退回静态最新 N 行 |
| `scrollSpeed` | `3` | 慢速滚动时每格行数 |
| `scrollAcceleration` | `true` | `false` 固定 `scrollSpeed` 行/格，不做加速 |
| `locale` | 自动 | `"zh"` 或 `"en"`；不传则按系统区域推断 |

## 开发

```sh
npm install        # 仅为类型检查/编辑器补全；运行时由 OpenCode 解析依赖
npx tsc --noEmit   # 类型检查
bun mask-test.tsx  # 离线渲染测试：验证全屏遮盖层布局（bunfig.toml 为其服务）
```

- `src/tui.tsx` — TUI 插件主体（`@opencode/plugin/tui`）
- `src/index.ts` — 服务端壳（TUI 部分由 `package.json` 的 `exports["./tui"]` 自动发现）

## 已知限制

- **翻页的正确姿势（2.x 含 2.4.4 均如此，服务端源码确认）**：
  `GET /api/session/{id}/message` 的 cursor 内部已编码 order——首页带
  `order=desc&limit=200`，后续页**只能单独带 cursor**；重复带 order 服务端会报
  `InvalidCursorError`（"Cursor cannot be combined with order"，服务端默认 limit 50）。
  插件照此实现，任意长度会话全量拉取。
- v2 插槽 API 无法在对话流内部逐条消息旁注入 UI，所以节点面板位于侧边栏而不是截图那样的消息左侧行内轨道。
- 未加载节点会通过宿主分页数据层按需加载。插件优先使用宿主运行时的
  `message.loadMore`；2.0.10 起该 API 支持 `loadMore(id, { all: true })`（2.4.4 仍保留）——宿主在
  单次调用内循环翻页（每页 200）到最早一条，跳转很老的消息只需一次调用；
  旧宿主忽略该参数时退回逐页循环，仍没有该能力时才回退 `session.first` 命令。
- `session.first`（2.0.10 起改用 `loadMore({ all: true, beforePublish })` 实现）加载完后
  仍会执行最终 `scrollTo(0)` 置顶，异步收尾在目标消息进入缓存之后才结束；未加载节点的
  主路径因此不经过该命令，避免它的最终置顶覆盖插件落点。
- 点击跳转复用宿主的"上一条用户消息"命令逐步回退定位；2.x 的该命令在向上走完
  已渲染窗口后会自动翻页续走（宿主改进），定位更稳。空白文本（纯附件）的消息
  宿主无法直接定位，点击后会落在它上方最近的可定位消息上（与宿主行为一致）。
- 宿主 2.x 内置了"Jump to message"时间线弹窗（`<leader>g` / `session.timeline`），
  以列表方式选消息跳转；本插件提供的是侧边栏常驻节点面板 + 滚轮浏览 + 单击直达，
  两者互补。
- 历史很长（上百条用户消息）时点击最顶端节点会连续 dispatch 较多次导航命令，
  命令本身是同步的状态更新，耗时可忽略，但极端变态长会话下可能有轻微滚动动画。
