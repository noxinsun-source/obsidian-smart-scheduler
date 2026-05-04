# 🏗️ 系统架构与流程图

详细的系统架构、业务流程和可视化图表

---

## 📐 系统整体架构

```mermaid
graph TB
    subgraph "📋 任务输入层"
        A1["📝 快速添加<br/>/daily-assistant 记一下"] 
        A2["📂 文件编辑<br/>手动编辑4个任务文件"]
        A3["🗣️ 语音输入<br/>语音转文本(未来)"]
    end
    
    subgraph "🧠 智能处理层"
        B1["🤖 自动分类<br/>关键词识别"]
        B2["⚡ 优先级评分<br/>紧急度计算"]
        B3["💾 数据存储<br/>Markdown文件"]
    end
    
    subgraph "📊 排程引擎"
        C1["🧠 工作模式<br/>80% Work"]
        C2["🌿 休闲模式<br/>30% Work"]
        C3["🔀 混合模式<br/>60% Work"]
        C4["⚙️ 能量感知<br/>时间优化"]
    end
    
    subgraph "🎛️ 可视化层"
        D1["🔥 热力图<br/>完成度追踪"]
        D2["📊 Tracker<br/>习惯统计"]
        D3["📈 Dataview<br/>任务查询"]
        D4["📅 日历视图<br/>月度概览"]
    end
    
    subgraph "📱 iOS同步层"
        E1["🍎 AppleScript<br/>事件创建"]
        E2["☁️ iCloud<br/>自动同步"]
        E3["⏰ 智能提醒<br/>10/30分钟"]
    end
    
    A1 --> B1
    A2 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> C1 & C2 & C3
    C1 & C2 & C3 --> C4
    C4 --> D1 & D2 & D3 & D4
    D1 & D2 & D3 & D4 --> E1
    E1 --> E2 --> E3
    
    style A1 fill:#FFE5E5,stroke:#FF6B6B,color:#000
    style A2 fill:#FFE5E5,stroke:#FF6B6B,color:#000
    style B1 fill:#E5F5FF,stroke:#4ECDC4,color:#000
    style C1 fill:#FFF5E5,stroke:#FFB84D,color:#000
    style C2 fill:#FFF5E5,stroke:#FFB84D,color:#000
    style C3 fill:#FFF5E5,stroke:#FFB84D,color:#000
    style D1 fill:#F0E5FF,stroke:#9B7EBD,color:#000
    style E1 fill:#E5FFE5,stroke:#51CF66,color:#000
```

---

## 🔄 用户使用流程

### 基础工作流

```mermaid
sequenceDiagram
    participant User as 👤 用户
    participant Obsidian as Obsidian
    participant Engine as 🧠 排程引擎
    participant iOS as 📱 iPhone日历
    
    User->>Obsidian: 1. 输入 /daily-assistant
    Obsidian->>Obsidian: 2. 读取4个任务文件
    Obsidian->>Engine: 3. 传递任务数据
    
    Engine->>Engine: 4. 选择排程模式
    Engine->>Engine: 5. 时间段分配
    Engine->>Engine: 6. 任务优先级排序
    
    Engine->>Obsidian: 7. 生成日程表
    Obsidian->>User: 8. 显示确认框
    
    User->>Obsidian: 9. 点击确认
    Obsidian->>iOS: 10. 调用AppleScript
    iOS->>iOS: 11. 创建日历事件
    iOS->>iOS: 12. 设置提醒
    
    iOS-->>User: ✅ 同步完成 (5秒)
    
    Note over User: 可在iPhone查看今日日程
```

---

## 📋 四层任务管理模型

