# work_skill

Personal Cursor Agent Skills（用户工作区 `~/.cursor/skills`）。

## Skills

| Skill | 用途 |
|-------|------|
| `new-feature-workflow` | 新需求：现状 → 方案对齐 → 再改代码 |
| `plain-code-explain-zh` | 用大白话中文解释代码 |
| `code-evidence-brief-zh` | 基于代码证据简短说明 bug/原因/修复 |
| `debug-with-logs-first` | 先打日志验证再修 bug |
| `documentation-lookup` | 查库/框架最新文档 |

## 安装到本机

```bash
# 若 ~/.cursor/skills 不存在或可整体替换：
git clone https://github.com/harrypoluo/work_skill.git ~/.cursor/skills

# 若已有目录，可拉取合并：
cd ~/.cursor/skills
git remote add origin https://github.com/harrypoluo/work_skill.git   # 仅首次
git pull origin main
```

## 更新

```bash
cd ~/.cursor/skills
git add .
git commit -m "Update skills"
git push
```
