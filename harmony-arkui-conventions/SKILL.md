---
name: harmony-arkui-conventions
description: >-
  鸿蒙 ArkUI 编码规范与踩坑清单（可持续追加）。在 zuiyou_lite_harmony 写/改
  ArkUI 页面、Stack 浮层、地图叠层、Scroll/Tab、position 定位、hitTestBehavior
  时必须遵循；用户说「记一条鸿蒙坑」「补充鸿蒙规范」时按本 skill 追加条目。
---

# 鸿蒙 ArkUI 编码规范与踩坑

## 何时启用

- 改 `zuiyou_lite_harmony` 的 `.ets` UI（尤其 Stack / 地图 / 浮层按钮）
- 排查「点不了 / 滑不动 / 控件跑位置」类触摸与布局问题
- 用户要求记录新的鸿蒙规范或踩坑

## 工作方式

1. **写代码前**：先读 [pitfalls.md](pitfalls.md) 相关条目，禁止重复踩坑。
2. **写浮层/地图叠层**：默认按「自身尺寸 + `position` 贴边」，禁止全屏壳摆位。
3. **新增规范/踩坑**：追加到 `pitfalls.md`（模板见下），不要改历史条目的结论，可补「补充」段。
4. **改完自检**：浮层是否只占自身命中区域；`position` 是否未混用 `x` 与 `left/bottom`。

## 硬规则（摘要）

| # | 规则 |
|---|---|
| H1 | 地图/全屏底图上的浮层：**组件自身多大点多大**，用 `position` 贴边；禁止 `width/height: 100%` 壳 + `Blank`/`justifyContent` 顶位置 |
| H2 | `position` 贴边只用 `left/top/right/bottom` 一组；**禁止** `x` 与 `bottom`（或 `y` 与 `right`）混用 |
| H3 | 水平 `Scroll` 内的 `Row`：**不要** `layoutWeight`，否则无溢出、横滑失效 |
| H4 | Stack 子组件摆放看父的 `alignContent`；子组件 `.align()` 只管自身内容，不负责在 Stack 里挪位置 |

详情与反例见 [pitfalls.md](pitfalls.md)。

## 追加踩坑模板

用户说「记一条」时，在 `pitfalls.md` 末尾追加：

```markdown
### P-XX 标题（一句话现象）

- **现象**：
- **根因**：
- **规范**：
- **反例** → **正例**：
- **来源**：日期 / 页面或文件
```

编号递增（P-01、P-02…）。`SKILL.md` 硬规则表仅在形成**长期禁令**时同步加一行。
