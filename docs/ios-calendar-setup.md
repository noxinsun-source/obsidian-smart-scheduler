# 📱 iOS Calendar Setup & Troubleshooting

Complete guide for syncing Daily Assistant schedules to your iPhone Calendar.

[English](#english-setup) | [中文](#中文设置)

---

## English Setup

### How It Works

Daily Assistant uses **AppleScript** to automate iOS Calendar events:
1. You confirm a schedule in Obsidian
2. AppleScript removes old events for that day
3. New events are created with smart alarms
4. Events sync automatically via iCloud

### Requirements

- ✅ macOS (Monterey 12+)
- ✅ iPhone with Calendar app
- ✅ iCloud synced calendar
- ✅ System Preferences permissions configured

### Step 1: Identify Your Calendar Name

**macOS**:
1. Open **Calendar.app** (not Obsidian)
2. Look at left sidebar under "Calendars"
3. Find your calendar (e.g., "科研学习", "Personal", "Work")
4. Note the exact name

**iPhone**:
1. Open **Calendar app**
2. Tap **Calendars** at bottom
3. You should see the same calendar name

### Step 2: Grant Automation Permission

**Obsidian needs permission to control Calendar:**

1. Open **System Settings**
2. Go to **Privacy & Security** → **Automation**
3. Look for **Obsidian** in the list
4. If not listed, you'll be prompted first time you run a script
5. Click **Obsidian** → Toggle **Calendar** to ON

### Step 3: Update SKILL.md

1. In Obsidian, open `.claude/skills/daily-assistant/SKILL.md`
2. Find line ~30:
   ```applescript
   property targetCalendar : "科研学习"
   ```
3. Replace `"科研学习"` with your actual calendar name from Step 1
4. **Save the file**

**Common calendar names**:
- 科研学习
- Personal
- Work
- Study
- My Calendar
- Family

### Step 4: Test the System

1. In Obsidian, add a task to `01_任务_OneDay.md` for today
2. Run `/daily-assistant`
3. Select **Hybrid** mode
4. Review the generated schedule
5. Click **Confirm**
6. **Important**: You may see a permission dialog—click **Allow**
7. Check iPhone Calendar within 10 seconds

✅ **Success**: Events appear in your calendar with alarms

### What Gets Synced

| Item | Details |
|------|---------|
| Event title | Task name (e.g., "Complete PR review") |
| Time | Start and end time from schedule |
| Notes | Task priority and details |
| Alarm | 10 min before task, 30 min before meals |
| Calendar | Your specified calendar (科研学习, etc.) |
| Recurrence | None (daily sync creates fresh events) |

### Smart Alarms Explained

```
Task event at 09:00 AM
└─ Alarm: 10 minutes before (08:50 AM) 🔔

Lunch event at 12:00 PM
└─ Alarm: 30 minutes before (11:30 AM) 🔔 ← Order food!

Dinner event at 18:00 PM
└─ Alarm: 30 minutes before (17:30 PM) 🔔 ← Reserve time
```

Why 30 min for meals?
- You can order delivery (Ele.me, Meituan, etc.)
- Allows time to cook
- Prevents forgetting meals during work

### Customizing Alarm Times

**Edit alarm settings:**

1. Open `.claude/skills/daily-assistant/SKILL.md`
2. Find these lines (~50):
   ```applescript
   property alarmMinutesTask : 10    -- Task alarms
   property alarmMinutesMeal : 30    -- Meal alarms
   ```
3. Change the numbers:
   - `alarmMinutesTask : 15` = 15 minutes before
   - `alarmMinutesMeal : 20` = 20 minutes before
4. Save and test

### Troubleshooting

#### Problem: "Calendar not found" error
**Solution 1**: Check calendar name
- Run this in Terminal:
  ```bash
  /usr/bin/osascript << EOF
  tell application "Calendar"
    get name of calendars
  end tell
  EOF
  ```
- It prints all calendar names
- Update `SKILL.md` with exact name (case-sensitive!)

**Solution 2**: Grant permissions
- System Preferences > Privacy & Security > Automation
- Make sure Obsidian + Calendar is enabled

#### Problem: Events don't appear on iPhone
**Solution 1**: Check iCloud Sync
- iPhone: Settings > [Your Name] > iCloud
- Make sure **Calendar** is turned ON
- Wait 30 seconds for sync

**Solution 2**: Force sync
- iPhone: Settings > Accounts & Passwords > iCloud
- Tap iCloud > Tap your account
- Scroll down, toggle Calendar OFF then ON

**Solution 3**: Restart Calendar
- iPhone: Close Calendar app completely
- Wait 10 seconds
- Reopen Calendar

#### Problem: Old events not deleted
**Solution**: Manual cleanup
- iPhone: Swipe left on old event → Delete
- Or use `/daily-assistant` again to overwrite

#### Problem: "Permission denied" error
**Fix**:
1. System Preferences > Privacy & Security > Automation
2. If Obsidian not listed, run `/daily-assistant` again
3. Click "Allow" on the permission prompt
4. Retry

#### Problem: Wrong calendar selected
**Fix**:
1. Open `SKILL.md`
2. Double-check calendar name spelling
3. Remember: case-sensitive! ("Work" ≠ "work")
4. Save and retry

### Advanced: Manual Testing

To test AppleScript without Obsidian:

```bash
# Open Terminal, run this:
/usr/bin/osascript << 'EOF'
tell application "Calendar"
    activate
    set targetCal to calendar "科研学习"
    
    make new event at targetCal with properties {
        summary: "Test Event",
        start date: (current date),
        end date: ((current date) + 1 * hours)
    }
    
    display notification "Event created!" with title "Success"
end tell
EOF
```

If it works, the system is ready. If not, check permissions.

### Calendar Syncing FAQ

**Q: How often does iOS Calendar sync?**
- A: Immediately when iCloud is on. Usually < 10 seconds.

**Q: Can I edit events on iPhone?**
- A: Yes! Changes sync back to iCloud.

**Q: Will daily rescheduling delete old events?**
- A: Yes. Each `/daily-assistant` run removes and recreates that day's events.

**Q: What if I want to keep old events?**
- A: Use a separate calendar for Daily Assistant, or manually mark completion in Obsidian.

**Q: Can I use this on iPad?**
- A: Yes! iCloud syncs to all devices. iPad Calendar will show the same events.

**Q: What about offline?**
- A: Events sync next time you have internet. iCloud queue stores them temporarily.

---

## 中文设置

### 工作原理

日常助手使用 **AppleScript** 自动化 iOS 日历事件：
1. 你在 Obsidian 确认日程
2. AppleScript 删除该天的旧事件
3. 创建新事件（带智能提醒）
4. 事件通过 iCloud 自动同步

### 系统要求

- ✅ macOS (12+ 版本)
- ✅ iPhone 系统日历
- ✅ iCloud 同步日历
- ✅ 系统偏好设置已配置权限

### 第 1 步：确认日历名称

**macOS**:
1. 打开 **日历.app**（不是 Obsidian）
2. 左侧栏查看"日历"列表
3. 找到你的日历（如"科研学习"、"个人"、"工作"）
4. 记下准确名称

**iPhone**:
1. 打开 **日历应用**
2. 底部点击**日历**
3. 应看到相同的日历名

### 第 2 步：授予自动化权限

**Obsidian 需要控制日历的权限：**

1. 打开**系统设置**
2. 进入**隐私与安全** → **自动化**
3. 查找 **Obsidian**
4. 首次运行脚本时会提示
5. 点击 **Obsidian** → 启用**日历**

### 第 3 步：更新 SKILL.md

1. 在 Obsidian 中打开 `.claude/skills/daily-assistant/SKILL.md`
2. 找到第 ~30 行：
   ```applescript
   property targetCalendar : "科研学习"
   ```
3. 将 `"科研学习"` 替换为你的实际日历名（第 1 步）
4. **保存文件**

**常见日历名**:
- 科研学习
- 个人
- 工作
- 学习
- 日程

### 第 4 步：测试系统

1. 在 Obsidian 中为今天添加任务到 `01_任务_OneDay.md`
2. 运行 `/daily-assistant`
3. 选择**混合**模式
4. 审核生成的日程
5. 点击**确认**
6. **重要**：可能显示权限对话框—点击**允许**
7. 10 秒内检查 iPhone 日历

✅ **成功**：事件出现在日历中，带提醒

### 同步内容

| 项目 | 详情 |
|------|------|
| 事件标题 | 任务名（如"完成 PR review"） |
| 时间 | 日程的开始和结束时间 |
| 备注 | 任务优先级和详情 |
| 提醒 | 任务提前 10 分钟，餐点提前 30 分钟 |
| 日历 | 你指定的日历（科研学习等） |
| 重复 | 无（每日同步重新生成） |

### 智能提醒说明

```
09:00 AM 的任务
└─ 提醒：提前 10 分钟（08:50 AM）🔔

12:00 PM 的午餐
└─ 提醒：提前 30 分钟（11:30 AM）🔔 ← 点外卖！

18:00 PM 的晚餐
└─ 提醒：提前 30 分钟（17:30 PM）🔔 ← 预留时间
```

为什么餐点是 30 分钟？
- 可以提前订外卖（饿了么、美团等）
- 留够做饭时间
- 防止工作中忘记吃饭

### 自定义提醒时间

**编辑提醒设置：**

1. 打开 `.claude/skills/daily-assistant/SKILL.md`
2. 找到这几行（~50）：
   ```applescript
   property alarmMinutesTask : 10    -- 任务提醒
   property alarmMinutesMeal : 30    -- 餐点提醒
   ```
3. 修改数字：
   - `alarmMinutesTask : 15` = 提前 15 分钟
   - `alarmMinutesMeal : 20` = 提前 20 分钟
4. 保存并测试

### 问题排查

#### 问题：找不到日历
**方案 1**：检查日历名
- 打开终端运行：
  ```bash
  /usr/bin/osascript << EOF
  tell application "Calendar"
    get name of calendars
  end tell
  EOF
  ```
- 显示所有日历名
- 用准确名称更新 `SKILL.md`（区分大小写！）

**方案 2**：授予权限
- 系统设置 > 隐私与安全 > 自动化
- 确保 Obsidian + 日历已启用

#### 问题：事件不显示在 iPhone 上
**方案 1**：检查 iCloud 同步
- iPhone：设置 > [你的名字] > iCloud
- 确保**日历**已开启
- 等待 30 秒同步

**方案 2**：强制同步
- iPhone：设置 > 账户与密码 > iCloud
- 点击你的账户
- 下滑找到日历，关闭再开启

**方案 3**：重启日历
- iPhone：完全关闭日历应用
- 等待 10 秒
- 重新打开

#### 问题：旧事件没被删除
**方案**：手动清理
- iPhone：向左滑动事件 → 删除
- 或再运行一次 `/daily-assistant` 来覆盖

#### 问题："拒绝访问"错误
**修复**：
1. 系统设置 > 隐私与安全 > 自动化
2. 如果 Obsidian 未列出，再运行 `/daily-assistant`
3. 点击权限对话框的"允许"
4. 重试

#### 问题：选错日历了
**修复**：
1. 打开 `SKILL.md`
2. 仔细检查日历名拼写
3. 记住：区分大小写！("Work" ≠ "work")
4. 保存并重试

### 高级：手动测试

在不用 Obsidian 的情况下测试 AppleScript：

```bash
# 打开终端，运行：
/usr/bin/osascript << 'EOF'
tell application "Calendar"
    activate
    set targetCal to calendar "科研学习"
    
    make new event at targetCal with properties {
        summary: "Test Event",
        start date: (current date),
        end date: ((current date) + 1 * hours)
    }
    
    display notification "事件已创建！" with title "成功"
end tell
EOF
```

如果成功，系统已准备好。如果失败，检查权限。

### 日历同步常见问题

**Q: iPhone 多久同步一次？**
- A: iCloud 开启后立即同步，通常 < 10 秒。

**Q: 可以在 iPhone 上编辑事件吗？**
- A: 可以！更改会同步回 iCloud。

**Q: 每天重新排程会删除旧事件吗？**
- A: 会。每次 `/daily-assistant` 运行都会删除和重建该天的事件。

**Q: 如果我想保留旧事件？**
- A: 使用单独的日历，或在 Obsidian 中手动标记完成。

**Q: iPad 能用吗？**
- A: 可以！iCloud 同步到所有设备，iPad 日历会显示相同事件。

**Q: 离线时怎么样？**
- A: 下次有网络时同步。iCloud 临时队列会保存。

---

**Still have issues?** Check the main [README.md](../README.md) or open an Issue on GitHub.