```mermaid
graph LR
    subgraph Layer1 ["⚡ Layer 1: OneDay (今/明)"]
        T1["🔴 极高优先级"]
        T2["📍 必须完成"]
        T3["⏰ 今/明两天"]
    end
    
    subgraph Layer2 ["📅 Layer 2: Short-term (3-7天)"]
        T4["🟠 高优先级"]
        T5["📊 周级规划"]
        T6["🔄 灵活时间"]
    end
    
    subgraph Layer3 ["🎯 Layer 3: Long-term (月+)"]
        T7["🟡 中优先级"]
        T8["📈 目标跟踪"]
        T9["🗓️ 长期展望"]
    end
    
    subgraph Layer4 ["🌀 Layer 4: Habits (每周)"]
        T10["🟢 低优先级"]
        T11["💪 习惯养成"]
        T12["🎁 生活质量"]
    end
    
    style Layer1 fill:#FFE5E5,stroke:#FF6B6B
    style Layer2 fill:#FFE5CC,stroke:#FFB84D
    style Layer3 fill:#FFFFE5,stroke:#F1C40F
    style Layer4 fill:#E5FFE5,stroke:#51CF66
```

---

## 🧠 三种排程模式对比

```mermaid
graph TD
    A["选择排程模式?"] 
    
    A -->|项目冲刺/面试准备| B["🧠 工作模式"]
    A -->|周末/恢复日| C["🌿 休闲模式"]
    A -->|日常工作日| D["🔀 混合模式"]
    
    B --> B1["⏰ 09:00-21:00"]
    B --> B2["📊 80% Work : 20% Habit"]
    B --> B3["💡 Max 2个轻习惯"]
    B --> B4["👑 推荐用于: 深度专注"]
    
    C --> C1["⏰ 10:00-22:00"]
    C --> C2["📊 30% Work : 70% Habit"]
    C --> C3["🎉 3-4个主习惯"]
    C --> C4["🏖️ 推荐用于: 身心放松"]
    
    D --> D1["⏰ 09:00-21:00"]
    D --> D2["📊 60% Work : 40% Habit"]
    D --> D3["⚖️ 2-3个中等习惯"]
    D --> D4["⭐ 推荐用于: 日常使用"]
    
    style A fill:#E5F5FF,stroke:#4ECDC4
    style B fill:#FFE5E5,stroke:#FF6B6B
    style C fill:#E5FFE5,stroke:#51CF66
    style D fill:#FFF5E5,stroke:#FFB84D
    style B4 fill:#FFE5E5,stroke:#FF6B6B
    style C4 fill:#E5FFE5,stroke:#51CF66
    style D4 fill:#FFF5E5,stroke:#FFB84D
```

---

## 🔄 智能任务分类流程

```mermaid
flowchart LR
    A["🎤 用户输入<br/>明天上午准备面试"] 
    
    A --> B{"关键词分析"}
    
    B -->|发现 '明天'| C["📍 目标日期: 明天"]
    B -->|发现 '上午'| D["⏰ 时间偏好: 上午"]
    B -->|任务类型| E["🏷️ 任务性质: 面试准备"]
    
    C & D & E --> F["✅ 自动分类"]
    
    F -->|OneDay| G["📝 写入 01_OneDay.md<br/>截止: 明天<br/>优先级: ⏫高<br/>备注: 上午优先"]
    
    G --> H["✨ 下次/daily-assistant<br/>自动包含此任务"]
    
    style A fill:#FFE5E5,stroke:#FF6B6B,color:#000
    style B fill:#E5F5FF,stroke:#4ECDC4,color:#000
    style F fill:#FFF5E5,stroke:#FFB84D,color:#000
    style G fill:#E5FFE5,stroke:#51CF66,color:#000
    style H fill:#F0E5FF,stroke:#9B7EBD,color:#000
```

---

## ⏱️ 时间段分配演示（混合模式）

```mermaid
xychart-beta
    x-axis [09:00, 10:00, 11:00, 12:00, 13:00, 14:00, 15:00, 16:00, 17:00, 18:00, 19:00, 20:00, 21:00]
    y-axis "任务强度" 0 --> 100
    line [80, 85, 80, 70, 60, 50, 40, 45, 50, 45, 70, 75, 60]
    
    title "混合模式 - 每日能量曲线 (推荐日常使用)"
```

