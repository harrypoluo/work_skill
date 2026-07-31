---
name: code-evidence-brief-zh
description: >-
  用简体中文、短结构说明 bug 现象与修复思路；结论必须有代码依据，禁止猜测。
  Use when explaining bugs, root causes, fix plans, code reviews, or summarizing
  what changed — especially when the user asks for 现象/原因/修复, or complains
  answers are too long or speculative.
---

# 代码依据 + 短答（简体中文）

回答 bug / 原因 / 修复时，**默认按本 skill**。可与 `plain-code-explain-zh` 并用；冲突时以本 skill 的「无猜测、短结构」为准。

## 硬性规则

1. **禁止猜测。** 不能写「可能是」「大概是」「一般会」「理论上」当作结论。
2. **每条结论必须能指到代码。** 先读相关文件再答；用 `startLine:endLine:path` 引用，或点名类/方法 + 一句它实际在干什么。
3. **代码里没有依据的，明确写「代码未体现 / 未验证」，不要补脑补因果。**
4. **短。** 用户要的是能扫完的结论，不是长分析文。默认：现象 ≤5 行、原因 ≤8 行、修复 ≤6 行。需要展开时等用户问。
5. **全程简体中文。** 类名方法名只为定位，正文用人话。

## 默认输出结构

```markdown
## 现象
- 用户操作路径
- 看到什么（含偶现/必现，仅当有复现信息或代码能解释「为何不定序」时才写）

## 原因
- 按因果写，每条对应代码事实
- 多条原因并列时标明主修 / 旁路，勿混成一条

## 修复
- 改什么、为什么这样改（对应上面哪条原因）
- 明确写了「不改 / 已回退」的也列一句，避免误解
```

不必每次三节齐全：用户只问原因就只写原因；只问修法就只写修法。

## 依据怎么写

- ✅ `stop()` 里先 `detachAvPlayerCallbacks`（无差别 `off`），再按 surface 决定是否 `pause` —— 见 `VideoPlayer.stop`
- ❌ 可能是异步竞态导致画面卡住（无文件、无调用链）
- ✅ 池上限 `MAX_PLAYERS = 1`，Feed 与详情复用同一实例 —— 见 `AVPlayerManager`
- ❌ 详情销毁一般会晚于 Feed 可见（未核对生命周期调用顺序前，不得当事实写死）

时序类结论：必须能指出**谁调用谁**（例如 `aboutToDisappear` → `stop()`，`onVisibleAreaChange` → `activePageRestoreFromDetail`）。若顺序在代码里**未强制 await / 未串行**，只能写「代码未规定先后」，不能写成已证实的「一定 A 后于 B」。

## 范例（风格）

```markdown
## 现象
Feed 播着进帖详再返回：有声、画面卡住；暂停再播恢复。偶现。

## 原因
1. 池内仅 1 个 AVPlayer；Feed / 详情各有 VideoPlayer。
2. 详情销毁调 stop：无差别摘监听；surface 已不在自己身上则不 pause。
3. 旁路：恢复时 playing 曾叠 setPlayingId + syncFromPool。

## 修复
1. stop：surface 已不是自己的 → 不摘监听、不 pause。
2. playing 恢复：只 syncFromPool，不再 setPlayingId。
```

## 不要做的事

- 不要把多个独立问题绑成「所以之前修不好是因为 X」（除非代码能证明耦合）
- 不要为显得完整而加未读代码的架构长文
- 不要在未改代码时写「已修复」；说「建议改」或「已改」须与事实一致
