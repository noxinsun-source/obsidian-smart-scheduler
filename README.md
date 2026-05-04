<!-- 项目封面 -->

<div align="center">

# 📱 Obsidian Smart Scheduler

<img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" alt="Version">
<img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
<img src="https://img.shields.io/badge/Platform-macOS%20%7C%20iOS-brightgreen?style=flat-square" alt="Platform">
<img src="https://img.shields.io/badge/Language-Markdown%20%7C%20AppleScript-orange?style=flat-square" alt="Language">

**🎯 Obsidian + iPhone 无缝日程管理系统**

*智能排程 × iOS 日历同步 × 任务可视化*

[📖 中文文档](#中文说明) • [English](#english-readme) • [💻 快速开始](#快速开始) • [🎥 演示](#演示)

---

</div>

## 🌟 核心特性（一图胜千言）

```
┌─────────────────────────────────────────────────────────────┐
│  📋 4类任务管理      🧠 3种智能排程      📱 iOS日历同步    │
│  ─────────────────  ─────────────────  ─────────────────    │
│  • 今明两天         • 工作模式(80:20)  • AppleScript原生    │
│  • 3-7天规划        • 休闲模式(30:70)  • iCloud自动同步    │
│  • 月级目标         • 混合模式(60:40)  • 智能提醒(10/30分) │
│  • 周期习惯         • 能量感知排程     • 无需第三方应用    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  📊 7+种可视化       🤖 智能特性         ⚙️ 零配置开始     │
│  ─────────────────  ─────────────────  ─────────────────    │
│  • 热力图完成度     • 自动任务分类     • 开箱即用         │
│  • Dataview查询     • 能量感知调度     • 一键同步日历     │
│  • Tracker图表      • 餐点智能提醒     • 无需外部工具     │
│  • 项目日历视图     • 习惯堆叠建议     • 完全离线可用     │
└─────────────────────────────────────────────────────────────┘
```

---

## 📈 项目亮点

| 🎯 | 内容 | 说明 |
|:---:|:---|:---|
| ⚡ | **3秒开始排程** | 打开Obsidian → 一条命令 → 日历同步 |
| 🎨 | **美观仪表板** | 热力图 + 周复盘 + 时间统计，开箱即用 |
| 🧠 | **3种排程模式** | 工作/休闲/混合，自适应你的节奏 |
| 📱 | **原生iOS集成** | AppleScript直接控制系统日历，无需越狱 |
| 📊 | **智能可视化** | Heatmap热力图，看一眼就知道完成度 |
| 🤖 | **自动分类任务** | 输入"明天上午"自动分类，无需手动 |
| 💪 | **能量感知** | 早晨→难任务，下午→习惯，符合人体节律 |
| 🍽️ | **餐点提醒** | 提前30分钟提醒，给你时间点外卖 |
| 📚 | **3600+行文档** | 中英双语，10分钟即可上手 |
| 🎁 | **MIT开源** | 完全免费，可修改、可分享 |

---

## 🚀 快速开始

### ⏱️ 30秒体验

```bash
# 1️⃣ 在 Obsidian 中输入（已自动激活）
/daily-assistant

# 2️⃣ 选择模式
→ 工作 🧠 | 休闲 🌿 | 混合 🔀

# 3️⃣ 确认日程
✅ 已同步到 iPhone 日历

# ⏱️ 耗时：3秒
```

### 📦 安装（10分钟）

详见 **[INSTALL.md](INSTALL.md)** — 完整的中英文安装指南

**前置要求**:
- ✅ Obsidian (v1.5+)
- ✅ macOS (Monterey 12+)
- ✅ iPhone 系统日历
- ✅ Obsidian 插件：Dataview, Tracker, Calendar/Heatmap

---

## 🎯 功能完整图

```
┌──────────────────────────────────────────────────────────────────┐
│                     🎛️ Obsidian Smart Scheduler                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📋 任务管理引擎              🧠 智能排程引擎                    │
│  ├─ OneDay (今/明)           ├─ 工作模式 🧠                      │
│  ├─ Short-term (3-7天)       ├─ 休闲模式 🌿                      │
│  ├─ Long-term (月+)          └─ 混合模式 🔀                      │
│  └─ Habits (每周)                                               │
│                                                                  │
│  📱 iOS日历同步               📊 可视化仪表板                    │
│  ├─ AppleScript原生          ├─ 热力图 (12周)                    │
│  ├─ iCloud自动              ├─ Dataview查询                    │
│  ├─ 智能提醒                 ├─ Tracker图表                     │
│  └─ 冲突检测                 ├─ 周复盘表                        │
│                              └─ 项目日历视图                    │
│                                                                  │
│  🤖 自动化特性               ⚙️ 配置管理                       │
│  ├─ 任务自动分类              ├─ 日历名自定义                    │
│  ├─ 能量感知调度              ├─ 提醒时间设置                    │
│  ├─ 餐点智能提醒              └─ 习惯快速添加                    │
│  └─ 习惯堆叠建议                                               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📊 业务流程图

```
用户输入任务              自动分类            智能排程           iOS同步
   ↓                      ↓                  ↓                 ↓
"明天上午           →  OneDay任务    →  混合模式    →  iPhone日历
准备面试"              自动识别          生成日程         (5秒)
                    关键词
                  (今天/这周/以后)
                      ↓
                    ✅ 写入
                  01_任务_OneDay.md


仪表板查看              数据聚合            可视化渲染
   ↓                      ↓                  ↓
打开总面板    →   从4个任务文件   →   热力图/表格/图表
             读取任务数据              实时展示进度
```

---

## 🎨 三种排程模式详解

### 🧠 工作模式 (Work Mode)
```
时间分配: 09:00-21:00
配置:     80% 工作 : 20% 习惯 (max 2个轻度)
场景:     项目冲刺、面试准备、深度学习

┌─────────────────────────────────────┐
│ 09:00-12:00 │ OneDay优先 (脑力巅峰) │ 3h
├─────────────────────────────────────┤
│ 13:00-17:00 │ 短期+1个轻习惯        │ 4h
├─────────────────────────────────────┤
│ 18:30-21:00 │ 项目工作/面试准备     │ 2.5h
└─────────────────────────────────────┘
💪 最适合: 截止紧迫、需要深度专注
```

### 🌿 休闲模式 (Leisure Mode)
```
时间分配: 10:00-22:00
配置:     30% 工作 : 70% 习惯 (3-4个优先)
场景:     周末、恢复日、身心调整

┌─────────────────────────────────────┐
│ 10:00-12:00 │ 轻习惯 (瑜伽/冥想)    │ 2h
├─────────────────────────────────────┤
│ 13:30-18:00 │ 主习惯 (合唱/舞蹈)    │ 4.5h
├─────────────────────────────────────┤
│ 18:30-22:00 │ 看书/娱乐/放松        │ 3.5h
└─────────────────────────────────────┘
🌸 最适合: 需要恢复、放松身心、享受生活
```

### 🔀 混合模式 (Hybrid Mode) ⭐ 推荐日常使用
```
时间分配: 09:00-21:00
配置:     60% 工作 : 40% 习惯 (2-3个)
场景:     常规工作日、日常节奏

┌─────────────────────────────────────┐
│ 09:00-12:00 │ 1个核心工作任务        │ 3h
├─────────────────────────────────────┤
│ 13:00-18:00 │ 习惯+短期任务         │ 5h
├─────────────────────────────────────┤
│ 18:30-21:00 │ 项目/学习/准备        │ 2.5h
└─────────────────────────────────────┘
⚡ 最适合: 日常工作日、效率+身心平衡
```

---

## 📚 完整功能清单

### 📋 任务管理功能
- ✅ **OneDay 任务** — 今/明两天的高优先级任务
- ✅ **Short-term 任务** — 3-7天内的周级规划
- ✅ **Long-term 任务** — 月级或更长期的目标
- ✅ **Daily Habits** — 每周固定的习惯活动
- ✅ **自动分类** — 根据关键词自动归档任务
- ✅ **优先级标记** — ⏫高 / 🟡中 / ⬇️低
- ✅ **进度追踪** — ⬜待做 / 🔄进行中 / ✅已完成

### 🧠 智能排程功能
- ✅ **3种排程模式** — 工作/休闲/混合自由切换
- ✅ **能量感知调度** — 早晨→难任务，下午→习惯
- ✅ **时间段优化** — 自动分配上午/下午/晚间
- ✅ **冲突检测** — 防止时间重叠
- ✅ **灵活调整** — 生成后可手动编辑确认

### 📱 iOS日历集成
- ✅ **原生AppleScript** — 无需第三方应用
- ✅ **iCloud自动同步** — 实时更新到iPhone
- ✅ **智能提醒** — 任务10分钟前，餐点30分钟前
- ✅ **日期独立** — 每日生成独立日程，无冲突
- ✅ **事件保护** — 保留其他日历中的事件

### 📊 可视化功能
- ✅ **热力图** — 12周完成度一目了然
- ✅ **Dataview查询** — 任务自动筛选与排序
- ✅ **Tracker图表** — 习惯完成率柱/饼/线图
- ✅ **周复盘表** — 7天总结与进度回顾
- ✅ **项目日历** — 月历视图显示重要日期
- ✅ **时间统计** — 工作/学习/习惯时间分配

### 🤖 智能特性
- ✅ **快速添加** — `/daily-assistant 记一下 任务描述`
- ✅ **关键词识别** — "明天"→OneDay，"这周"→Short-term
- ✅ **餐点智能** — 午晚餐提前30分钟提醒，方便点餐
- ✅ **习惯堆叠** — 建议在现有习惯后添加新习惯
- ✅ **能量曲线** — 根据脑力需求动态安排任务

### ⚙️ 配置与定制
- ✅ **日历名自定义** — 支持任何iOS日历
- ✅ **提醒时间设置** — 任务/餐点提醒自定义
- ✅ **工作时间范围** — 灵活调整排程时段
- ✅ **习惯快速添加** — 表格中添加新行即可
- ✅ **零配置开始** — 默认配置开箱即用

---

## 📸 使用场景

### 场景1：工作日晨间排程（3秒）
```
8:55 AM: 打开 Obsidian
8:56 AM: /daily-assistant
8:57 AM: 选择"混合"模式 → 确认
8:58 AM: iPhone 日历已同步 ✅
        • 09:00 完成代码review (OneDay)
        • 13:00 学习RAG框架 (Short-term)
        • 15:00 练字30分钟 (Habit)
        • 18:30 项目工作 (Project)
        🔔 每个任务提前10分钟提醒
```

### 场景2：快速添加任务（5秒）
```
用户: /daily-assistant 记一下 明天上午准备面试

系统:
  ✓ 识别关键词: "明天"、"上午"
  ✓ 自动分类: OneDay 任务
  ✓ 写入文件: 01_任务_OneDay.md
  ✓ 显示确认: "任务已添加 ✅"

结果: 下次 /daily-assistant 时自动包含此任务
```

### 场景3：周末休闲排程（1分钟）
```
10:00 AM: /daily-assistant
         → 选择"休闲"模式
         → 系统生成:
           10:00 瑜伽 (Habit)
           13:30 合唱团排练 (Habit)
           15:00 舞蹈练习 (Habit)
           18:30 看书 (Relaxation)
```

---

## 💡 与其他工具的对比

| 特性 | Smart Scheduler | Todoist | Notion | Apple Calendar |
|:---:|:---:|:---:|:---:|:---:|
| **Obsidian 原生** | ✅ | ❌ | ⚠️ 需插件 | ❌ |
| **iOS 原生日历** | ✅ | ❌ | ⚠️ 需同步 | ✅ |
| **三种排程模式** | ✅ | ❌ | ❌ | ❌ |
| **能量感知调度** | ✅ | ❌ | ❌ | ❌ |
| **热力图完成度** | ✅ | ✅ | ✅ | ❌ |
| **完全离线** | ✅ | ❌ | ⚠️ 需网络 | ✅ |
| **中英双语** | ✅ | ❌ | ⚠️ 依赖翻译 | ⚠️ |
| **MIT 开源** | ✅ | ❌ | ❌ | ❌ |
| **零外部依赖** | ✅ | ❌ | ❌ | ✅ |
| **自动分类任务** | ✅ | ⚠️ 需配置 | ⚠️ 需配置 | ❌ |

---

## 📖 中文说明

### 核心工作流

```
每天早上 (09:00)
    ↓
打开 Obsidian
    ↓
输入: /daily-assistant
    ↓
选择模式: 工作 🧠 | 休闲 🌿 | 混合 🔀
    ↓
系统生成日程表
    ↓
查看任务分配，确认
    ↓
✅ 自动写入 iPhone 日历
    ↓
全天按日程进行
    ↓
晚上更新任务状态
    ↓
周五进行周复盘
```

### 安装步骤

**5分钟快速安装**:

1. **复制文件** → `07.个人/🗓️ 日常助手/` 文件夹
2. **复制SKILL** → `.claude/skills/daily-assistant/SKILL.md`
3. **配置日历** → 更新 SKILL.md 中的日历名
4. **测试运行** → `/daily-assistant` → 选择模式 → 确认

👉 详见 **[INSTALL.md](INSTALL.md)**

### 使用技巧

**💡 快速命令**:
```
/daily-assistant                     ← 今日排程
/daily-assistant prepare for tomorrow ← 明日排程
/daily-assistant 记一下 任务描述      ← 快速添加
```

**📝 最佳实践**:
- 工作日用"混合"模式（日常推荐）
- 周末用"休闲"模式（放松恢复）
- 项目冲刺用"工作"模式（深度专注）
- 每周五进行复盘（看热力图）
- 定期更新 `04_日常习惯.md` 中的频率

---

## 🎥 演示

### 演示1：3秒生成日程
```
❯ /daily-assistant
  选择模式: 混合 🔀
  
  ✅ 生成日程 (09:00-21:00)
  
  | 时间 | 任务 | 优先级 |
  |------|------|--------|
  | 9:00 | 完成PR review | ⏫ |
  | 13:00| RAG论文阅读 | 🟡 |
  | 15:00| 练字 | ⬇️ |
  | 18:30| 项目工作 | ⏫ |
  
  确认写入iOS日历? (Y/n)
  
  ✅ 已同步 4 个事件
```

### 演示2：热力图完成度
```
打开 00_助手总面板.md

🔥 完成热力图 (过去12周)
┌──────────────────────────┐
│ ░░▓▓▓░░▓▓▓▓▓░░░▓▓▓▓░░░░ │ Week 1
│ ░▓▓▓▓▓░▓▓▓▓▓▓░▓▓▓▓▓░░░░ │ Week 2
│ ▓▓▓▓▓▓▓▓▓▓▓▓░▓▓▓▓▓▓▓░░░ │ Week 3
│ ░░░░░░░░░░░░░░░░░░░░░░░░ │ ...
└──────────────────────────┘
```

---

## 📚 完整文档

| 文档 | 内容 | 耗时 |
|:---:|:---|:---:|
| [README](README.md) | 项目介绍与快速开始 | 5分钟 |
| [INSTALL.md](INSTALL.md) | 详细安装指南 | 10分钟 |
| [docs/usage-guide.md](docs/usage-guide.md) | 日常使用手册 | 15分钟 |
| [docs/schedule-modes.md](docs/schedule-modes.md) | 三种模式深解 | 20分钟 |
| [docs/ios-calendar-setup.md](docs/ios-calendar-setup.md) | iOS日历配置 | 10分钟 |
| [skills/daily-assistant/SKILL.md](skills/daily-assistant/SKILL.md) | 完整技术实现 | 30分钟 |

---

## 🔧 系统要求

- ✅ **Obsidian** v1.5+
- ✅ **macOS** Monterey 12+ (AppleScript支持)
- ✅ **iPhone** 系统日历
- ✅ **插件**: Dataview, Tracker, Calendar/Heatmap

---

## 📄 许可证

MIT License — 完全开源，可自由使用、修改、分享

---

## 🤝 反馈与支持

- 📖 查看 [docs/](docs/) 获取详细指南
- 🐛 在 GitHub Issues 报告问题
- 💡 提交 Pull Request 贡献改进

---

## 🎯 路线图 (v1.1+)

- 🔮 支持 Android Calendar 同步
- 🔮 AI 智能任务推荐
- 🔮 Team 团队协作模式
- 🔮 Telegram Bot 快速添加
- 🔮 生成周报/月报

---

<div align="center">

**Made with ❤️ for Obsidian Lovers**

⭐ 如果觉得有帮助，请给个 Star！

[立即开始](INSTALL.md) • [查看演示](#演示) • [问题反馈](../../issues)

</div>

---

# English README

## 🌟 Core Features at a Glance

**Obsidian Smart Scheduler** is a powerful all-in-one daily planning system that seamlessly integrates Obsidian task management with iPhone Calendar.

### Key Capabilities
- 📋 **4 Task Types**: OneDay, Short-term, Long-term, Habits
- 🧠 **3 Smart Modes**: Work (80:20), Leisure (30:70), Hybrid (60:40)
- 📱 **Native iOS Sync**: AppleScript + iCloud, no 3rd-party tools
- 📊 **7+ Visualizations**: Heatmap, Dataview, Tracker charts, Calendar
- 🤖 **Auto-categorize**: Intelligent task routing by keywords
- ⚡ **3-second Setup**: Open Obsidian → One command → iPhone sync

---

## 🚀 Quick Start (30 seconds)

```bash
# 1️⃣ In Obsidian
/daily-assistant

# 2️⃣ Choose mode
→ Work 🧠 | Leisure 🌿 | Hybrid 🔀

# 3️⃣ Confirm
✅ Synced to iPhone Calendar

⏱️ Total: 3 seconds
```

Full setup guide: **[INSTALL.md](INSTALL.md)** (10 minutes)

---

## 📊 Complete Feature Matrix

### Task Management
- ✅ OneDay (Today/Tomorrow) — High priority
- ✅ Short-term (3-7 days) — Weekly planning
- ✅ Long-term (Monthly+) — Goal tracking
- ✅ Daily Habits — Recurring activities
- ✅ Auto-categorize — Keywords-based routing
- ✅ Priority levels — ⏫ High / 🟡 Medium / ⬇️ Low
- ✅ Progress tracking — ⬜ Todo / 🔄 In Progress / ✅ Done

### Intelligent Scheduling
- ✅ 3 Modes — Work / Leisure / Hybrid (switchable anytime)
- ✅ Energy-aware — Peak hours → hard tasks, afternoon → habits
- ✅ Time optimization — Auto-allocate morning/afternoon/evening
- ✅ Conflict detection — Prevent overlapping events
- ✅ Flexible editing — Adjust after generation

### iOS Calendar Integration
- ✅ Native AppleScript — No jailbreak needed
- ✅ iCloud sync — Real-time update to iPhone
- ✅ Smart alarms — 10 min before tasks, 30 min before meals
- ✅ Daily separation — Fresh schedule each day
- ✅ Event protection — Preserve existing calendar events

### Visualizations
- ✅ Heatmap — 12-week completion at a glance
- ✅ Dataview queries — Auto-filter & sort tasks
- ✅ Tracker charts — Habit completion (bar/pie/line)
- ✅ Weekly review — 7-day summary table
- ✅ Project calendar — Monthly view
- ✅ Time statistics — Work/Learning/Habit distribution

### Smart Features
- ✅ Quick add — `/daily-assistant 记一下 [task]`
- ✅ Keyword detection — "Tomorrow" → OneDay, "This week" → Short-term
- ✅ Meal alerts — 30 min before lunch/dinner (order food!)
- ✅ Habit stacking — Build new habits on existing routines
- ✅ Energy curves — Dynamic task assignment per person

---

## 💡 Why Choose This?

| Feature | Smart Scheduler | Todoist | Notion | Apple Cal |
|:---:|:---:|:---:|:---:|:---:|
| Obsidian native | ✅ | ❌ | ⚠️ | ❌ |
| iOS native | ✅ | ❌ | ⚠️ | ✅ |
| 3 modes | ✅ | ❌ | ❌ | ❌ |
| Energy-aware | ✅ | ❌ | ❌ | ❌ |
| Completely offline | ✅ | ❌ | ⚠️ | ✅ |
| Bilingual (CH/EN) | ✅ | ❌ | ⚠️ | ⚠️ |
| MIT Open Source | ✅ | ❌ | ❌ | ❌ |
| Zero dependencies | ✅ | ❌ | ❌ | ✅ |
| Auto-categorize | ✅ | ⚠️ | ⚠️ | ❌ |

---

## 📚 Documentation

| Doc | Content | Time |
|:---:|:---|:---:|
| [INSTALL.md](INSTALL.md) | Setup guide (10 min) | 10 min |
| [docs/usage-guide.md](docs/usage-guide.md) | Daily workflow | 15 min |
| [docs/schedule-modes.md](docs/schedule-modes.md) | 3 modes deep dive | 20 min |
| [docs/ios-calendar-setup.md](docs/ios-calendar-setup.md) | iOS configuration | 10 min |

---

## 📄 License

MIT License — Completely free and open source

---

<div align="center">

**Get started now → [INSTALL.md](INSTALL.md)**

⭐ If helpful, please star the repo!

</div>
