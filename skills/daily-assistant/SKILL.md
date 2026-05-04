---
name: daily-assistant
description: >
  iPhone 日历助手。智能管理 4 类任务（OneDay/短期/长期/日常习惯），
  支持 3 种排程模式（工作/休闲/混合），自动生成日程并同步到 iOS 日历。
  触发词: start my day / 开始今天 / prepare for tomorrow / 准备明天 / 记一下 / 添加任务
---

# /daily-assistant

## 📖 功能说明

**智能日程排程系统** — 整合 Obsidian 任务库 + iOS 日历 + 智能排程引擎

### 核心能力

1. **任务分类**：自动识别任务类型（OneDay/短期/长期/习惯）并归档
2. **智能排程**：根据 3 种模式生成当日/次日日程
3. **iOS 同步**：自动写入 iOS "科研学习" 日历，带智能提醒
4. **可视化追踪**：热力图 + 周复盘 + 时间统计

---

## 🚀 快速开始

### 命令 1️⃣：生成今日日程
```
/daily-assistant start my day
或简写：
/daily-assistant
```

**流程**:
1. 系统提示选择排程模式
2. 选择：工作 🧠 | 休闲 🌿 | 混合 🔀
3. 生成日程表（时间区间默认 09:00-21:00）
4. 用户确认或修改
5. 自动写入 iOS 日历 + 设置提醒

### 命令 2️⃣：准备明日日程
```
/daily-assistant prepare for tomorrow
或：
/daily-assistant tomorrow
```

同上，目标改为明天。

### 命令 3️⃣：快速添加任务
```
/daily-assistant 记一下 明天上午准备面试材料
```

自动判断任务截止时间，写入对应文件：
- 含 "今天/明天" → `01_任务_OneDay.md`
- 含 "这周/3天/7天" → `02_任务_短期.md`
- 其他 / "以后/未来" → `03_任务_长期.md`
- 含 "每周/每天/固定" → `04_日常习惯.md`

---

## 🎯 三种排程模式详解

### 工作模式 🧠（脑力集中型）

**场景**：需要冲刺项目、面试准备、深度学习

**时间分配** (默认 09:00-21:00):
```
上午段（09:00-12:00, 3h）
  └─ OneDay 任务优先
     └─ 短期任务（仅低脑力）
     
午餐 (12:00-13:00)
  └─ 吃饭 + 30 分钟前提醒（点外卖）
  
下午段（13:00-18:00, 5h）
  ├─ 短期任务（脑力中等）
  └─ 1 个轻度习惯（练字 / 瑜伽）
  
晚间段（18:00-21:00, 3h）
  ├─ 晚餐（18:00-18:30, 30分钟前提醒）
  └─ 项目工作 / 面试准备
```

**原则**：
- 脑力最强的时段分配最重要任务
- 不超过 2 个习惯，且为低脑力类型
- 工作 : 习惯 ≈ 8:2

### 休闲模式 🌿（放松减压型）

**场景**：周末、休息日、恢复期

**时间分配** (默认 10:00-22:00):
```
上午段（10:00-12:00, 2h）
  └─ 1 个轻度习惯（练字 / 瑜伽 / 冥想）

午餐 (12:00-13:30)
  └─ 吃饭 + 休息 + 天气提醒（适合外出吗）
  
下午段（13:30-18:00, 4.5h）
  ├─ 习惯为主（合唱 / 舞蹈）
  ├─ OneDay 任务（仅非紧急，如果有）
  └─ 短期任务（极低优先级）

晚间段（18:00-22:00, 4h）
  ├─ 晚餐（18:00-18:30）
  └─ 看书 / 追剧 / 轻娱乐
```

**原则**：
- 工作任务只放 1-2 个，且放在最轻松时段
- 习惯为主体，形成节奏感
- 工作 : 习惯 ≈ 3:7
- 留足休息和娱乐时间

### 混合模式 🔀（劳逸结合型）

**场景**：日常工作日，需要效率又要保证身心健康

**时间分配** (默认 09:00-21:00):
```
上午段（09:00-12:00, 3h）
  └─ 1 个核心工作任务（OneDay 优先）

午餐 (12:00-13:00)
  └─ 吃饭 + 30 分钟前提醒

下午段（13:00-18:00, 5h）
  ├─ 习惯（舞蹈 / 合唱 / 瑜伽）
  ├─ 学习视频 / 短期任务
  └─ 轻工作任务

晚间段（18:00-21:00, 3h）
  ├─ 晚餐（18:00-18:30）
  └─ 项目工作 / 面试准备 / 学习
```

**原则**：
- 工作 : 习惯 ≈ 6:4（相对均衡）
- 最重要任务放上午，习惯分散全天
- 保证每天 1-2 个习惯完成

---

## 📝 日程生成算法（伪代码）

