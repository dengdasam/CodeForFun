# CodeForFun

个人研究与原型站：城市经济 / 公积金 / 沿海旅居、投资体系、WMS 与 Agent 产品设计、辣椒种植、数学译本与技术架构拆解。

**站点预览**：https://dengdasam.github.io/CodeForFun/

## 仓库概况

| 项 | 值 |
|---|---|
| HTML 页面 | 48（首页自动收录 46，`index.html` / `404.html` 被排除） |
| DOCX 文档 | 4（Agent WMS/TMS 系列，与同名 HTML 成对） |
| 图片 | 35（`城市/浙江/浙江印象地图册/缩略图/`，供地图册页面引用） |
| Markdown | 2（本文件 + `投资/交易体系构成_结构化文档.md`） |
| 目录 | 投资 / 城市（含 5 个子目录）/ WMS与Agent / 产品与工程 / 技术 / 种植 / 数学 / 归档 |

首页 `index.html` 通过 GitHub Trees API 动态读取本仓库全部 `.html`，按所在目录自动分组；新增页面放进对应目录即会出现在站点，**无需改首页逻辑**。

> 2026-12-14 按主题重构目录：原根目录散页与原 `研究/` 大目录已拆分到上述分类，**旧版页面链接失效**，请以本索引或站点首页为准。

## 页面索引

### 投资（6）

