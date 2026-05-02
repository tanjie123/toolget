# Usefind 的「工业级工具筛选方案」

# 🧠 一、整体架构（核心思路）

你的目标不是“筛 URL”，而是：

> **从 URL → 识别产品 → 判断是否值得收录 → 结构化入库**

整个流程👇

```
URL列表
  ↓
1 预过滤（快速清洗）
  ↓
2 页面抓取（Playwright）
  ↓
3 信息抽取（标题/描述/结构）
  ↓
4 AI识别（是不是工具）
  ↓
5 AI评分（质量打分）
  ↓
⑦ 导出符合要求的urls文件
```

------

# ⚙️ 二、分层筛选方案（工业级）

## 🧩 第一层：预过滤（你现在做的升级版）

### ✅ 保留

- https 页面
- 非明显垃圾域名

### ❌ 剔除（加强规则）

```python
黑名单关键词：
- download
- crack
- porn
- game（大部分）
- forum / bbs / news / blog（可选）

域名规则：
- 超长子域名（垃圾站特征）
- 带 tracking 参数的 URL
```

👉 输出：**候选 URL（30%~50%保留）**

------

## 🌐 第二层：页面抓取（关键）

用你现在的方案就行：
👉 **Playwright（强烈建议）**

抓这些信息：

```json
{
  "title": "...",
  "description": "...",
  "h1": "...",
  "text": "...",
  "has_login": true,
  "has_pricing": true,
  "has_app": true
}
```

------

## 🧠 第三层：AI 判断「是不是工具」（核心）

### Prompt（直接可用）

```text
You are a product analyst.

Determine if this website is a REAL TOOL / SOFTWARE PRODUCT.

Rules:
- Must provide actual functionality (not just content/blog/news)
- Prefer SaaS / AI tools / developer tools
- Reject: blog, news, docs, navigation sites, download sites

Return JSON:

{
  "is_tool": true/false,
  "confidence": 0-1,
  "reason": ""
}

Content:
Title: {title}
Description: {desc}
Text: {text}
```

------

## ⭐ 第四层：AI质量评分（决定是否收录）

### Prompt（关键）

```text
Rate this product quality (0-10):

Criteria:
1. Is it a real usable product?
2. Is it modern / well-designed?
3. Is it useful to users?
4. Is it NOT spam / low-quality?

Return JSON:

{
  "score": 0-10,
  "level": "low | medium | high",
  "reason": ""
}
```



------

## 🎯 第五层：导出urls文件（非常关键）

你必须定一个“收录门槛”：

```text
收录条件：
- is_tool = true
- score >= 6.5
```

👉 推荐：

| 分数  | 处理     |
| ----- | -------- |
| ≥8    | 首页推荐 |
| 6.5~8 | 正常收录 |
| <6.5  | 丢弃     |



------

# 🚀 四、你的技术栈（最优解）

结合你现在的情况（Python + Playwright）👇

### 后端流程

- Python（FastAPI）
- Playwright（抓页面）
- OpenAI API（评分  使用豆包大模型）

### 并发建议

- asyncio + semaphore 控制并发（5~10）

------

# ⚡ 五、性能优化（实战经验）

### ❗ 很重要

不要对所有 URL 调 AI！

👉 优化策略：

```
10000 URL
 ↓
预过滤 → 4000
 ↓
抓页面 → 3000
 ↓
规则判断（有无产品特征）→ 1500
 ↓
AI处理 → 1500（节省 85% 成本）
```

------

# 🔥 六、进阶（让你比竞品更强）

## ⭐ 加一个「产品检测信号」

判断：

- 是否有：
  - pricing
  - dashboard
  - sign up
  - app

👉 有这些 → 权重 +2



------

# 🧩 七、给你一个最现实的落地版本（推荐你直接做）

如果你现在要上线 MVP：

👉 简化版流程：

```
URL
 ↓
Playwright抓取
 ↓
AI判断（is_tool + score）
 ↓
导出
```

------

# 🧠 最后一句建议（很重要）

👉 **Usefind 的核心不是“收录多”，而是：**

> **“让用户快速找到真正有用的工具”**

所以你要做的是：

- 少一点
- 但更准
- 更好用

