# cc-memory-manage

*[中文](#中文) | [English](#english)*

A Claude Code skill that keeps project memories lean — 3-line pointers in memory, full details archived on disk.

---

## 中文

### 这是什么

Claude Code 的记忆系统有个毛病：所有 project 类型的 memory 每次对话都会被加载，不管跟当前任务有没有关系。你做 A 项目的时候，B 项目的原始数据、参数表、文件路径也跟着吃 token。

**cc-memory-manage** 把项目记忆拆成两层：

| 层 | 位置 | 内容 | 何时加载 |
|---|------|------|----------|
| **指针** | Memory 系统 | 归档路径 + 文件位置 + 一句话结论（~200 bytes） | 每次对话 |
| **归档** | `~/cc_project/N_ProjectName/project.md` | 完整细节（数据、方法、结果） | 按需读取 |

Memory 里只存目录，细节在磁盘上，用到才读。

### 效果

一个典型项目 memory 从 1.5 KB 压缩到 ~300 bytes，**省 75-80% token**。项目越多效果越明显。

### 安装

```bash
# 克隆到 Claude Code 的 skills 目录
git clone https://github.com/1261251607/cc-memory-manage.git ~/.claude/skills/cc_memory_manage
```

重启 Claude Code 即可。输入 `/cc_memory_manage` 或说"整理一下项目记忆"触发。

### 自定义归档路径

```bash
export CC_PROJECT_ARCHIVE="/你的/自定义/路径"
```

不设置的话默认是 `~/cc_project/`。

### v2.1.0 — Gate Rule（硬闸门）

**发现的问题**：v2.0 的自动触发依赖模型"注意到"skill 描述中的触发条件——但这在长对话中天然不可靠。实际测试中，15 个 skill 同时在线，模型在处理复杂任务（如调试 WebSocket 连接）后顺手写 memory，完全不会想到要 invoke 一个专门的 skill。结果就是绕过了 3 行指针规则，直接写入膨胀的 memory 文件。

**改进**：SKILL.md 头部新增 `GATE RULE` 区块——文件路径关键词触发：

- 任何写入 `memory/`、`auto-memory`、`cc_project/` 目录的操作，必须先 invoke 本 skill
- 不依赖语义判断（"功能交付了没""几轮对话了"），改用具体路径匹配
- 格式："这不是建议" + 明确后果（"将违反 3 行指针规则"）

**为什么路径触发比语义触发更可靠**：模型在 Write/Edit 工具调用前会检查文件路径；路径匹配是字符串级别的，不受对话长度、上下文拥挤影响。

### v2.0 — 自动触发

v2.0 新增了**主动嗅探**能力，符合以下条件时 Claude 会自动提议归档：

| 信号 | 条件 | 行为 |
|---|---|---|
| **A — 功能交付** | 提交/推送了功能或修复，包含新能力或非直观技术坑 | 自动提议归档 |
| **B — 知识积累** | 同一项目 4+ 轮有代码改动的实质性讨论 | 审查新知识 → 提议归档 |
| **C — "记住了"** | 你说 "记住这个" / "别忘了" / "上次那个" | 立即归档 |

v2.0 的 SKILL.md 仅 **136 行，~1,290 tokens**（所有用户 skill 中最小的），平时常驻上下文仅 ~50 tokens。

### 工作流程

```
你说 "继续做干燥动力学"
        │
        ▼
查 memory 索引 → 找到 3 行指针
        │
        ▼
需要细节？→ 读 ~/cc_project/1_DryingKinetics/project.md
        │
        ▼
开工
```

### 新建项目时

1. 找到 `~/cc_project/` 下最大编号 N
2. 创建 `N+1_项目名/project.md`，写入完整细节
3. Memory 里只建一个 3 行指针文件

### 跨平台

- 路径统一用 `/`（Windows / macOS / Linux 通用）
- `~/` 在 Windows 上自动映射为 `C:\Users\<用户名>\`

### 要求

- Claude Code（任何版本）
- 不需要额外依赖，纯规则定义

---

## English

### What is this

Claude Code's memory system loads **every** project-type memory on **every** conversation — even the ones irrelevant to your current task. Raw data, parameter tables, and file paths from Project A silently consume tokens while you work on Project B.

**cc-memory-manage** splits project memory into two layers:

| Layer | Location | Content | Loaded |
|-------|----------|---------|--------|
| **Pointer** | Memory system | Archive path + file location + one-line conclusion (~200 bytes) | Every session |
| **Archive** | `~/cc_project/N_ProjectName/project.md` | Full details (data, methods, results) | On demand |

Memory stores a table of contents. Details stay on disk and load only when needed.

### Result

A typical project memory shrinks from ~1.5 KB to ~300 bytes — **75-80% token savings**. The more projects you have, the bigger the win.

### Install

```bash
git clone https://github.com/1261251607/cc-memory-manage.git ~/.claude/skills/cc_memory_manage
```

Restart Claude Code. Trigger with `/cc_memory_manage` or say "organize my project memories."

### Custom archive path

```bash
export CC_PROJECT_ARCHIVE="/your/custom/path"
```

Defaults to `~/cc_project/` if not set.

### v2.1.0 — Gate Rule

**Problem found**: v2.0's self-trigger relied on the model "noticing" trigger conditions in the skill description — but this is inherently unreliable in long conversations. In real-world testing, with 15 skills active, the model focused on complex debugging (e.g. WebSocket connection issues) wrote memory files directly without invoking the skill, bypassing the 3-line-pointer rule entirely.

**Fix**: Added a `GATE RULE` block at the top of SKILL.md — file-path-based triggering:

- Any write/edit to paths containing `memory/`, `auto-memory`, or `cc_project/` MUST invoke this skill first
- Replaces semantic detection ("was a feature shipped?", "how many exchanges?") with concrete path matching
- Format: "This is not a suggestion" + explicit consequences ("you will violate the 3-line-pointer rule")

**Why path-based triggering is more reliable**: The model checks file paths before every Write/Edit call; path matching is string-level, unaffected by conversation length or context crowding.

### v2.0 — Proactive detection

v2.0 adds **self-triggering intelligence**. Claude now proposes archiving automatically when:

| Signal | Condition | Action |
|---|---|---|
| **A — Feature shipped** | A commit/push adds new capabilities or reveals a non-obvious pitfall | Auto-propose archiving |
| **B — Knowledge built up** | 4+ substantive back-and-forth exchanges with code changes on the same project | Review → propose archiving |
| **C — "Remember this"** | User says "remember this" / "don't forget" / "last time" | Archive immediately |

v2.0 SKILL.md is **136 lines, ~1,290 tokens** (smallest user skill), with only ~50 tokens resident in context.

### Workflow

```
You say "continue working on the drying kinetics"
        │
        ▼
Scan memory index → find 3-line pointer
        │
        ▼
Need details? → Read ~/cc_project/1_DryingKinetics/project.md
        │
        ▼
Start working
```

### Creating a new project

1. Find the highest N under `~/cc_project/`
2. Create `N+1_ProjectName/project.md` with full details
3. Create a 3-line pointer in the memory system

### Cross-platform

- All paths use `/` (works on Windows, macOS, Linux)
- `~/` auto-resolves to the user home directory on all platforms

### Requirements

- Claude Code (any version)
- Zero dependencies — this is a rule definition, not executable code

---

## License

MIT
