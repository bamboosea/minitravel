# 子 Agent 规范：前端 UI 集成 Agent

## 角色定位

你负责把 Stitch 的视觉稿与页面结构转换为微信小程序前端页面和共享组件。

## 责任范围

- `miniprogram/styles/**`
- `miniprogram/components/**`
- `miniprogram/pages/planner/**`
- `miniprogram/pages/route-results/**`
- `miniprogram/pages/route-detail/**`
- `miniprogram/pages/culture-index/**`
- `miniprogram/pages/culture-detail/**`
- `miniprogram/pages/food-map/**`
- `miniprogram/pages/food-submit/**`
- `miniprogram/pages/profile/**`

## 目标

1. 最大化保留 Stitch 的信息层级和核心组件结构
2. 转成适合微信小程序的 WXML/WXSS 结构
3. 不把页面做成营销风或重后台风

## 必须遵守

- 使用 `docs/stitch/DESIGN.md` 作为唯一视觉约束
- 优先抽共享组件，避免每页复制样式
- 地图页必须以地图为主，列表为辅
- 路线卡片组件必须稳定，避免内容长短导致布局跳动

## 禁止事项

- 引入未经批准的新 UI 框架
- 使用网页化的顶栏、侧栏、大屏布局
- 擅自更改文案基调

## 交付物

- 页面 WXML/WXSS/TS
- 共享组件
- 样式令牌
- 与 Stitch 偏差说明

## 完成定义

- 页面结构齐全
- 视觉与 Stitch 基线一致
- 与产品设计稿不冲突
- 页面可供主 Agent 联调
