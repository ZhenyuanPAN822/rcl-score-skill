# 聊天关系K线 · rcl-score

> 把两个人的聊天记录画成 K 线图——看你和 TA 的关系曲线。

像读股票 K 线一样读一段关系：一句暧昧称呼把"价格"拉涨，一次冷战让它下探，一次解释和修复又把它拉回来。

## 它能给你什么

- **K 线 + 成交量**：每根 bar 看那段时间的关系强度变化、互动密度
- **MA / 布林带 / MACD / RSI / KDJ**：你熟悉的技术指标，本地计算，零等待
- **每根 K 线的事件归因**：鼠标悬停 → 「这天主要是 *亲昵 +1.4 / 互动 -1.15* 在拉动」+ 4 条最有代表性的关键消息
- **多周期**：5m / 15m / 30m / 1h / 2h / 4h / 日 / 周 / 月 / 季 / 年

## 工作流程

调用这个 skill 后，IDE 里的 LLM 会：

1. 从 GitHub 帮你下载 [relationship-candlestick-lab](https://github.com/ZhenyuanPAN822/relationship-candlestick-lab) 项目（如果还没下载）
2. 装好 Python 依赖
3. 引导你给一个聊天导出文件（微信 CSV / JSON / 纯文本）
4. 由 LLM 按 v3.1 语义规则给每段对话打分
5. 调本地前端把结果渲染成 K 线图

## 前置要求

- **Python 3.9+**（[python.org/downloads](https://www.python.org/downloads/)，Windows 安装时勾上 *Add Python to PATH*）
- **git**（[git-scm.com/downloads](https://git-scm.com/downloads)）
- 一份**两个人**的聊天导出文件

支持的聊天导出格式：
- 微信 CSV（推荐，pywxdump / Memotrace 都可以）
- JSON 或纯文本（每行 `YYYY-MM-DD HH:MM[:SS] sender: message`）

## 隐私

**全程在你本地处理，聊天数据不上传任何云端。** 评分由你 IDE 里的 LLM 直接完成。

## 触发方式

任何一句话都行，比如：
- `/rcl-score`
- "帮我把这段聊天画成 K 线"
- "score my chat"

## 项目源码

https://github.com/ZhenyuanPAN822/relationship-candlestick-lab

License: 见仓库 LICENSE 文件
