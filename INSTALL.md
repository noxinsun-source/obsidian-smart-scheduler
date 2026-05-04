# 📦 Installation Guide

**Get up and running in < 10 minutes**

[English](#english) | [中文](#中文)

---

## English

### Prerequisites

Before starting, ensure you have:
- ✅ Obsidian installed (v1.5+)
- ✅ macOS (for iOS Calendar sync via AppleScript)
- ✅ iPhone with Calendar app
- ✅ These Obsidian plugins enabled:
  - **Dataview** (for task queries)
  - **Tracker** (for habit charts)
  - **Calendar** or **Heatmap** (for visualizations)

### Step 1: Copy Template Files

1. Open your Obsidian vault in Finder
2. Navigate to `07.个人/` folder (create if doesn't exist)
3. Copy the `🗓️ 日常助手` folder from `templates/` in this repo
4. Paste into `07.个人/`

Your structure should look like:
```
Vault Root/
├── 07.个人/
│   └── 🗓️ 日常助手/
│       ├── 00_助手总面板.md
│       ├── 01_任务_OneDay.md
│       ├── 02_任务_短期.md
│       ├── 03_任务_长期.md
│       └── 04_日常习惯.md
```

### Step 2: Copy Skill File

1. In Obsidian, press `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`) to open Command Palette
2. Type "Open vault folder in explorer"
3. Navigate to `.claude/skills/`
4. Create folder `daily-assistant` if it doesn't exist
5. Copy `SKILL.md` from this repo into `.claude/skills/daily-assistant/`

Your structure should look like:
```
Vault Root/
├── .claude/
│   └── skills/
│       └── daily-assistant/
│           └── SKILL.md
```

### Step 3: Configure iOS Calendar (macOS)

1. Open **System Settings** → **Calendar**
2. Identify your calendar name (e.g., "科研学习" or "Personal")
3. Open `SKILL.md` in your editor
4. Find this line:
   ```applescript
   property targetCalendar : "科研学习"
   ```
5. Replace `"科研学习"` with your actual calendar name
6. Save the file

### Step 4: Test the System

1. In Obsidian, open `07.个人/🗓️ 日常助手/00_助手总面板.md`
2. Check that Dataview queries render (you should see task lists)
3. In Command Palette, search for `/daily-assistant`
4. Type: `/daily-assistant` and press Enter
5. A prompt should appear asking for scheduling mode
6. Select "Hybrid" mode
7. System should generate today's schedule
8. **Confirm** the schedule
9. Check iOS Calendar for new events (should sync within 5 seconds)

### Step 5: Quick Add a Test Task

1. In Obsidian, run: `/daily-assistant 记一下 测试任务：明天上午学习`
2. Open `01_任务_OneDay.md` 
3. You should see the new task added automatically

### 🎉 Success!

If all above steps work, you're ready to use Daily Assistant!

### Troubleshooting

**Problem: Dataview queries show "No results"**
- Solution: Make sure you have `[[folder/file.md]]` style wiki-links in your task files
- The Dataview queries look for specific fields like `截止`, `优先级`, etc.

**Problem: iOS Calendar events don't appear**
- Solution 1: Check that your calendar name in `SKILL.md` is correct
- Solution 2: Check macOS > System Settings > Privacy > Automation that Obsidian has permission
- Solution 3: Try manually running the AppleScript to debug

**Problem: AppleScript errors**
```
Open Terminal
cd /Users/USERNAME/Documents/Obsidian\ Vault/.claude/skills/daily-assistant/
osascript SKILL.md
```

**Problem: Plugin not found for Dataview**
- Solution: Install from Obsidian Settings > Community Plugins > Search "Dataview"

---

## 中文

### 前置要求

确保已准备好：
- ✅ Obsidian 已安装（v1.5+）
- ✅ macOS 系统（iOS 日历 AppleScript 支持）
- ✅ iPhone 手机（系统日历应用）
- ✅ 以下 Obsidian 插件已启用：
  - **Dataview**（任务查询）
  - **Tracker**（习惯图表）
  - **Calendar** 或 **Heatmap**（可视化）

### 步骤 1：复制模板文件

1. 在 Finder 中打开 Obsidian vault 文件夹
2. 导航到 `07.个人/` 文件夹（如不存在则创建）
3. 从本 repo 的 `templates/` 复制 `🗓️ 日常助手` 文件夹
4. 粘贴到 `07.个人/` 下

最终结构应为：
```
Vault 根目录/
├── 07.个人/
│   └── 🗓️ 日常助手/
│       ├── 00_助手总面板.md
│       ├── 01_任务_OneDay.md
│       ├── 02_任务_短期.md
│       ├── 03_任务_长期.md
│       └── 04_日常习惯.md
```

### 步骤 2：复制 Skill 文件

1. 在 Obsidian 中按 `Cmd+Shift+P` 打开命令面板
2. 搜索"打开 vault 文件夹"
3. 导航到 `.claude/skills/`
4. 创建 `daily-assistant` 文件夹（如不存在）
5. 从本 repo 复制 `SKILL.md` 到 `.claude/skills/daily-assistant/`

结构应为：
```
Vault 根目录/
├── .claude/
│   └── skills/
│       └── daily-assistant/
│           └── SKILL.md
```

### 步骤 3：配置 iOS 日历（macOS）

1. 打开**系统设置** → **日历**
2. 找到你的日历名（如"科研学习"或"个人"）
3. 用编辑器打开 `SKILL.md`
4. 找到这一行：
   ```applescript
   property targetCalendar : "科研学习"
   ```
5. 将 `"科研学习"` 替换为你的实际日历名
6. 保存文件

### 步骤 4：测试系统

1. 在 Obsidian 中打开 `07.个人/🗓️ 日常助手/00_助手总面板.md`
2. 检查 Dataview 查询是否正确渲染（应显示任务列表）
3. 打开命令面板，搜索 `/daily-assistant`
4. 输入：`/daily-assistant` 并回车
5. 出现排程模式提示
6. 选择"混合"模式
7. 系统生成今日日程
8. **确认**日程
9. 检查 iPhone 日历（5 秒内应同步）

### 步骤 5：快速添加测试任务

1. 在 Obsidian 中运行：`/daily-assistant 记一下 测试任务：明天上午学习`
2. 打开 `01_任务_OneDay.md`
3. 应该能看到新增的任务

### 🎉 成功！

如果以上步骤全部成功，你已可以使用日常助手了！

### 故障排除

**问题：Dataview 查询显示"无结果"**
- 方案：确保任务文件中使用了 `[[folder/file.md]]` 形式的 Wiki 链接
- Dataview 会查询特定字段如 `截止`、`优先级` 等

**问题：iOS 日历没有收到事件**
- 方案 1：检查 `SKILL.md` 中的日历名是否正确
- 方案 2：检查 macOS > 系统设置 > 隐私 > 自动化，Obsidian 是否有权限
- 方案 3：手动运行 AppleScript 进行调试

**问题：AppleScript 报错**
```
打开终端
cd /Users/用户名/Documents/Obsidian\ Vault/.claude/skills/daily-assistant/
osascript SKILL.md
```

**问题：找不到 Dataview 插件**
- 方案：打开 Obsidian 设置 > 社区插件 > 搜索"Dataview"并安装

---

**需要更多帮助？** 查看 [docs/](docs/) 中的详细指南或提交 Issue。