```python
def generate_schedule(mode, date, time_range=(09:00, 21:00)):
    # 1. 读取任务库
    oneday_tasks = read_file("01_任务_OneDay.md")
    short_tasks = read_file("02_任务_短期.md")
    long_tasks = read_file("03_任务_长期.md")
    habits = read_file("04_日常习惯.md")
    
    # 2. 按模式分配时间段
    schedule = {
        "morning": [],
        "afternoon": [],
        "evening": [],
        "meals": []
    }
    
    # 3. 筛选当日任务
    relevant_oneday = [t for t in oneday_tasks if t.due == date]
    relevant_short = [t for t in short_tasks if t.due == date]
    relevant_habits = filter_habits_for_date(habits, date)
    
    # 4. 按模式排序和分配
    if mode == "work":
        schedule["morning"] = sort_by_priority(relevant_oneday)
        schedule["afternoon"] = filter_low_load(relevant_short) + [h for h in relevant_habits if h.load == "low"]
        schedule["evening"] = project_work + interview_prep
    
    elif mode == "leisure":
        schedule["morning"] = [habits_light]
        schedule["afternoon"] = [habits_main] + [oneday if urgent]
        schedule["evening"] = entertainment + reading
    
    elif mode == "hybrid":
        schedule["morning"] = [oneday_core]
        schedule["afternoon"] = [habits] + [short_tasks]
        schedule["evening"] = [project_work] + [interview_prep]
    
    # 5. 添加饭点和提醒
    add_meal_time(schedule, time=12:00, alarm=30)  # 午餐
    add_meal_time(schedule, time=18:00, alarm=30)  # 晚餐
    
    # 6. 为每个任务添加 10 分钟前提醒
    for event in schedule.all_events():
        event.alarm = 10_minutes_before
    
    # 7. 返回日程表（Markdown 格式）
    return render_as_markdown(schedule)
```

---

## 🛠️ 实现细节

### A. 任务分类逻辑（文本匹配）

```
用户输入: "明天上午准备面试"

步骤 1: 关键词匹配
  含 "明天" → 截止日期 = 明天
  含 "上午" → 时间偏好 = 上午
  
步骤 2: 确定任务类型
  "明天" 或 "今天" → OneDay
  "这周" / "3-7天" / "周一-周日" → 短期
  其他 / "以后" / "下个月" → 长期
  "每周" / "每天" / "固定" → 习惯
  
步骤 3: 写入对应文件
  文件: 01_任务_OneDay.md
  格式: | 准备面试 | 明天 | ⏫ 高 | ⬜ 待做 | 上午优先 |
```

### B. iOS 日历同步（AppleScript）

```applescript
-- 配置
property targetCalendar : "科研学习"
property alarmMinutesTask : 10
property alarmMinutesMeal : 30

-- 主函数：删除当天事件并重建
on syncScheduleToiOS(scheduleEvents, dateStr)
    tell application "Calendar"
        activate
        set targetCal to calendar targetCalendar
        
        -- 清除当天已有事件
        set eventDate to date dateStr
        repeat with event in (every event of targetCal)
            set eventDay to date (short date string of event's start date)
            if eventDay is eventDate then
                delete event
            end if
        end repeat
        
        -- 重建事件
        repeat with evt in scheduleEvents
            my addEventWithAlarms(evt's title, evt's notes, ¬
                evt's startHour, evt's startMin, ¬
                evt's endHour, evt's endMin, ¬
                evt's alarmMins, dateStr)
        end repeat
    end tell
end syncScheduleToiOS

-- 子函数：创建事件 + 提醒
on addEventWithAlarms(title, notes, startH, startM, endH, endM, alarmMins, dateStr)
    tell application "Calendar"
        set targetCal to calendar targetCalendar
        
        set eventDate to date dateStr
        set startTime to (eventDate's time) + startH * hours + startM * minutes
        set endTime to (eventDate's time) + endH * hours + endM * minutes
        
        make new event at targetCal with properties {¬
            summary: title, ¬
            description: notes, ¬
            start date: startTime, ¬
            end date: endTime, ¬
            alarm notification: {alarm notification display ¬
                interval: alarmMins}}
    end tell
end addEventWithAlarms
```

### C. Dataview 查询（仪表板）

```dataview
-- 今日 OneDay 任务
TABLE WITHOUT ID
  task as "任务",
  优先级 as "Priority",
  状态 as "Status"
FROM "07.个人/🗓️ 日常助手/01_任务_OneDay"
WHERE 截止 = "今天"
SORT 优先级 DESC

-- 本周短期任务
TABLE WITHOUT ID
  task as "任务",
  截止日期 as "Deadline"
FROM "07.个人/🗓️ 日常助手/02_任务_短期"
WHERE 截止日期 >= date(today) AND 截止日期 <= date(today) + dur(7 days)
SORT 截止日期 ASC
LIMIT 10
```