**时间解释**:
- **09:00-12:00 (上午)**: 高强度，完成1个核心OneDay任务
- **12:00-13:00**: 午餐休息 (🍽️ 30分钟前提醒)
- **13:00-15:00**: 中强度，短期学习任务
- **15:00-17:00**: 低强度，习惯时间
- **18:00-18:30**: 晚餐休息 (🍽️ 30分钟前提醒)
- **18:30-21:00**: 中-高强度，项目工作

---

## 📊 数据流向图

```mermaid
graph TB
    subgraph Input ["🎯 输入源"]
        I1["手动编辑任务文件"]
        I2["/daily-assistant 快速添加"]
        I3["从Inbox迁移"]
    end
    
    subgraph Storage ["💾 存储层 (Markdown)"]
        S1["01_OneDay.md"]
        S2["02_Short-term.md"]
        S3["03_Long-term.md"]
        S4["04_Habits.md"]
    end
    
    subgraph Processing ["🔄 处理层"]
        P1["Dataview查询"]
        P2["优先级计算"]
        P3["能量分配"]
    end
    
    subgraph Output ["📤 输出层"]
        O1["仪表板可视化"]
        O2["iOS日历事件"]
        O3["周复盘报告"]
    end
    
    Input --> Storage
    Storage --> Processing
    Processing --> Output
    
    style Input fill:#FFE5E5,stroke:#FF6B6B
    style Storage fill:#E5F5FF,stroke:#4ECDC4
    style Processing fill:#FFF5E5,stroke:#FFB84D
    style Output fill:#E5FFE5,stroke:#51CF66
```

---

## 🎨 颜色编码系统

### 优先级颜色

```
🔴 ⏫ 高优先级 (Red)
   - 必须完成
   - OneDay任务
   - 紧急截止

🟠 🟡 中优先级 (Orange/Yellow)
   - 应该完成
   - 短期任务
   - 灵活截止

🟢 ⬇️ 低优先级 (Green)
   - 可以延后
   - 长期目标
   - 随时完成

🔵 💙 习惯活动 (Blue)
   - 循环重复
   - 身心健康
   - 优先级外
```

### 模式颜色

```
🧠 工作模式 → 红色主题
   聚焦、紧张、高效

🌿 休闲模式 → 绿色主题
   放松、舒适、温和

🔀 混合模式 → 橙色主题
   平衡、中等、协调
```

---

## 📈 可视化层级结构

```mermaid
graph TD
    subgraph Dashboard ["🎛️ 仪表板总面板<br/>00_助手总面板.md"]
        D1["🔗 快速链接<br/>一键打开任务文件"]
        D2["📝 今日概览<br/>Dataview动态查询"]
        D3["🔥 热力图<br/>12周完成度"]
        D4["📊 Tracker图表<br/>习惯统计"]
        D5["📅 日历视图<br/>月度规划"]
    end
    
    Dashboard --> Q1["查看每日任务"]
    Dashboard --> Q2["追踪习惯完成"]
    Dashboard --> Q3["回顾周度成果"]
    Dashboard --> Q4["规划月度目标"]
    
    style Dashboard fill:#F0E5FF,stroke:#9B7EBD
    style D1 fill:#FFE5E5,stroke:#FF6B6B
    style D2 fill:#E5F5FF,stroke:#4ECDC4
    style D3 fill:#FFF5E5,stroke:#FFB84D
    style D4 fill:#E5FFE5,stroke:#51CF66
    style D5 fill:#FFE5F5,stroke:#FF6EC7
```

---

## 🤖 自动化工作流

```mermaid
graph LR
    A["📝 用户输入"] -->|关键词| B{"智能分类<br/>引擎"}
    
    B -->|今天/明天| C["OneDay<br/>高优先级"]
    B -->|这周/3天| D["Short-term<br/>周级规划"]
    B -->|以后/下月| E["Long-term<br/>目标追踪"]
    B -->|每周/固定| F["Habits<br/>循环活动"]
    
    C --> G["自动写入<br/>相应文件"]
    D --> G
    E --> G
    F --> G
    
    G --> H["下次排程<br/>自动包含"]
    
    style B fill:#E5F5FF,stroke:#4ECDC4,color:#000,stroke-width:3px
    style H fill:#E5FFE5,stroke:#51CF66,color:#000,stroke-width:3px
```

