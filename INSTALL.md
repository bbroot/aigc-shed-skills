# 安装说明 · aigc-shed v3.1.0

本技能遵循通用的 **Agent Skills** 规范：根目录 `SKILL.md` + YAML frontmatter，可选 `scripts/` `references/` `assets/`。frontmatter 的 `name` 必须与安装目录名一致（本技能为 `aigc-shed`）。同一份源码可安装到下表各 Agent，**无需修改内容**。

> ⚠️ 安装时请复制**整个技能目录**，不要只复制 `SKILL.md`，否则 `references/`、`assets/` 会缺失导致功能不可用。
> ⚠️ 目录层级必须是 `skills/aigc-shed/SKILL.md`；仓库名虽为 `aigc-shed-skills`，但安装目录名是 `aigc-shed`，不要混用。
> 装完后**新开一个对话**才会加载技能（技能元数据在会话开始时注入）。

## 方式速查

| Agent | 安装方式 | 用户级目录（所有项目可用） | 项目级目录（仅当前项目） |
|---|---|---|---|
| **WorkBuddy** | 图形界面导入 ZIP，或直接放目录 | `~/.workbuddy/skills/aigc-shed/` | `<项目>/.workbuddy/skills/aigc-shed/` |
| **Claude Code** | 直接放目录 | `~/.claude/skills/aigc-shed/` | `<项目>/.claude/skills/aigc-shed/` |
| **CodeBuddy Code** | 直接放目录 | `~/.codebuddy/skills/aigc-shed/` | `<项目>/.codebuddy/skills/aigc-shed/` |
| **Cursor** | 直接放目录 | `~/.cursor/skills/aigc-shed/` 或 `~/.agents/skills/aigc-shed/` | `<项目>/.cursor/skills/aigc-shed/` 或 `<项目>/.agents/skills/aigc-shed/` |
| **豆包工作 / 其他兼容 Agent** | 客户端上传文件夹或 ZIP | `~/.agents/skills/aigc-shed/` | `<项目>/.agents/skills/aigc-shed/` |

## 各平台步骤

### 1. WorkBuddy

- **推荐（图形界面）**：设置 → 技能 → 添加技能 → 上传技能包，选择本仓库 Release 中的 `aigc-shed-v3.1.0.zip`。
- **命令行**：

```bash
mkdir -p ~/.workbuddy/skills
git clone https://github.com/bbroot/aigc-shed-skills.git ~/.workbuddy/skills/aigc-shed
# 或复制本地目录：cp -R . ~/.workbuddy/skills/aigc-shed
```

- 项目级：放到 `<项目>/.workbuddy/skills/aigc-shed/`，随仓库提交即可团队共享。
- 调用：新对话中直接说需求自动触发，或用 `@aigc-shed` 显式调用。

### 2. Claude Code

```bash
mkdir -p ~/.claude/skills
cp -R . ~/.claude/skills/aigc-shed

# 项目级（随仓库提交，团队共享）
mkdir -p <项目>/.claude/skills && cp -R . <项目>/.claude/skills/aigc-shed
```

会话启动时自动加载；也可在对话中用 `/aigc-shed` 显式调用。

### 3. CodeBuddy Code

```bash
mkdir -p ~/.codebuddy/skills
cp -R . ~/.codebuddy/skills/aigc-shed

# 项目级
mkdir -p <项目>/.codebuddy/skills && cp -R . <项目>/.codebuddy/skills/aigc-shed
```

CodeBuddy Code 扫描用户级 `~/.codebuddy/skills/` 与项目级 `.codebuddy/skills/`。

### 4. Cursor

```bash
mkdir -p ~/.cursor/skills
cp -R . ~/.cursor/skills/aigc-shed

# 或使用通用 agents 目录
mkdir -p ~/.agents/skills && cp -R . ~/.agents/skills/aigc-shed
```

Cursor 同时扫描 `.cursor/skills/`、`.agents/skills/`，并兼容 `.claude/skills/`。项目级放到 `<项目>/.cursor/skills/aigc-shed/`。输入 `/aigc-shed` 调用。

### 5. 豆包工作 / 其他兼容 Agent

客户端「技能」页 →「+ 添加」→「上传技能」，选择整个文件夹或 Release ZIP。要求压缩包根目录有 `SKILL.md`，且 YAML 含 `name` / `description`——本技能已满足。若某 Agent 仅接受单个 Markdown 作为技能正文，请把 `SKILL.md` 作为正文导入，`references/`、`assets/` 作为附件或工作区文件一并上传。

## 用 Release ZIP 安装（跨 Agent 通用）

Release 附件 `aigc-shed-v3.1.0.zip` 内部结构：

```
aigc-shed/
├── SKILL.md
├── README.md
├── README_EN.md
├── references/
├── assets/
└── evolution/
```

解压后把整个 `aigc-shed/` 目录放进上面任一 Agent 的 skills 目录，**不要**再套一层同名目录。

## 环境变量（可选）

本技能为跨平台设计，可用环境变量覆盖默认路径：

(本技能无脚本与必须环境变量；evolution/ 为自进化数据。)
- `AGENT_SKILLS_DIR`：本技能所在的 skills 根目录（供跨技能调用定位，如 `~/.workbuddy/skills`）。

## 验证安装

```bash
# 1. 确认目录结构完整
ls <agent-skills-dir>/aigc-shed/SKILL.md
# 2. 基础自检
test -f SKILL.md && echo OK
```

## 来源与版本

- 上游：https://github.com/bbroot/aigc-shed-skills
- 当前版本：**v3.1.0**（详见 SKILL.md frontmatter 的 `version` 字段）
- 许可证：见仓库 LICENSE（若有）
