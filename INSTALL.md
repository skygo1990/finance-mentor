# 安装与使用指南

---

## 适用环境

本 skill 兼容任何支持 **SKILL.md 格式** 的 AI Agent 系统：

- **Cursor**（IDE 内置 AI / cmd+L 对话）
- **Claude Code**（CLI）
- **Anthropic Claude Desktop**（如果开启 skills 功能）
- **任何加载 `~/.cursor/skills/` 或 `~/.claude/skills/` 的 AI 工具**

---

## 方式一：Git Clone（推荐，可后续同步更新）

### Cursor 全局安装（所有项目可用）

```bash
mkdir -p ~/.cursor/skills/
git clone git@github.com:skygo1990/finance-mentor.git ~/.cursor/skills/finance-mentor
```

或者 HTTPS：

```bash
git clone https://github.com/skygo1990/finance-mentor.git ~/.cursor/skills/finance-mentor
```

### Cursor 项目级安装（仅本项目可用）

```bash
cd <your-project>
mkdir -p .cursor/skills/
git clone git@github.com:skygo1990/finance-mentor.git .cursor/skills/finance-mentor
```

### Claude Code

```bash
mkdir -p ~/.claude/skills/
git clone git@github.com:skygo1990/finance-mentor.git ~/.claude/skills/finance-mentor
```

---

## 方式二：下载 ZIP（无 git 用户）

1. 访问 https://github.com/skygo1990/finance-mentor
2. 点击 `Code` → `Download ZIP`
3. 解压后，把整个 `finance-mentor` 目录放到你的 skills 目录：
   - Cursor：`~/.cursor/skills/finance-mentor/`
   - Claude Code：`~/.claude/skills/finance-mentor/`

---

## 验证安装

打开 Cursor 或 Claude Code 任意对话，输入：

> 启动 finance-mentor，做入学诊断

如果 AI 开始引导你做 10 题入学诊断，安装成功。
如果 AI 没反应，检查：
- skills 目录路径是否正确
- SKILL.md 文件是否在 `finance-mentor/` 根目录（不是子目录）
- 重启 IDE / CLI

---

## 多设备同步方案

如果你在多台设备（家里 + 公司 + 笔记本）都想用这个 skill，并保持**学习进度同步**，有几种方案：

### 方案 A：只同步代码，不同步 state（最简单）

每台设备 git clone 一份，**学习进度只在主力设备维护**。
副设备只用来"激活 skill 学概念"，但产出物和进度记录都在主力设备。

### 方案 B：iCloud / Dropbox 同步整个目录

```bash
# 以 iCloud 为例（macOS）
mv ~/.cursor/skills/finance-mentor ~/Library/Mobile\ Documents/com~apple~CloudDocs/skills/finance-mentor
ln -s ~/Library/Mobile\ Documents/com~apple~CloudDocs/skills/finance-mentor ~/.cursor/skills/finance-mentor
```

其他设备做同样的软链接，所有 `state/` 数据自动同步。

### 方案 C：另起一个 private GitHub repo 存学习数据

```bash
cd ~/.cursor/skills/finance-mentor
# 在 GitHub 创建一个 private repo: my-finance-progress
cd state
git init
git remote add origin git@github.com:skygo1990/my-finance-progress.git
git add .
git commit -m "initial state"
git push -u origin main
```

各设备的 state/ 单独 git pull/push 同步。

---

## 更新 skill

如果 finance-mentor 仓库有新版本：

```bash
cd ~/.cursor/skills/finance-mentor
# 暂存你的本地修改（如果有）
git stash
# 拉取最新
git pull
# 恢复本地修改
git stash pop
```

**注意**：`state/progress.md` 默认会被 .gitignore 排除，所以拉取更新时不会冲突。

---

## 卸载

```bash
rm -rf ~/.cursor/skills/finance-mentor
```

如果你之前做了 iCloud / Dropbox 同步，记得也清理：

```bash
rm -rf ~/Library/Mobile\ Documents/com~apple~CloudDocs/skills/finance-mentor
```

---

## 常见问题

### Q: AI 不响应触发词怎么办？

A: 几个排查步骤：
1. 确认 SKILL.md 在 `finance-mentor/` 根目录
2. 重启 Cursor / Claude Code
3. 直接说更明确的话："读取 finance-mentor 这个 skill 并启动"
4. 检查 SKILL.md 第一行的 frontmatter 完整（`---name: finance-mentor---`）

### Q: 我能不能自己修改 skill 内容？

A: 当然可以。Fork 这个 repo，按你的需求修改。常见自定义：
- 调整 Level 的时长
- 修改风控红线的阈值
- 增加你关注的特定行业的概念
- 翻译成其他语言

### Q: state/progress.md 会同步到 GitHub 吗？

A: **空模板会**，**你填的内容默认不会**。`.gitignore` 已经配置为：保留 `state/progress.md` 模板，排除其他 state/ 下文件。
如果你 fork 后想推个人进度，请仔细检查 `.gitignore` 设置，确保不暴露隐私数据。

### Q: 我可以用这个 skill 直接给我推荐股票吗？

A: **不可以，这是设计的一部分**。
本 skill 永远不给具体买卖建议。如果你想要"推荐股票"的 AI，请用其他工具——本 skill 的目标是让你**不再需要别人推荐**。

### Q: 我已经是有经验的投资者，能跳过 L0-L2 吗？

A: 可以试，但有条件。激活后说："我已经有 X 年经验，能不能从 L3 开始"。AI 会用 L0-L2 的入学诊断检验你的真实水平。**讲不清基础概念的人没资格做主动投资**——不管你做了多少年。
