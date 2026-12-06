# 技术细节

> 适用范围：`roundtrip-diff/index.html`（单文件应用）。本文描述实现事实、接口契约、算法取舍、性能与风险，不重复 README 中的使用说明。

---

## 1. 系统架构

| 层级 | 组件 | 运行位置 | 职责 |
|---|---|---|---|
| 表现层 | 折叠翻译链路、逐句 diff、变化清单、改写建议、检测表 | 浏览器 | 渲染、交互、状态管理 |
| 逻辑层 | 分块、重试、LCS、句对齐、规则表、启发式打分 | 浏览器 JavaScript | 纯计算，无服务端状态 |
| 外部服务 | Google Translate 公共端点 | Google | en → es、es → en |
| 外部服务 | Sapling / GPTZero | 厂商 | 用户自带 key 时的 AI 概率检测 |
| 托管层 | GitHub Pages | GitHub | 静态文件分发、HTTPS |

**核心数据流：**

```text
用户输入英文
  → splitText(≤1000 字符/块)
  → Google Translate en→es
  → 西语中间文本
  → Google Translate es→en
  → 回译英文
  → tokenize + LCS 词级 diff
  → alignSegments 逐句对齐
  → 变化 chip / 成因解释 / 自然度推断
  → humanizeText 规则改写
  → （可选）Sapling / GPTZero 三文本检测
```

无服务器、无数据库、无持久化用户文本。localStorage 仅保存两个 API key。

---

## 2. 外部 API 契约

| 服务 | 方法与端点 | 认证 | 请求关键字段 | 响应关键字段 | CORS 实测 |
|---|---|---|---|---|---|
| Google Translate | `GET https://translate.googleapis.com/translate_a/single` | 无 | `client=gtx`, `sl`, `tl`, `dt=t`, `q` | `data[0][i][0]` 拼接为译文 | `Access-Control-Allow-Origin: *` |
| Sapling | `POST https://api.sapling.ai/api/v1/aidetect` | `Authorization: Bearer <key>` | `texts`（批量）、`key` 旧格式兼容 | `score`（0–1）、`verdict`、`low_confidence` | 预检 200，允许 `Content-Type, Authorization` |
| GPTZero | `POST https://api.gptzero.me/v2/predict/text` | `x-api-key: <key>` | `document` | `documents[0].class_probabilities.ai` | 预检 204，回显 Origin，允许 `content-type, x-api-key` |

**实现要点：**

- Google 接口为非官方公共端点；响应中曾出现 `en_es_2023q1.md` / `es_en_2023q1.md` 模型标签，但该标签不能证明当前线上模型版本。
- `client=gtx` 是 Google Translate 网页前端使用的客户端标识，不是 API key。
- Sapling 三次检测合并为一次 `texts` 批量请求；GPTZero 三次请求并发发出。
- 无 key 时不发起检测请求，显示本地启发式估算并明确标注「非检测器」。
- 401 / 403 表示 key 无效或权限不足；页面按错误处理展示。

---

## 3. 核心算法

| 函数 / 模块 | 输入 | 输出 | 算法与取舍 |
|---|---|---|---|
| `splitText(text, max)` | 长文本 | 分块数组 | 优先按句切分；无空格长串按字符硬切并带 `join` 标记，防止单块超限 |
| `googleTranslate(text, sl, tl)` | 文本、语言方向 | 译文 | 逐块 GET，失败重试 3 次（400/800/1200 ms），解析嵌套 JSON 后拼接 |
| `tokenize(t)` | 字符串 | token 数组 | 空格、Unicode 词、缩写、标点分离；`keyOf` 去变音符并小写，用于跨语言归一化 |
| `lcsPairs(a, b)` | 两个 token 数组 | 匹配索引对 | 动态规划求最长公共子序列；超过阈值时降级为空匹配，避免内存爆炸 |
| `computeDiff(a, b)` | 原文 / 回译 token | 变化片段 | 基于 LCS 匹配间隙聚合为 replace / add / remove |
| `alignSegments(a, b)` | 两组句子 | 单调对齐对 | 单调游标 + 长度预筛，避免贪心倒序与 O(S²L²) 爆炸 |
| `explainChange(p)` | 变化片段 | 类型 + 说明 | 查询习语表、自然表达表、口语缩略表；输出习语意译 / 词义偏移 / 合并省略等 |
| `natScore(text)` | 文本 | 自然度分数 | 缩写、习语加分；AI 高频词、长句、被动语态扣分 |
| `humanizeText(text)` | 回译或原文 | 建议文本 + 技巧列表 | 规则表替换：删填充词、换口语表达、加缩略、拆长句；保留人工提示 |
| `renderDiff(a, b, es)` | 三份文本 | DOM | 逐行渲染、变化 chip、成因说明、自然度结论 |

**差异解释示例：**

