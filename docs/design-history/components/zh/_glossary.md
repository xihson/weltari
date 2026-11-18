# 中文译稿用词表（草稿，2026-11-03）

部件文档中文译稿（`components/zh/`）统一用下面的译法。第一次出现时写「中文（English）」，之后只写中文。工具名、事件名、文件路径、编号（W、D、Cnn 等）保持英文原样，放在反引号或括号里。

| 英文 | 中文 | 说明 |
|---|---|---|
| Narrator | 旁白（Narrator） | 讲故事、调度角色的那个模型 |
| character | 角色 | 有自己模型调用、记忆和目标的人 |
| NPC | 路人（NPC） | 没有名字、由旁白代说话的背景人物 |
| GM | GM | 故事外的主持人代理，保留英文 |
| MCP | MCP | 外部代理接口，保留英文 |
| player | 玩家 | |
| horizon | 视界（horizon） | 某个模型或某个人能看到、能知道的范围 |
| ledger | 账本（ledger） | 只追加、永不修改的事件记录 |
| event | 事件 | |
| fictional time | 游戏内时间（fictional time） | |
| real time | 现实时间 | |
| stable prefix | 固定前缀（stable prefix） | 每次调用都一字不差的上下文开头，用来命中提示词缓存 |
| prompt cache | 提示词缓存 | |
| context | 上下文 | |
| prompt | 提示词 | |
| tool | 工具 | |
| tool call | 工具调用 | |
| scene | 场景 | |
| chat / DM | 聊天 / 私聊 | |
| group chat | 群聊 | |
| task | 任务 | |
| Scheduler | 调度器（Scheduler） | |
| consent window | 确认窗口 | 绝不说「卡」或「卡片」 |
| site | 场所（site） | |
| sublocation | 子地点（sublocation） | |
| place | 地点 | |
| backdrop | 背景图 | |
| compaction | 压缩 | |
| rewind | 回溯 | |
| interruption | 打断 | |
| reflection | 反思（reflection） | 角色事后整理记忆的那一步 |
| memory file | 记忆文件 | |
| Feed | 动态（Feed） | |
| Inbox | 收件箱 | |
| Gamebook | 世界书（Gamebook） | |
| plugin | 插件 | |
| setting | 设置项 | |
| frontend | 前端 | |
| engine | 引擎 | |
| component document | 部件文档 | |
| draft file | 草稿文件 | |
| ruling | 裁定 | walkthrough 里编了号的决定（W 编号） |
| walkthrough | 逐条过审（walkthrough） | 2026-10 那一轮 |
| owner | 项目所有者 | 指你本人 |
| `ruled` | 已定（ruled） | 状态标签 |
| `agreed-draft` | 已同意的草案（agreed-draft） | 状态标签 |
| `research` | 待研究（research） | 状态标签 |
| open question | 未决问题 | |
| research item | 研究项 | |
| conflict | 冲突 | |
| recommendation | 建议 | |
| V1 / V1.5 / V2 | V1 / V1.5 / V2 | 版本号保留 |

## 写法规则（2026-11-03，项目所有者要求）

- **译稿（`Cnn-….zh.md`）**：逐条如实翻译，用能懂的话；术语写成「中文（English）」。段落结构和英文原文一一对应（一个标题、一段、一个列表项、一个表格行都要对上），否则阅读页面无法配对。
- **白话说明（`Cnn-….plain.md`）**：给「未决问题」「研究项」「写作时发现的冲突」的每一条，以及正文里只靠编号才看得懂的条目，各写一段白话解释。写法假设读者把所有编号都忘了：
  - 先说这件事是什么、在游戏里是什么场景，再说问的是什么、我的建议是什么；
  - 每个编号都要说出它指的那件事本身，编号只放在括号里，方便回查；
  - 去原始文件查清楚：如果问题其实已经有答案（项目所有者回答过、或已被后来的决定取消），直接说明，并给出「作废」「已答」之类的建议；
  - 每段以 `## <块编号>`（如 `## C01-b72`）开头，对应阅读页面里的块。

## 停用词（2026-11-04，项目所有者）

- **「按键」「地图按键」（英文 map press、press）**：停用。地图上没有按键。这个词来自早期英文记录（W305 等），不是项目所有者的说法。以后写 **「由地图前往」** 或 **「由地图进入」**（英文 travel by map, enter by map）。旧文件不改，新文字一律用新称呼。
- **不要为已有内容发明新词。** 已有名称的东西就用已有名称，比如「定时任务」。

## 更正（2026-11-06，项目所有者）

| 英文 | 中文 | 说明 |
|---|---|---|
| Scheduler | 定时任务（Scheduler） | Correction: the owner's word is 定时任务, not 调度器. 上表「调度器（Scheduler）」一行不再使用；「调度器条目」写成「定时任务条目」。旧文件不改，新文字一律用「定时任务」。 |