- [可转债 ETF 实证评估卡](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E5%8F%AF%E8%BD%AC%E5%80%BAETF_%E5%AE%9E%E8%AF%81%E8%AF%84%E4%BC%B0%E5%8D%A1.html)
- [可转债投资策略研究卡](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E5%8F%AF%E8%BD%AC%E5%80%BA%E6%8A%95%E8%B5%84%E7%AD%96%E7%95%A5_%E7%A0%94%E7%A9%B6%E5%8D%A1.html)
- [投资交易体系总集 · TWR 顶层体系与《股票魔法师》全书](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E6%8A%95%E8%B5%84%E4%BA%A4%E6%98%93%E4%BD%93%E7%B3%BB%E6%80%BB%E9%9B%86_TWR%E9%A1%B6%E5%B1%82%E4%BD%93%E7%B3%BB%E4%B8%8E%E8%82%A1%E7%A5%A8%E9%AD%94%E6%B3%95%E5%B8%88%E5%85%A8%E4%B9%A6.html)
- [查理·比莱洛《20条市场与投资法则》精读](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E6%AF%94%E8%8E%B1%E6%B4%9B20%E6%9D%A1%E6%8A%95%E8%B5%84%E6%B3%95%E5%88%99%E7%B2%BE%E8%AF%BB.html)
- [浮动回撤监控程序 · 产品设计需求（公开版）](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E6%B5%AE%E5%8A%A8%E5%9B%9E%E6%92%A4%E7%9B%91%E6%8E%A7%E7%A8%8B%E5%BA%8F_%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1%E9%9C%80%E6%B1%82_%E5%85%AC%E5%BC%80%E7%89%88.html)
- [《股票魔法师》体系全书 · 逻辑书单执行清单](https://dengdasam.github.io/CodeForFun/%E6%8A%95%E8%B5%84/%E8%82%A1%E7%A5%A8%E9%AD%94%E6%B3%95%E5%B8%88%E4%BD%93%E7%B3%BB%E5%85%A8%E4%B9%A6_%E9%80%BB%E8%BE%91%E4%B9%A6%E5%8D%95%E6%89%A7%E8%A1%8C%E6%B8%85%E5%8D%95.html)

### 城市（2）

- [2025年省份与城市财政收入混排榜 · 99行 × 人口/GDP/财政](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/2025%E5%B9%B4%E7%9C%81%E4%BB%BD%E4%B8%8E%E5%9F%8E%E5%B8%82%E8%B4%A2%E6%94%BF%E6%94%B6%E5%85%A5%E6%B7%B7%E6%8E%92%E6%A6%9C.html)
- [五城气候常年值对比 · 1991–2020](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/five-cities-climate-1991-2020.html)

### 城市/公积金（7）

- [前20城住房公积金资金使用效率 · 个贷率](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E4%B8%AA%E8%B4%B7%E7%8E%8720%E5%9F%8E.html)
- [前20城住房公积金全景总卡 · 六维度整合](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E5%85%A8%E6%99%AF%E6%80%BB%E5%8D%A120%E5%9F%8E.html)
- [前20城公积金缴存人数 vs 常住人口 vs 适龄劳动人数](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E7%BC%B4%E5%AD%98%E4%BA%BA%E6%95%B0%E8%A6%86%E7%9B%96%E7%8E%8720%E5%9F%8E.html)
- [前20城住房公积金缴存基数上下限 · 2026年度对比](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E7%BC%B4%E5%AD%98%E5%9F%BA%E6%95%B0%E4%B8%8A%E4%B8%8B%E9%99%9020%E5%9F%8E.html)
- [2025年度全国公积金缴存额前20城 · 归集总额与人均额度](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E7%BC%B4%E5%AD%98%E9%A2%9D20%E5%9F%8E.html)
- [前20城公积金购房支撑力 · 贷款额度 ÷ 房价](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E8%B4%AD%E6%88%BF%E6%94%AF%E6%92%91%E5%8A%9B20%E5%9F%8E.html)
- [各城市住房公积金2026年度对比](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%85%AC%E7%A7%AF%E9%87%91/%E5%85%AC%E7%A7%AF%E9%87%91%E8%B4%B7%E6%AC%BE2026%E5%B9%B4%E5%BA%A620%E5%9F%8E.html)

### 城市/旅居（5）

- [北海买两居 · 选房推荐卡](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%97%85%E5%B1%85/%E5%8C%97%E6%B5%B7%E4%B8%A4%E5%B1%85%E5%AE%A4%E9%80%89%E6%88%BF%E6%8E%A8%E8%8D%90.html)
- [广西北海 vs 宁波春晓/梅山 · 沿海旅居深度对比](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%97%85%E5%B1%85/%E5%8C%97%E6%B5%B7%E5%AF%B9%E6%AF%94%E5%AE%81%E6%B3%A2%E6%98%A5%E6%99%93%E6%A2%85%E5%B1%B1.html)
- [四城人口结构 vs 房价见底验证](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%97%85%E5%B1%85/%E5%9B%9B%E5%9F%8E%E4%BA%BA%E5%8F%A3%E7%BB%93%E6%9E%84%E4%B8%8E%E6%88%BF%E4%BB%B7%E9%AA%8C%E8%AF%81.html)
- [沿海旅居决策合集 · 六城对比](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%97%85%E5%B1%85/%E6%B2%BF%E6%B5%B7%E6%97%85%E5%B1%85%E5%86%B3%E7%AD%96%E5%90%88%E9%9B%86.html)
- [中国候鸟式养老冬夏双榜合集 · 55城/76城适宜度指数](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%97%85%E5%B1%85/%E4%B8%AD%E5%9B%BD%E5%80%99%E9%B8%9F%E5%BC%8F%E5%85%BB%E8%80%81%E5%AE%9C%E5%B1%85%E6%A6%9C%E5%8D%95%E5%90%88%E9%9B%86.html)

### 城市/浙江（2）

- [印象浙江 · 浙江专题地图集（35幅）](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%B5%99%E6%B1%9F/%E6%B5%99%E6%B1%9F%E5%8D%B0%E8%B1%A1%E5%9C%B0%E5%9B%BE%E5%86%8C.html)
- [浙江省高铁站清单](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E6%B5%99%E6%B1%9F/%E6%B5%99%E6%B1%9F%E7%9C%81%E9%AB%98%E9%93%81%E7%AB%99%E6%B8%85%E5%8D%95.html)

### 城市/宁波（2）

- [落户宁波的养老金测算 v13 · 脱敏版](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%AE%81%E6%B3%A2/%E5%AE%81%E6%B3%A2%E5%85%BB%E8%80%81%E9%87%91%E6%B5%8B%E7%AE%97.html)
- [宁波十区县落户定居全景对比 · 2025官方数据 × 2026房价](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%AE%81%E6%B3%A2/%E5%AE%81%E6%B3%A2%E5%8D%81%E5%8C%BA%E5%8E%BF%E8%90%BD%E6%88%B7%E5%AE%9A%E5%B1%85%E5%AF%B9%E6%AF%94.html)

### 城市/内容（2）

- [城市经济号竞品对标卡](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%86%85%E5%AE%B9/%E5%9F%8E%E7%BB%8F%E7%AC%94%E8%AE%B0%E7%AB%9E%E5%93%81%E5%AF%B9%E6%A0%87%E5%8D%A1.html)
- [竞品深度拆解 · 城经笔记 vs 三土 / 国民经略](https://dengdasam.github.io/CodeForFun/%E5%9F%8E%E5%B8%82/%E5%86%85%E5%AE%B9/%E7%AB%9E%E5%93%81%E6%B7%B1%E5%BA%A6%E6%8B%86%E8%A7%A3.html)

### WMS与Agent（7）

- [Agent WMS/TMS 产品设计方案](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/Agent%20WMS-TMS%20%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1%E6%96%B9%E6%A1%88.html)
- [Agent WMS/TMS 作业承载与优势对比](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/Agent%20WMS-TMS%20%E4%BD%9C%E4%B8%9A%E6%89%BF%E8%BD%BD%E4%B8%8E%E4%BC%98%E5%8A%BF%E5%AF%B9%E6%AF%94.html)
- [Agent WMS/TMS 功能域详细设计](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/Agent%20WMS-TMS%20%E5%8A%9F%E8%83%BD%E5%9F%9F%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1.html)
- [Agent 时代 · 仓储与运输管理范式转移白皮书](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/Agent%20%E6%97%B6%E4%BB%A3_%E4%BB%93%E5%82%A8%E4%B8%8E%E8%BF%90%E8%BE%93%E7%AE%A1%E7%90%86%E8%8C%83%E5%BC%8F%E8%BD%AC%E7%A7%BB_%E7%99%BD%E7%9A%AE%E4%B9%A6.html)
- [WMS 库位选择器设计](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/WMS%E5%BA%93%E4%BD%8D%E9%80%89%E6%8B%A9%E5%99%A8%E8%AE%BE%E8%AE%A1.html)
- [仓储运输 Agent 前端入口设计方案](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/%E4%BB%93%E5%82%A8%E8%BF%90%E8%BE%93Agent%E5%89%8D%E7%AB%AF%E5%85%A5%E5%8F%A3%E8%AE%BE%E8%AE%A1%E6%96%B9%E6%A1%88.html)
- [雪花WMS 系统校验与告警规范 V1.0](https://dengdasam.github.io/CodeForFun/WMS%E4%B8%8EAgent/%E9%9B%AA%E8%8A%B1WMS%E6%A0%A1%E9%AA%8C%E4%B8%8E%E5%91%8A%E8%AD%A6%E8%A7%84%E8%8C%83.html)

### 产品与工程（4）

- [AI 时代的产品设计 · 核心资源中文整理](https://dengdasam.github.io/CodeForFun/%E4%BA%A7%E5%93%81%E4%B8%8E%E5%B7%A5%E7%A8%8B/AI%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1_%E6%A0%B8%E5%BF%83%E8%B5%84%E6%BA%90%E4%B8%AD%E6%96%87%E6%95%B4%E7%90%86.html)
- [强校验配置化 · 更好的设计](https://dengdasam.github.io/CodeForFun/%E4%BA%A7%E5%93%81%E4%B8%8E%E5%B7%A5%E7%A8%8B/%E5%BC%BA%E6%A0%A1%E9%AA%8C%E9%85%8D%E7%BD%AE%E5%8C%96_%E6%9B%B4%E5%A5%BD%E8%AE%BE%E8%AE%A1.html)
- [接口设计手册（通用版）](https://dengdasam.github.io/CodeForFun/%E4%BA%A7%E5%93%81%E4%B8%8E%E5%B7%A5%E7%A8%8B/%E6%8E%A5%E5%8F%A3%E8%AE%BE%E8%AE%A1%E6%89%8B%E5%86%8C_%E9%80%9A%E7%94%A8%E7%89%88.html)
- [Vue 数值输入框组件（带计算器弹窗）](https://dengdasam.github.io/CodeForFun/%E4%BA%A7%E5%93%81%E4%B8%8E%E5%B7%A5%E7%A8%8B/%E6%95%B0%E5%80%BC%E8%BE%93%E5%85%A5%E6%A1%86%E7%BB%84%E4%BB%B6.html)

### 技术（2）

- [Lichess 技术架构拆解](https://dengdasam.github.io/CodeForFun/%E6%8A%80%E6%9C%AF/Lichess%E6%8A%80%E6%9C%AF%E6%9E%B6%E6%9E%84%E6%8B%86%E8%A7%A3.html)
- [Tauri 与 .NET 桌面架构对比](https://dengdasam.github.io/CodeForFun/%E6%8A%80%E6%9C%AF/Tauri%E4%B8%8ENET%E6%A1%8C%E9%9D%A2%E6%9E%B6%E6%9E%84%E5%AF%B9%E6%AF%94.html)

### 种植（4）

- [哈巴纳达 · 广西来宾全年种植日历](https://dengdasam.github.io/CodeForFun/%E7%A7%8D%E6%A4%8D/%E5%93%88%E5%B7%B4%E7%BA%B3%E8%BE%BE%E5%B9%BF%E8%A5%BF%E6%9D%A5%E5%AE%BE%E7%A7%8D%E6%A4%8D%E6%97%A5%E5%8E%86.html)
- [哈巴纳达 · 浙江宁波全年种植日历](https://dengdasam.github.io/CodeForFun/%E7%A7%8D%E6%A4%8D/%E5%93%88%E5%B7%B4%E7%BA%B3%E8%BE%BE%E6%B5%99%E6%B1%9F%E5%AE%81%E6%B3%A2%E7%A7%8D%E6%A4%8D%E6%97%A5%E5%8E%86.html)
- [哈巴纳达食用指南 · 0辣度哈瓦那甜椒](https://dengdasam.github.io/CodeForFun/%E7%A7%8D%E6%A4%8D/%E5%93%88%E5%B7%B4%E7%BA%B3%E8%BE%BE%E9%A3%9F%E7%94%A8%E6%8C%87%E5%8D%97.html)
- [哈拉佩纽 Jalapeño · 品种图鉴与产量](https://dengdasam.github.io/CodeForFun/%E7%A7%8D%E6%A4%8D/%E5%93%88%E6%8B%89%E4%BD%A9%E7%BA%BD%E5%93%81%E7%A7%8D%E5%9B%BE%E9%89%B4.html)

### 数学（2）

- [东京大学数学入学考试 1949–1950 · 中文译本](https://dengdasam.github.io/CodeForFun/%E6%95%B0%E5%AD%A6/%E4%B8%9C%E4%BA%AC%E5%A4%A7%E5%AD%A6%E6%95%B0%E5%AD%A6%E5%85%A5%E8%AF%95_1949-1950_%E4%B8%AD%E6%96%87%E8%AF%91%E6%9C%AC.html)
- [东京大学数学入学考试 1951–1954 · 中文译本](https://dengdasam.github.io/CodeForFun/%E6%95%B0%E5%AD%A6/%E4%B8%9C%E4%BA%AC%E5%A4%A7%E5%AD%A6%E6%95%B0%E5%AD%A6%E5%85%A5%E8%AF%95_1951-1954_%E4%B8%AD%E6%96%87%E8%AF%91%E6%9C%AC.html)

### 归档（1）

- [收藏夹分类汇总](https://dengdasam.github.io/CodeForFun/%E5%BD%92%E6%A1%A3/%E6%94%B6%E8%97%8F%E5%A4%B9%E5%88%86%E7%B1%BB%E6%B1%87%E6%80%BB.html)

## 维护约定

1. **中文标题**：改 `index.html` 的 `TITLE_MAP`（键 = 文件名，不含路径）与 `FALLBACK`（含完整路径），两处保持一致；`FALLBACK` 只在 Trees API 失败时启用。
2. **新增目录**：同步补 `CAT_ICON` 与 `CAT_LABEL`，键为完整目录路径（如 `城市/公积金`），否则侧栏分组只有原始目录名、无图标。
3. **命名**：中文名优先，尽量用下划线或直接连写，避免空格（现有 `Agent WMS-TMS ...` 系列为历史遗留，URL 需逐段编码）。
4. **不动的文件**：`index.html`、`404.html`；`城市/浙江/浙江印象地图册.html` 与其 `缩略图/` 目录必须保持相对位置（页面内用相对路径引用 35 张图）。
5. **大文件**：`归档/收藏夹分类汇总.html` 约 2.3 MB，占仓库体积约三分之一，后续可考虑拆分或转静态资源。