| 原文 | 西语中间层 | 回译 | 成因分类 |
|---|---|---|---|
| under the weather | no se encuentra bien | feel bad / not feeling great | 习语意译 |
| take a rain check on | posponer | postpone / push back | 习语意译 |
| manager | entrenador | coach | 词义偏移 |
| get the ball rolling | hacer que las cosas se pongan en marcha | get things moving | 习语意译 / 措辞重组 |

---

## 4. 性能与并发

| 项目 | 重构前 | 当前实现 | 效果 |
|---|---|---|---|
| LCS 内存 | 无上限 | 超过 6,000,000 单元格阈值降级 | 防止长文本 O(nm) 内存失控 |
| 句对齐 | 贪心可能倒序，最坏 O(S²L²) | 单调游标 + 长度预筛 | 避免重复扫描与倒序 |
| Sapling 检测 | 3 次独立请求 | 1 次 `texts` 批量请求 | 请求数减少 2 次 |
| GPTZero 检测 | 串行或重复渲染 | 3 次并发，最终渲染 1 次 | 渲染次数由 8 降为 1 |
| 检测并发 | 多次点击互相覆盖 | `detectId` + `detectPending` | 防止重复扣费与结果错乱 |
| 翻译竞态 | 快速输入可能旧结果覆盖新结果 | `runId` 递增校验 | 仅最新任务写 DOM |
| 队列操作 | `Array.shift()` | 游标索引 | 避免 O(n) 删除开销 |

---

## 5. 安全与隐私

| 风险 | 处理方式 |
|---|---|
| 用户文本泄露 | 无服务器留存；文本仅发往 Google 与用户主动启用的检测厂商 |
| API key 泄露 | key 只存 localStorage，不写入源码；公开仓库中无硬编码 key |
| XSS | 动态文本统一 `esc()` 转义；避免未转义用户输入进入 `innerHTML` |
| 第三方统计 | 已移除 `analytics.global.js`；运行时不向统计域名上报 |
| 混合内容 | 所有外部资源与 API 均为 HTTPS；GitHub Pages 默认 HTTPS |
| 剪贴板权限 | HTTPS 下使用 `navigator.clipboard`，失败回退 `execCommand` |
| 仓库公开 | 源码可见；文档明确禁止在源码中写入 key |

---

## 6. 兼容性

| 项目 | 处理 |
|---|---|
| Safari < 16.4 | 移除 lookbehind 正则，避免整页 `SyntaxError` |
| Unicode / 西语变音符 | `keyOf` 使用 NFD 去变音符后小写，提升跨语言匹配 |
| 移动端 | 响应式布局；diff 视图可切换上下排布 |
| 键盘操作 | 折叠标题支持 Enter / 空格；翻译快捷键 `Ctrl/Cmd + Enter` |
| 无障碍 | 折叠标题带 `role="button"`、`tabindex="0"` 与 `aria-expanded` |

---

## 7. 验证矩阵

| 验证项 | 方法 | 结果 |
|---|---|---|
| 脚本语法 | `node --check` 提取 `<script>` | 通过 |
| 端到端功能 | 27 项 DOM 桩断言 | 通过 |
| 真实翻译 | 真实 Google 请求示例句 | 输出与预期一致 |
| CORS | curl 带 `Origin: https://hairuoliu.github.io` 的 GET / OPTIONS | Google 200 + ACAO `*`；Sapling 200；GPTZero 204 |
| Pages 可达 | `curl -I` 线上 URL | 200 |
| 主站影响 | `curl -I https://hairuoliu.github.io/` | 200，未受影响 |
| 折叠交互 | DOM 桩测试默认关闭 → 展开 → 收起 | 通过 |
| 文件一致性 | 远端 blob 大小与本地字节数比对 | 均为 54,421 B（折叠改动前版本）；当前本地版本为 55,709 B，待同步 |

> 注：远端当前文件为部署时的 54,421 B 版本；本地 55,709 B 版本包含「变化清单默认折叠」改动，尚未同步到 GitHub Pages。

---

## 8. 已知技术债

| 编号 | 问题 | 影响 | 建议 |
|---|---|---|---|
| TD-01 | Google 翻译为非官方端点 | 无 SLA，可能变更或限流 | 生产化改官方 Translation API + 服务端代理 |
| TD-02 | 检测器短文本低置信度 | 百分比不稳定 | UI 已标注；引导输入 ≥300–500 字符 |
| TD-03 | 规则表覆盖面有限 | 习语 / 句式识别不完整 | 持续扩充规则表或引入轻量模型 |
| TD-04 | 无自动化测试流水线 | 回归依赖手动脚本 | 增加 GitHub Actions + Node 测试 |
| TD-05 | GitHub 连接器无写权限 | 自动部署受阻 | 使用有写权限 token 或调整 App 授权 |
| TD-06 | 文档与代码同仓子目录 | 文档以静态文件形式暴露 | 可接受；如需渲染需启用 Jekyll 或独立文档站 |
