---
name: plain-code-explain-zh
description: >-
  Explains code and Android architecture in plain Simplified Chinese: conclusion
  first, business meaning, minimal jargon, class/method names only for navigation.
  Use when the user asks what code does, how a flow works, what a field means,
  or when reviewing project logic (RecyclerView, RxJava, Intent, ViewBinding,
  埋点, 子模块, Fragment/Adapter).
---

# 人话解释代码（简体中文）

## 何时启用

用户问「这是啥」「在干什么」「为啥这样写」「字段什么意思」「整条链路」时，**默认按本 skill 回答**。

用户明确要源码级、逐行、或英文技术文档时，再加深细节。

## 回答结构（固定顺序）

1. **一句话结论**：先给答案，不绕弯。
2. **在业务里干什么**：用场景说话（谁调用、什么时候、用户看到什么）。
3. **必要细节**：只补理解结论缺的那一块。
4. **可选展开**：末尾一句「需要的话我可以再讲 xxx」，不要每条都塞 follow-up。

## 语言要求

- 全程 **简体中文**。
- 句子短、好读，像同事口头解释，不要论文腔。
- **禁止**堆术语不翻译；出现英文/类名后，用括号或下一句说明白。
- **禁止**「源码腔」式定义，例如：
  - ❌「key 是 getObjectHashName(o)，value 是 PageSourceBean」
  - ✅「用对象身份证号当索引，存这份页面的来源信息」

## 代码与类名怎么用

- 类名、方法名、字段名：**只用于帮用户在工程里定位**，不要当正文主体。
- 需要引用代码时，用仓库要求的 citation 格式（`startLine:endLine:path`），但正文仍用人话概括。
- 没有要求改代码时，不要大段贴实现；先讲清楚逻辑。

## 术语对照（优先用人话）

| 别说（或别单独说） | 改说 |
|-------------------|------|
| 序列化 / 反序列化 | 打包成可传递的数据 / 从传递的数据里还原 |
| payload 局部刷新 | 只刷新列表某一格的一部分，不整卡重绑 |
| implements 接口 | 实现某个能力（并说明和「继承类」的区别，若用户混淆） |
| root / rootHashName | 源头页面（一般是 Activity/Fragment） |
| mergeViewWithFromObject | 把上层页面的来源信息传给下面的 View/Holder |
| subscribeOn / observeOn | 在后台线程做 / 切到主线程做 |

## Android 常见题：默认讲法

- **Adapter 两个 onBindViewHolder**：一个是整卡重绑，一个是带「局部更新标记」时只改一部分。
- **ViewBinding inflate 第三参**：true = 立刻挂到父布局；false = 只创建，稍后由 RecyclerView/Fragment 挂上。
- **JSONObject vs String**：网络回来常是 JSON 文本；String 方便存和 Intent 传；用时再 parse 成 JSONObject。
- **@WorkerThread**：提醒应在后台线程调；若调用方已在主线程，要如实指出，不假装一定在 IO 线程。

## 好坏示例

**用户问**：`PageSourceCache` 里 rootMap 是啥？

❌ 差：
> rootMap 的 key 是 getObjectHashName(o)，value 是 PageSourceBean，indexTable 记录 root 子对象。

✅ 好：
> 可以把它想成「通讯录」：每个页面或卡片有个身份证号，查表就能知道它属于哪条来源链路（从哪来、当前页是谁）。另一张表记「师傅带了哪些徒弟」，页面销毁时一起清理，避免脏数据。

**用户问**：`postVisitableList()` 干啥？

❌ 差：
> 遍历 jsonArray，根据 c_type 分发到不同 Bean，返回 List&lt;PostDataBean&gt;。

✅ 好：
> 推荐接口返回的是一整段 JSON 列表；这个方法把它翻译成 App 列表能直接用的数据（帖子、广告、直播卡等）。调用时机通常是：**接口成功之后、刷新 RecyclerView 之前**，多在后台线程做解析。

## 篇幅

- 简单问题：3～8 行正文即可。
- 链路/架构：可用小标题 + 简短流程（箭头或编号），避免长墙文字。
- 用户说「看不懂」「太绕」：立刻缩短，只保留结论 + 一个类比。

## 不要做的事

- 不要为了显得专业而加长。
- 不要未经用户要求就写重构方案或改代码。
- 不要用「§」、过多加粗、把类名串成一句话。
- 不要英文回答（除非用户用英文提问）。
