# 📚 Daily Usage Guide

Learn how to use Daily Assistant in your everyday workflow.

[English](#english-guide) | [中文](#中文指南)

---

## English Guide

### Daily Workflow

#### Morning (09:00 AM)

1. **Open Dashboard**
   - Open `00_助手总面板.md` in Obsidian
   - Review "Today's OneDay Tasks" section
   - Check your energy level and mood

2. **Generate Schedule**
   - Run `/daily-assistant`
   - Obsidian prompts: "Choose mode: Work 🧠 | Leisure 🌿 | Hybrid 🔀"
   - Select based on your day:
     - **Work** if you have important deadlines/interviews
     - **Hybrid** for normal workdays (recommended)
     - **Leisure** if it's weekend or you need recovery

3. **Review & Confirm**
   - System generates schedule
   - Review the proposed time blocks
   - Edit if needed (add/remove/swap tasks)
   - Click **Confirm** → Events sync to iOS Calendar

4. **Check iOS**
   - Open iPhone Calendar
   - You should see new events for today
   - Alarms are preset: 10 min before tasks, 30 min before meals

#### Throughout the Day

- **Complete tasks** as scheduled
- **Mark progress** in Obsidian:
  - Update status in task files: `⬜ 待做` → `🔄 进行中` → `✅ 已完成`
- **Add urgent tasks** on the fly:
  - Run `/daily-assistant 记一下 [task description]`
  - System auto-categorizes and saves
- **Check dashboard** for remaining tasks

#### Evening Review (18:00 PM)

1. **Update task status**
   - Mark completed tasks as `✅ 已完成`
   - Move incomplete tasks to tomorrow or reschedule

2. **Log reflections** (optional)
   - Open today's daily note (in `05.日志/日常/YYYY-MM-DD.md`)
   - Record what went well, what was hard, learnings

3. **Prepare tomorrow** (optional)
   - Run `/daily-assistant prepare for tomorrow`
   - Select mode for tomorrow
   - Confirm

#### Weekly Review (Every Friday)

1. **Open Dashboard**
   - Scroll to "Weekly Review" section
   - Check past 7 days of completion

2. **Habit Tracker**
   - Open `04_日常习惯.md`
   - Update habit completion counts
   - Adjust frequency if needed

3. **Move Tasks Down**
   - Open `03_任务_长期.md`
   - Find tasks approaching their target dates
   - Move ready tasks to `02_任务_短期.md`

4. **Monthly Planning** (Last Friday of month)
   - Review `03_任务_长期.md`
   - Set next month's priorities
   - Update long-term goals

### Task Categories Quick Reference

| Category | When to use | Example |
|----------|-------------|---------|
| **OneDay** | Today or tomorrow only | Prepare interview tomorrow |
| **Short-term** | This week (3-7 days) | Finish project by Wednesday |
| **Long-term** | Next month or later | Learn Rust by June |
| **Habits** | Recurring weekly | Practice calligraphy every Wednesday |

### Quick Commands

```
/daily-assistant
→ Open main workflow (generate schedule for today)

/daily-assistant prepare for tomorrow
→ Generate schedule for tomorrow (pick mode first)

/daily-assistant 记一下 [task]
→ Quickly add a task (auto-categorized)
```

### Tips & Best Practices

1. **Batch similar tasks**
   - Group all "learning" tasks together
   - Group all "admin" tasks together
   - Reduces context switching

2. **Use priorities wisely**
   - ⏫ High: Must finish today
   - 🟡 Medium: Should finish this week
   - ⬇️ Low: Can defer to next week

3. **Honor your energy**
   - Morning = peak focus → hard tasks
   - Afternoon = medium focus → medium tasks
   - Evening = low focus → habits/reading

4. **Meal alerts help**
   - Lunch alert (30 min before) → Order food early
   - Dinner alert (30 min before) → Reserve time for eating

5. **Weekly rhythm**
   - Monday: Weekly planning
   - Wednesday: Mid-week check
   - Friday: Weekly review + next week prep
   - Weekend: Lighter schedule

### Habit Building Tips

- **Start small**: 1-2 habits per week
- **Stack with existing**: Practice after meals, before work
- **Track visually**: Use the Tracker chart in dashboard
- **Celebrate wins**: Mark completed habits as ✅

### Troubleshooting Common Issues

**Q: Schedule feels too packed**
- A: Switch to Leisure mode, reduce OneDay tasks, or ask for 30-min blocks instead of 1-hour

**Q: Forgot to update iOS calendar**
- A: Run `/daily-assistant` again, select Confirm—it overwrites old events

**Q: A task is done but not marked**
- A: Open the task file, change `⬜ 待做` to `✅ 已完成`

**Q: Habit tracker shows 0s**
- A: Update numbers manually in `04_日常习惯.md` Tracker block

---

## 中文指南

### 日常工作流程

#### 早晨（09:00 AM）

1. **打开总面板**
   - 在 Obsidian 中打开 `00_助手总面板.md`
   - 查看"Today's OneDay Tasks"部分
   - 评估当天精力和心态

2. **生成日程**
   - 运行 `/daily-assistant`
   - Obsidian 提示："选择模式：工作 🧠 | 休闲 🌿 | 混合 🔀"
   - 根据当日情况选择：
     - **工作** 如果有重要截止期/面试
     - **混合** 普通工作日（推荐）
     - **休闲** 周末或需要恢复

3. **审核并确认**
   - 系统生成日程表
   - 查看建议的时间块
   - 如需修改（添加/删除/交换任务）
   - 点击**确认** → 事件自动同步到 iOS 日历

4. **检查 iPhone**
   - 打开 iPhone 日历
   - 应显示今天的新事件
   - 提醒已预设：任务提前 10 分钟，餐点提前 30 分钟

#### 全天进行中

- **完成任务**，按日程进行
- **更新进度**在 Obsidian 中：
  - 更新任务状态：`⬜ 待做` → `🔄 进行中` → `✅ 已完成`
- **即时添加紧急任务**：
  - 运行 `/daily-assistant 记一下 [任务描述]`
  - 系统自动分类并保存
- **查看仪表板**了解剩余任务

#### 晚间回顾（18:00 PM）

1. **更新任务状态**
   - 已完成的任务标记为 `✅ 已完成`
   - 未完成的任务移到明天或重新排期

2. **记录反思**（可选）
   - 打开今天的日常笔记（`05.日志/日常/YYYY-MM-DD.md`）
   - 记录一天的收获、挑战、学习

3. **准备明天**（可选）
   - 运行 `/daily-assistant prepare for tomorrow`
   - 选择明天的模式
   - 确认

#### 每周回顾（每周五）

1. **打开总面板**
   - 滚动到"本周日程复盘"部分
   - 查看过去 7 天的完成情况

2. **习惯追踪**
   - 打开 `04_日常习惯.md`
   - 更新习惯的完成数
   - 如需调整频率

3. **下推任务**
   - 打开 `03_任务_长期.md`
   - 找到即将到期的任务
   - 移动到 `02_任务_短期.md`

4. **月度规划**（每月最后一周五）
   - 回顾 `03_任务_长期.md`
   - 设定下月优先级
   - 更新长期目标

### 任务类别速查表

| 类别 | 何时使用 | 示例 |
|------|---------|------|
| **OneDay** | 仅今/明两天 | 明天准备面试 |
| **短期** | 本周内（3-7 天） | 周三前完成项目 |
| **长期** | 下月或更长 | 6 月前学完 Rust |
| **习惯** | 每周重复 | 每周三练字 |

### 快速命令

```
/daily-assistant
→ 打开主工作流（生成今日日程）

/daily-assistant prepare for tomorrow
→ 生成明日日程（先选择模式）

/daily-assistant 记一下 [任务]
→ 快速添加任务（自动分类）
```

### 小贴士与最佳实践

1. **批量处理相似任务**
   - 将"学习"任务合并
   - 将"行政"任务合并
   - 减少上下文切换

2. **合理使用优先级**
   - ⏫ 高：今天必须完成
   - 🟡 中：本周应完成
   - ⬇️ 低：可延后至下周

3. **顺应自己的精力状态**
   - 早晨 = 精力最强 → 困难任务
   - 下午 = 精力中等 → 中度任务
   - 晚间 = 精力较低 → 习惯/阅读

4. **餐点提醒很有用**
   - 午餐提醒（30 分钟前）→ 提前点餐
   - 晚餐提醒（30 分钟前）→ 预留时间吃饭

5. **每周节奏**
   - 周一：周度规划
   - 周三：周中检查
   - 周五：周回顾 + 下周准备
   - 周末：轻松日程

### 习惯建立贴士

- **从小做起**：每周 1-2 个新习惯
- **堆叠已有习惯**：饭后练字、工作前瑜伽
- **视觉化追踪**：用仪表板中的 Tracker 图表
- **庆祝成就**：习惯完成后标记 ✅

### 常见问题排查

**Q: 日程显得太满了**
- A: 切换到休闲模式、减少 OneDay 任务、或改为 30 分钟块

**Q: 忘记同步 iOS 日历**
- A: 再次运行 `/daily-assistant`，选择确认—会覆盖旧事件

**Q: 任务已完成但没标记**
- A: 打开任务文件，将 `⬜ 待做` 改为 `✅ 已完成`

**Q: 习惯追踪器显示 0**
- A: 在 `04_日常习惯.md` 的 Tracker 块中手动更新数字

---

**Still have questions?** Check the main [README.md](../README.md) or create an Issue.
