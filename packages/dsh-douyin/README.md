# dsh-douyin

[![腾讯 WorkBuddy](https://raw.githubusercontent.com/dushaobindoudou/dsh-plugin/main/assets/tencent-promo/tencent-workbuddy.png)](https://curl.qcloud.com/kmsgnXbm) [![腾讯云国际站](https://raw.githubusercontent.com/dushaobindoudou/dsh-plugin/main/assets/tencent-promo/tencent-cloud.png)](https://curl.qcloud.com/LwGF7bzd)

抖音工作台（Douyin workbench）— 把官方 `douyin-open-cli` 接进 DeepSeek Harness，并在上面加一层**本地内容库**：扫码登录、增量盘库、作品检索、节奏体检、选题库导出，全部以 `douyin_*` 工具暴露给 agent。

## 能力

通道层（1:1 对应 CLI 命令）：

| 工具 | 做什么 |
| --- | --- |
| `douyin_auth_status` | 登录状态、open_id、票据过期、缺哪些 scope |
| `douyin_auth_login` | 扫码登录（begin 发码 / complete 确认两段式，二维码原图嵌入消息） |
| `douyin_auth_logout` | 退出登录（副作用，需用户明确要求） |
| `douyin_video_list` | 自己的作品列表（单页 ≤30，Cursor 续页） |
| `douyin_video_text` | 单作品高质文本（搜索侧文案） |
| `douyin_user_favorites` | 收藏的作品（注意 µs 时间单位） |
| `douyin_self_update` | CLI 版本检查与升级 |

工作台层（本地库）：

| 工具 | 做什么 |
| --- | --- |
| `douyin_library_sync` | 增量同步作品/收藏进本地库：串行翻页、按 item_id 去重、可选补文案 |
| `douyin_library_query` | 按关键词 / 时间 / 有无文案检索本地库 |
| `douyin_library_stats` | 库体检：月度节奏、最长空档、文案覆盖率、高频词、话题标签 |
| `douyin_library_export` | 导出 Markdown 选题库 / CSV / JSON 到 `exports/` |

## 界面（工作台面板）

安装后有两个入口：左侧栏的全局面板列表里多一项「抖音工作台」（图标），侧边栏底部也多一个「抖音」按钮。点任意一个，工作台会占满右侧主区域，版式和 dsh-jobs「找工作」完全一致：

- 44px 顶栏：抖音官方图标 + 品牌名 + 分段页签（概览 / 作品墙 / 收藏 / 文案 / 导出）+ 账号头像
- 头像下拉：账号昵称与 open_id、**同步**（兼作刷新，附上次同步时间）、**自动同步**（开关，每 10 分钟拉一次，记在 localStorage）、换号登录、退出登录、复制本地库路径
- 内容区：当前页签的列表/卡片/图表；图标统一用内联的 Lucide 线描图标，颜色跟随 DSH token

页签和「面板是否打开」都记在 sessionStorage（`dsh-douyin.tab.v1` / `dsh-douyin.panel-selected.v1`），刷新页面后自动回到工作台和原来的页签：

| 页签 | 内容 |
| --- | --- |
| 概览 | 作品/收藏/文案覆盖率/最长空档四张卡，近 12 个月发布节奏柱状图，高频词与话题标签 |
| 作品墙 | 封面卡片墙，支持关键词搜索、只看有文案、时间排序、加载更多；点卡片看完整文案 |
| 收藏 | 收藏作品列表（作者、收藏时间），点开同详情抽屉 |
| 文案 | 缺 `high_quality_text` 的作品清单，一键补一批（逐条串行，每次 10 条） |
| 导出 | Markdown / CSV / JSON 三种格式，导出到 `exports/` 并显示路径，可复制 |

登录直接在面板里出二维码（宿主把 PNG 内联成 data URL，只请求一次，不会反复刷新闪烁），扫码后点「我已扫码，检查登录」。工作台注册在宿主 `main` 槽位（key `douyin-workbench`，侧栏图标 id 与它同名），和 dsh-jobs 用同一套 `layout.selectPanel` + `panelInfo` 记忆机制；设置页里另有一份能力目录 + 状态页（`settings.section`）。

### 同步解析

CLI v1.0.12 的业务数据嵌在 `data.data` 里（`AwemeList` / `Items`），单条记录是 `ItemInfo.BaseInfo` + `ItemInfo.VideoInfo.Cover`，而且 19 位 item_id 超过 `Number.MAX_SAFE_INTEGER`。插件在 `parseJson` 阶段把长整数改成字符串、在 `normalize` 阶段走嵌套结构，所以同步不再是 0 条，id 也不会被四舍五入。

### 面板与对话是一份数据

- 面板的每个动作都有对应工具：同步 `douyin_library_sync`、检索 `douyin_library_query`、体检 `douyin_library_stats`、导出 `douyin_library_export`、补文案 `douyin_library_fill_text`，登录/作品详情走 `douyin_auth_*` / `douyin_video_*`。
- 面板里每个页签都有「对话 / 让 Agent …」入口：点一下会新开（或复用）会话，把带上下文的指令填进输入框，例如选中作品后「在对话里处理」会把 item_id 一起带过去。
- 宿主在同步 / 补文案 / 导出成功后会 `emit('douyin/changed')`，打开着的面板收到事件就刷新；窗口重新聚焦时也会刷新，所以对话里改完，面板数字立刻一致。

面板只读本地库 + CLI 状态；唯一的写操作是「同步」和「补文案」，都需用户点击。

## 安装

前置：先装官方 CLI（macOS/Linux）：

```sh
curl --fail --location --proto '=https' --proto-redir '=https' \
  'https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.sh' | sh
```

然后在 dsh 里安装本插件（bundle：`dsh-douyin`，会自动带官方 Skill 到 `~/.agents/skills/douyin-open-cli/`）。

## 配置

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `cliPath` | 空 | douyin-open-cli 二进制路径；留空自动从 PATH 查找 |
| `authDir` | 空 | 沙箱写不了 Keychain 时指定 `DOUYIN_OPEN_CLI_AUTH_DIR` 绝对目录（含未加密凭据，勿入仓库） |
| `libraryDir` | `~/.dsh-douyin` | 本地内容库目录（videos.jsonl / favorites.jsonl / exports） |
| `timeoutMs` | 30000 | CLI 命令超时 |

## 本地库

```
~/.dsh-douyin/
├── videos.jsonl     一行一个作品（id/title/cover/createTime/highQualityText…）
├── favorites.jsonl  一行一个收藏
├── state.json       同步水位与计数
└── exports/         导出的 md / csv / json
```

- ID 一律存字符串（抖音 item_id 超出 JS 安全整数）。
- 时间统一毫秒；标题/文案为空时不覆盖已有值，`firstSeenAt` 保留首次入库时间。
- 库是纯文本，可直接 `cat` / `jq`，不需要数据库。

## 架构

- CLI 是唯一数据通道：登录、token 续期、设备签名、渠道头全归官方 CLI 管，插件只做 shell 封装（`lib/cli.js`）。
- 一个任务固定一份安装：启动时解析一次二进制路径并缓存。
- 规范化集中在 `lib/normalize.js`，工具与库共用一套字段。
- 翻页逻辑在 `lib/sync.js`（transport-free，可注入测试）；存储与合并语义在 `lib/store.js`。
- 工具输出统一 lossless JSON。
- 登录是唯一交互点，流程遵循官方 Skill 的展示规则。

详见 [docs/workbench-design.md](docs/workbench-design.md)（工作台设计）与 [docs/open-cli-analysis.md](docs/open-cli-analysis.md)（CLI 能力分析）。

## 测试

```sh
pnpm test   # node --test test/*.test.js（fake CLI，不依赖真实登录）
```

## 工作台页面（设置 → 抖音工作台）

插件带一个 web 面板（`settings.section`，id=`douyin`）：打开后展示

- **状态卡片**：CLI 可用性 / 登录状态（open_id、票据过期、缺的 scope）/ 本地库（作品数、收藏数、文案覆盖率、最近同步）
- **能力总览**：11 个能力分两组列出（通道层 7 个官方 CLI 能力 + 工作台层 4 个本地库能力），带就绪徽标（随时可用 / 需登录 / 需先建库）
- **月度节奏**：有库数据时渲染近 12 个月的作品发布条
- **操作**：刷新（重读状态）、同步（增量同步作品+收藏，结果内联显示）

数据通道是 host 的 `douyin` Remote namespace（`status` / `capabilities` / `syncNow` / `stats` / `list` / `exportLibrary` / `recentExports` / `loginBegin` / `loginComplete` / `logout` / `fillText`），设置页只读展示 + 同步按钮，登录在工作台页面里扫码完成。页面颜色全部走 `--dsw-alias-*` 主题 token，深色/浅色自动适配；文案走 host locale 服务（zh/en）。
