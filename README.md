# work_skill

个人 Cursor Agent Skills 仓库，对应本机目录 `~/.cursor/skills`。  
远程：https://github.com/harrypoluo/work_skill

Agent 写代码、查问题、做需求时会按场景自动选用这些 skill；也可在对话里点名，例如「按 ponytail」「记一条鸿蒙坑」。

---

## Skills 一览

| Skill | 一句话 | 典型什么时候用 |
| --- | --- | --- |
| [plain-code-explain-zh](plain-code-explain-zh/) | 大白话讲代码在干什么 | 「这是啥」「链路怎么走」「字段啥意思」 |
| [code-evidence-brief-zh](code-evidence-brief-zh/) | 有代码依据的短结论，禁止瞎猜 | 「现象/原因/修复」、嫌回答太长或太虚 |
| [debug-with-logs-first](debug-with-logs-first/) | 先打日志验证再改代码 | 修 bug、偶现、卡顿、播放异常 |
| [new-feature-workflow](new-feature-workflow/) | 新需求：先对齐再动手 | 「做个新需求」「实现这个功能」 |
| [documentation-lookup](documentation-lookup/) | 查库/框架的最新文档（Context7） | API、用法、版本差异，不要凭训练数据蒙 |
| [harmony-arkui-conventions](harmony-arkui-conventions/) | 鸿蒙 ArkUI 规范 + 踩坑清单 | 写/改鸿蒙 UI、浮层点不了、记鸿蒙坑 |
| [ponytail](ponytail/) | 能懒则懒：最小可用改动 | 「别过度设计」「最简方案」「ponytail」 |

---

## 各 Skill 介绍

### 1. `plain-code-explain-zh` — 人话解释代码

用简体中文把业务讲清楚：先给结论，再讲谁调用、用户看到什么。  
类名/方法名只用来帮你在工程里定位，正文不堆术语。

**适合：** 读 Android / 业务代码、问「这段在干嘛」。  
**不适合：** 你明确要求逐行源码级讲解时（那时再加深）。

---

### 2. `code-evidence-brief-zh` — 代码依据 + 短答

讲 bug / 原因 / 修复时必须能指到代码；写不出依据就写「代码未体现」，不许「可能是」。  
默认短结构：现象、原因、修复，能扫完。

**适合：** 排查结论、Code Review 摘要、嫌 AI 废话多。  
**可与** `plain-code-explain-zh` **并用**；冲突时以「无猜测、要短」为准。

---

### 3. `debug-with-logs-first` — 先日志后改代码

修 bug 的固定顺序：读代码 → 关键节点打临时日志 → 你回传日志 → 验证假设 → 再改 → 修完删日志。  
假设错了就继续打日志，不许先瞎改一通。

**适合：** 偶现问题、竞态、播放/链路异常。  
**原则：** 根因未证实前不提交业务修复。

---

### 4. `new-feature-workflow` — 新需求工作流

做新功能前先摸现状（逻辑位置、接口、请求时机），要 PRD / 接口 / Figma，划改动边界并给方案，**你点头后再改代码**。  
通过后按最小改动、单一职责收一收。

**适合：** 「写一个新需求」「实现 XX」。  
**硬规矩：** 未对齐前禁止改代码。

---

### 5. `documentation-lookup` — 查最新文档

通过 Context7 MCP 拉库/框架的现行文档，而不是用过期训练记忆答 API。

**适合：** React / Next / 某 SDK「这个 API 怎么用」。  
**不适合：** 纯业务逻辑、本仓代码行为（那些读仓库就行）。

---

### 6. `harmony-arkui-conventions` — 鸿蒙规范与踩坑

鸿蒙 ArkUI 长期规范 + 可追加的踩坑清单（见目录内 `pitfalls.md`）。  
写浮层/地图叠层默认「自身尺寸 + `position` 贴边」，禁止全屏壳摆位。

**已收录：** P-01 地图上浮层点不了 / 手势被吞。  
**追加方式：** 对话里说「记一条鸿蒙坑」，按模板往 `pitfalls.md` 加 P-02…

**适合：** `zuiyou_lite_harmony` 写 UI、查触摸/布局坑。

---

### 7. `ponytail` — 懒人最小方案

能不做就不做；能复用就不新写；一行能搞定不写五十行。  
强度：`lite` / `full`（默认）/ `ultra`。

**适合：** 任何写码、重构、选依赖；你嫌 over-engineering 时。  
**不适合：** 纯知识问答、翻译、写散文。

---

## 安装到本机

```bash
# 若 ~/.cursor/skills 不存在或可整体替换：
git clone https://github.com/harrypoluo/work_skill.git ~/.cursor/skills

# 若目录已在，拉取更新：
cd ~/.cursor/skills
git pull origin main
```

## 更新并推送

```bash
cd ~/.cursor/skills
git add .
git commit -m "Update skills"
git push
```

> 注意：这是**个人 skills 仓**，不要把公司业务代码推到这里；也不要把本仓内容推到公司业务 Git。