---

## 📱 iOS同步机制

```mermaid
sequenceDiagram
    participant Obsidian as Obsidian<br/>SKILL.md
    participant Script as AppleScript<br/>执行引擎
    participant System as macOS<br/>日历系统
    participant Cloud as ☁️ iCloud
    participant iPhone as 📱 iPhone
    
    Obsidian->>Script: 1. 传递日程数据<br/>(JSON格式)
    
    Script->>System: 2. 清除当日旧事件
    Script->>System: 3. 创建新事件
    
    loop 为每个事件
        Script->>System: 设置标题、时间
        Script->>System: 添加提醒 (10/30分)
        Script->>System: 设置备注信息
    end
    
    System->>Cloud: 4. 同步到iCloud
    Note over Cloud: 自动加密、上传
    
    Cloud->>iPhone: 5. 推送更新
    Note over iPhone: iCloud自动检查更新
    
    iPhone->>iPhone: 6. 刷新日历视图
    iPhone-->>Obsidian: ✅ 完成同步
    Note over Obsidian: (耗时: 5秒)
```

---

## 🎯 功能依赖关系

```mermaid
graph TB
    subgraph Core ["核心功能"]
        A["📋 任务存储<br/>Markdown文件"]
        B["🧠 排程算法<br/>时间分配"]
        C["📱 iOS同步<br/>AppleScript"]
    end
    
    subgraph Enhanced ["增强功能"]
        D["🔥 热力图"]
        E["📊 统计图表"]
        F["📈 Dataview"]
        G["📅 日历视图"]
    end
    
    subgraph Smart ["智能特性"]
        H["🤖 自动分类"]
        I["⚡ 能量感知"]
        J["🍽️ 餐点提醒"]
    end
    
    A --> B
    B --> C
    A --> H
    B --> I
    A --> D & E & F & G
    H --> B
    I --> B
    J --> C
    
    style Core fill:#FFE5E5,stroke:#FF6B6B
    style Enhanced fill:#E5F5FF,stroke:#4ECDC4
    style Smart fill:#FFF5E5,stroke:#FFB84D
```

---

## 📊 性能指标

```mermaid
graph LR
    A["输入"] 
    -->|<100ms| B["分类"]
    -->|<200ms| C["排程"]
    -->|<500ms| D["生成"]
    -->|<2s| E["确认"]
    -->|<5s| F["iOS同步"]
    
    F -->|✅| G["完成"]
    
    Note over A,G: ⚡ 总耗时: 3-5秒
    
    style A fill:#FFE5E5
    style G fill:#E5FFE5
    style F fill:#FFF5E5,stroke-width:3px
```

---

## 🔐 数据安全流程

```mermaid
graph TD
    A["本地Markdown文件<br/>07.个人/🗓️ 日常助手/"]
    -->|Obsidian读取| B["内存处理"]
    -->|AppleScript调用| C["macOS Calendar"]
    -->|iCloud加密传输| D["☁️ iCloud服务器"]
    -->|端到端加密| E["📱 iPhone日历"]
    
    Note over A: ✅ 完全本地<br/>无云同步
    Note over C,E: ✅ iCloud加密<br/>Apple管理
    
    style A fill:#E5FFE5,stroke:#51CF66
    style E fill:#E5FFE5,stroke:#51CF66
```

---

## 🚀 系统优化建议

### 当前版本 (v1.0)
```
✅ 核心功能完整
✅ Obsidian原生集成
✅ iOS无缝同步
✅ 离线工作能力
```

### 下一版本计划 (v1.1+)
```
🔮 AI任务优化建议
🔮 团队协作模式
🔮 自动生成周报
🔮 Telegram快速添加
🔮 Android Calendar支持
```

---

**完整技术细节详见**: [SKILL.md](../skills/daily-assistant/SKILL.md)
