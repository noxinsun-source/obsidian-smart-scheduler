# 📤 发布到GitHub指南

完整的项目发布流程和说明

---

## 🎯 项目信息

```
项目名称:     Obsidian Smart Scheduler
简称:         daily-assistant
版本:         1.0.0
发布日期:     2026-05-04
许可证:       MIT
主要语言:     Markdown + AppleScript
```

---

## 📊 项目规模

| 指标 | 数值 |
|:---:|:---:|
| 文件数 | 15个 |
| 总大小 | 152 KB |
| 代码行数 | 3,782行 |
| 文档行数 | 2,400+行 |
| 中英双语 | ✅ 完整 |
| 流程图 | ✅ 10+个 |
| 功能数 | ✅ 25+个 |

---

## 🚀 快速推送 (5分钟)

### 第一步：创建GitHub仓库

1. 访问 [https://github.com/new](https://github.com/new)
2. 填写信息：
   ```
   Repository name: obsidian-smart-scheduler
   Description: 📱 Obsidian + iPhone 无缝日程管理系统
   Visibility: Public ✅
   Initialize with: 不勾选 (我们用本地repo)
   ```
3. 创建仓库

### 第二步：本地初始化和推送

```bash
# 进入项目目录
cd /tmp/obsidian-daily-assistant

# 初始化git
git init

# 添加所有文件
git add .

# 首次提交
git commit -m "🎉 Initial commit: Obsidian Smart Scheduler v1.0

- 📋 4类任务管理 (OneDay/Short-term/Long-term/Habits)
- 🧠 3种智能排程模式 (Work/Leisure/Hybrid)
- 📱 iOS日历原生同步 (AppleScript + iCloud)
- 📊 7+种可视化 (Heatmap/Dataview/Tracker/Calendar)
- 🤖 智能自动化 (自动分类/能量感知/餐点提醒)
- 📚 3,600+行中英文档
- 🎨 Mermaid流程图 (10+个)
- MIT开源许可证

完整功能列表见 docs/FEATURES.md
快速开始指南见 INSTALL.md
架构设计说明见 docs/ARCHITECTURE.md"

# 添加远程仓库
git remote add origin https://github.com/YOUR_USERNAME/obsidian-smart-scheduler.git

# 重命名分支为main (GitHub默认)
git branch -M main

# 推送到GitHub
git push -u origin main
```

### 第三步：验证发布

1. 访问 GitHub 仓库: `https://github.com/YOUR_USERNAME/obsidian-smart-scheduler`
2. 检查:
   - ✅ README.md 显示正确
   - ✅ 所有15个文件已上传
   - ✅ Commit历史正确
   - ✅ License显示为MIT

---

## 📝 提交信息模板

如果后续有更新，使用以下commit格式：

### 功能添加
```bash
git commit -m "✨ Add feature: [功能名称]

- 📝 简要说明
- 🎯 实现目标
- 🔗 相关文件"
```

### Bug修复
```bash
git commit -m "🐛 Fix: [问题描述]

- 🔍 问题原因
- ✅ 解决方案
- 📌 受影响范围"
```

### 文档更新
```bash
git commit -m "📖 Docs: [更新内容]

- 📚 更新范围
- 📝 主要改动"
```

### 版本升级
```bash
git commit -m "🔖 Release: v1.1.0

- ✨ 新功能列表
- 🐛 修复列表
- 📈 性能优化
- 📚 文档更新"
```

---

## 🌟 推荐发布步骤

### Step 1: 本地验证 ✅
```bash
# 检查所有文件
ls -la /tmp/obsidian-daily-assistant/

# 验证README渲染
cat README.md | head -50

# 检查Markdown语法
find ./docs -name "*.md" -exec wc -l {} \;
```

### Step 2: 创建GitHub仓库
- 访问 github.com/new
- 输入仓库名: `obsidian-smart-scheduler`
- 输入描述: `📱 Obsidian + iPhone 无缝日程管理系统`
- 设为Public
- **不要初始化** README/License/gitignore

### Step 3: 推送代码
```bash
cd /tmp/obsidian-daily-assistant
git init
git add .
git commit -m "🎉 Initial commit: Obsidian Smart Scheduler v1.0"
git remote add origin https://github.com/YOUR_USERNAME/obsidian-smart-scheduler.git
git branch -M main
git push -u origin main
```

### Step 4: GitHub设置
在仓库页面进行以下设置：

1. **Settings** → **General**:
   - ✅ Public repository
   - 描述: "📱 Obsidian + iPhone 无缝日程管理系统"
   - 主题 (Topics): `obsidian`, `task-management`, `calendar`, `automation`, `macos`, `ios`

2. **Settings** → **Code and automation** → **Pages**:
   - Build from: None (暂不需要，可后续启用)

3. **Settings** → **About**:
   - ✅ 同步README
   - ✅ 显示许可证

### Step 5: 增强可见性

1. **创建Releases**:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

2. **在GitHub上**:
   - Releases → Create a new release
   - Tag: v1.0.0
   - Title: "Obsidian Smart Scheduler v1.0.0"
   - 描述: 复制 FEATURES.md 的亮点部分

3. **添加Topics** (右上角About编辑):
   - obsidian
   - task-management
   - scheduling
   - ios-calendar
   - productivity
   - open-source

---

## 📢 发布后的推广

### GitHub相关
- [ ] 星标自己的项目 ⭐
- [ ] 在README中添加GitHub Stats
- [ ] 提交到 Awesome 列表 (obsidian, productivity)
- [ ] 发起Discussions

### 社交媒体
- [ ] 在社交媒体分享项目
- [ ] 写一篇介绍文章
- [ ] 录一个演示视频

### 文档补充
- [ ] 添加GIF演示 (README)
- [ ] 创建常见问题页面 (FAQ)
- [ ] 录制教程视频
- [ ] 翻译到其他语言

---

## 🔧 Git常用命令参考

```bash
# 查看状态
git status

# 查看提交历史
git log --oneline

# 查看远程设置
git remote -v

# 更新代码
git pull origin main

# 删除本地分支
git branch -d branch-name

# 查看标签
git tag -l

# 创建标签
git tag v1.0.0
git push origin v1.0.0

# 更新远程仓库
git push origin main

# 同步上游更改
git fetch origin
git merge origin/main
```

---

## ⚠️ 常见问题

### Q: 如何修改已推送的commit?

A: 不建议修改，但如果必须：
```bash
git commit --amend                    # 修改最后一个commit
git push origin main --force          # 强制推送 (谨慎!)
```

### Q: 如何删除远程分支?

A: 
```bash
git push origin --delete branch-name
```

### Q: 如何回滚到之前的版本?

A:
```bash
git revert <commit-hash>    # 创建新commit回滚
git reset --hard <hash>     # 硬回滚 (小心!)
```

### Q: 如何处理merge冲突?

A:
1. 手动编辑冲突文件
2. 解决标记 (<<<, ===, >>>)
3. `git add .`
4. `git commit -m "Merge conflict resolved"`
5. `git push`

---

## 📈 GitHub活动设置

为了项目更活跃，建议：

1. **定期更新**:
   - 每月检查issue和pull requests
   - 定期发布新版本
   - 回应用户反馈

2. **开启功能**:
   - ✅ Issues (问题报告)
   - ✅ Discussions (讨论)
   - ✅ Releases (版本发布)
   - ✅ Wiki (文档扩展)

3. **自动化**:
   - GitHub Actions (可选，CI/CD)
   - 问题自动标签
   - 欢迎机器人

---

## 🎯 首次发布检查清单

在执行 `git push` 前，确保：

- [ ] README.md 格式正确，Markdown渲染无误
- [ ] 所有链接都指向正确的文件
- [ ] LICENSE 文件存在 (MIT)
- [ ] .gitignore 包含 OS 文件
- [ ] 没有敏感信息 (API keys, 密码等)
- [ ] 文件编码为UTF-8
- [ ] 文件权限正确
- [ ] 不包含大文件 (>100MB)
- [ ] 不包含二进制文件 (除非必要)
- [ ] FEATURES.md 中的所有功能都有说明
- [ ] ARCHITECTURE.md 中的图表都能渲染
- [ ] INSTALL.md 的步骤都可执行

---

## 🎊 发布成功！

推送后，你会得到：

✨ GitHub仓库
📊 项目展示页面
🌟 社区贡献机会
📈 项目成长
🤝 用户反馈
💡 改进建议

---

## 📚 进一步优化

### v1.1 计划
- [ ] 添加项目徽章 (build, coverage, downloads)
- [ ] 创建 CODE_OF_CONDUCT.md
- [ ] 创建 CONTRIBUTING.md
- [ ] 创建 CHANGELOG.md
- [ ] 添加 GitHub Actions CI/CD

### v2.0 展望
- [ ] 支持 Android Calendar
- [ ] AI 任务推荐
- [ ] 团队协作模式
- [ ] Web 界面

---

## 📞 获取帮助

- **GitHub文档**: https://docs.github.com
- **Git教程**: https://git-scm.com/book
- **Markdown指南**: https://guides.github.com/features/mastering-markdown/

---

**准备好了？开始推送吧！** 🚀

```bash
git init
git add .
git commit -m "🎉 Initial commit: Obsidian Smart Scheduler v1.0"
git remote add origin https://github.com/YOUR_USERNAME/obsidian-smart-scheduler.git
git branch -M main
git push -u origin main
```

**项目将在 GitHub 上实时可见！** ✨
