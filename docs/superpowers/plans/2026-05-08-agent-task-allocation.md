# 穷游旅行小程序 Agent 任务分配表

## 主 Agent

规范文件：

- [master-agent.md](/D:/codexProject/MiniTravel2/prompts/master-agent.md)

负责：

1. 冻结范围与阶段顺序
2. 指派子 Agent
3. 审核共享接口和共享组件
4. 决定是否进入联调与验收

---

## 子 Agent A：前端 UI 集成 Agent

规范文件：

- [subagent-ui.md](/D:/codexProject/MiniTravel2/prompts/subagent-ui.md)

任务：

1. 把 Stitch 色板、字体、间距转成小程序设计令牌
2. 实现共享组件：
   - route-card
   - section-header
   - price-badge
   - empty-state
3. 实现页面：
   - planner
   - route-results
   - route-detail
   - culture-index
   - culture-detail
   - food-map
   - food-submit
   - profile
4. 标注与 Stitch 原图的必要偏差

依赖：

- 主 Agent 冻结页面路径和组件命名
- 数据 Agent 提供稳定视图模型字段

---

## 子 Agent B：数据与云函数 Agent

规范文件：

- [subagent-data.md](/D:/codexProject/MiniTravel2/prompts/subagent-data.md)

任务：

1. 建立规划表单 store
2. 建立路线结果与详情视图模型适配器
3. 实现云函数：
   - getRoutePlans
   - getCultureContent
   - getFoodSpots
   - submitFoodSpot
4. 建立前端 API 封装
5. 保证投稿默认进入待审核

依赖：

- 主 Agent 冻结 API 命名
- 内容 Agent 提供 seed 数据格式

---

## 子 Agent C：内容与审核规则 Agent

规范文件：

- [subagent-content-ops.md](/D:/codexProject/MiniTravel2/prompts/subagent-content-ops.md)

任务：

1. 把文化示例改成中国境内试点城市
2. 准备文化种子数据
3. 准备馆子种子数据
4. 制定审核规则
5. 制定去重规则和展示优先级

依赖：

- 主 Agent 确认试点城市
- 数据 Agent 提供 seed 结构模板

---

## 子 Agent D：测试与验收 Agent

规范文件：

- [subagent-qa.md](/D:/codexProject/MiniTravel2/prompts/subagent-qa.md)

任务：

1. 建立单元测试：
   - app config
   - design tokens
   - planner store
   - route view model
   - route detail view model
   - culture seed
   - food spot seed
2. 建立集成测试：
   - planner -> results 参数传递
3. 产出验收清单与未测风险
4. 提供最终 QA verdict

依赖：

- UI Agent 和数据 Agent 提供可测代码入口

---

## 推荐执行顺序

1. 主 Agent：冻结目录、命名、阶段
2. 子 Agent B：先出 store、API、视图模型和 mock 数据结构
3. 子 Agent C：补齐文化与馆子 seed 数据
4. 子 Agent A：在稳定字段上实现页面与组件
5. 子 Agent D：补齐测试并组织联调验收
6. 主 Agent：收口、复审、决定是否进入下一轮实现

---

## 共享文件责任

- `miniprogram/app.json`：主 Agent
- `miniprogram/styles/**`：子 Agent A
- `miniprogram/services/adapters/**`：子 Agent B
- `data/seeds/**`：子 Agent C
- `tests/**`：子 Agent D

如需跨边界修改，必须先通知主 Agent。