---

## ⚙️ 配置和自定义

### 1. 修改目标日历
编辑此 SKILL 中的 `targetCalendar` 属性：
```applescript
property targetCalendar : "你的日历名"
```

### 2. 调整提醒时间
```applescript
property alarmMinutesTask : 10   -- 任务：10 分钟前
property alarmMinutesMeal : 30   -- 饭点：30 分钟前
```

### 3. 自定义工作时间范围
在排程前，用户可指定：
```
/daily-assistant work 08:00-22:00
```
系统会动态调整时间段分配。

### 4. 添加自定义习惯
编辑 `04_日常习惯.md`，在表格中添加新行，系统自动识别并排程。

---

## 📚 使用示例

### 例 1：工作日晨间快速排程

```
用户: /daily-assistant
系统: 选择排程模式（工作 🧠 | 休闲 🌿 | 混合 🔀）？
用户: 工作

系统生成日程：
┌─────────────────────────────────────┐
│ 📅 2026-05-05 工作模式 🧠              │
├─────────────────────────────────────┤
│ 09:00-10:00  准备面试材料（OneDay）   │
│ 10:00-11:30  完成项目代码 review      │
│ 11:30-12:00  准备（伸展/冥想）        │
│ 12:00        🍽️  午餐 ⏰ 11:30 提醒 |
│ 13:00-14:30  Agent 论文阅读（短期）  │
│ 14:30-15:15  ✍️  练字（习惯）        │
│ 15:15-16:30  跟进邮件（短期）        │
│ 16:30-17:00  伸展（习惯）            │
│ 18:00        🍽️  晚餐 ⏰ 17:30 提醒 |
│ 18:30-20:30  LLM 课程学习（项目）    │
│ 20:30-21:00  看书（休息）            │
└─────────────────────────────────────┘

确认写入 iOS 日历？(Y/n)
用户: Y

✅ 已同步 9 个事件到 iOS "科研学习" 日历
📱 提醒设置完毕（任务 10 分钟前，饭点 30 分钟前）
```

### 例 2：快速添加任务

```
用户: /daily-assistant 记一下 这周需要整理笔记，周三前完成

系统分析：
  - 含 "这周" + "周三" → 截止日期：周三
  - 整理笔记 = 学习任务 → 类型：短期
  
系统写入 02_任务_短期.md：
| 整理笔记 | 周三 | 🟡 中 | ⬜ 待做 | 来自快速添加 |

✅ 任务已添加
```

### 例 3：明日休闲排程

```
用户: /daily-assistant prepare for tomorrow
系统: 选择排程模式？
用户: 休闲

系统生成：
┌─────────────────────────────────────┐
│ 📅 2026-05-06 休闲模式 🌿              │
├─────────────────────────────────────┤
│ 10:00-10:45  ✍️  练字（习惯）        │
│ 10:45-11:45  冥想 + 拉伸             │
│ 12:00        🍽️  午餐               |
│ 13:00-14:30  合唱团排练（习惯）      │
│ 14:30-16:00  🩰 舞蹈练习（习惯）     │
│ 16:00-17:00  🧘 瑜伽（习惯）        │
│ 18:00        🍽️  晚餐               |
│ 19:00-20:30  📖 看书                │
│ 20:30-22:00  🎬 追剧 + 放松         │
└─────────────────────────────────────┘

确认？(Y/n)
用户: Y

✅ 已同步 8 个事件到 iOS
```

---

## 🧪 测试清单

- [ ] OneDay 任务能否正确识别并排入上午高脑力时段（工作模式）
- [ ] 短期任务能否按截止日期排序并分配
- [ ] 习惯能否根据脑力需求分散全天
- [ ] 饭点提醒是否为 30 分钟前，其他任务是否为 10 分钟前
- [ ] iOS 日历是否正确同步，无时间冲突
- [ ] 混合模式是否均衡（约 6:4 工作:习惯）
- [ ] 休闲模式是否习惯优先（约 3:7）
- [ ] 快速添加任务是否自动分类

---

## 🔗 相关文件

| 文件 | 用途 |
|------|------|
| `[[07.个人/🗓️ 日常助手/00_助手总面板\|总面板]]` | 仪表板 + 快速入口 |
| `[[07.个人/🗓️ 日常助手/01_任务_OneDay\|OneDay]]` | 今明两天任务 |
| `[[07.个人/🗓️ 日常助手/02_任务_短期\|短期]]` | 3-7 天任务 |
| `[[07.个人/🗓️ 日常助手/03_任务_长期\|长期]]` | 月级目标 |
| `[[07.个人/🗓️ 日常助手/04_日常习惯\|习惯]]` | 每周固定活动 |

---

**Version**: 1.0  
**Last Updated**: 2026-05-04  
**Status**: ✅ Production Ready
