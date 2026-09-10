# 鸿蒙 ArkUI 踩坑清单

> 可持续追加。Agent 写 UI 前应扫本文件；用户说「记一条鸿蒙坑」时按 SKILL.md 模板追加。

---

### P-01 地图上浮层点不了 / 手势被吞（全屏壳摆位）

- **现象**：
  - 顶栏 Tab 点击、横滑无反应；地图拖动手势异常。
  - 或：右下角「定位/刷新」、底部「进群聊」能点，但中间顶栏整块点不了。
- **根因**：
  - 用 `width/height: 100%` 的 Column/Row 当「摆位壳」，再靠 `Blank` / `justifyContent` 把按钮顶到角落。
  - 壳盖住顶栏区域；再叠 `hitTestBehavior(HitTestMode.None)` 时，空白处穿透路径不稳定，事件常被底层地图（原生 Map/XComponent）吃掉，中间兄弟（TopBar）轮不到。
  - 命中测试是从上往下问：点在最上层**有按钮**的地方能点；点在最上层**空白**（盖住 TopBar 的那块）会穿到地图。
- **规范**：
  1. 地图（或其它全屏底图）是唯一 `width/height: 100%` 的层。
  2. 浮层只包自身内容尺寸，用 `position` 贴边，**不要**全屏壳。
  3. 右侧悬浮：`.position({ right: 16, bottom: 120 })`。
  4. 底部居中：`.position({ left: '50%', bottom: 24 })` + `.translate({ x: '-50%' })`。
  5. 需要穿透空白时，优先缩小命中区域，而不是先铺全屏再 `None`。
- **反例**：

```ts
// ❌ 全屏壳 + None「顶」按钮 —— 易吞顶栏触摸
Column() {
  Blank()
  this.RightActions()
}
.width('100%')
.height('100%')
.hitTestBehavior(HitTestMode.None)
.padding({ right: 16, bottom: 120 })
```

- **正例**：

```ts
// ✅ 自身多大点多大 + position
Column() {
  this.RightActions()
}
.position({ right: 16, bottom: 120 })

Column() {
  this.GroupChatEntry()
}
.position({ left: '50%', bottom: 24 })
.translate({ x: '-50%' })
```

- **同案衍生**：
  - `position({ x: '50%', bottom: 24 })` 会丢掉 `bottom`，控件跑到顶部 → 改用 `left: '50%'` + `bottom`（见硬规则 H2）。
  - `Scroll` 包 `Row` 时加 `layoutWeight(1)` → 横滑失效（见硬规则 H3）。
  - Stack 里返回键/标题挤中间：用满宽 `Row` + `justifyContent(Start/End)`，不要指望子组件 `.align()` 在 Stack 里贴边（见硬规则 H4）。
- **来源**：2026-09-10 / `KunMapPage.ets`（鲲地图主页浮层）

---

<!-- 下一条从 P-02 起追加 -->
