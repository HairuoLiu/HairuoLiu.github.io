# 英 → 西 → 英 回译差异对比工具

一个纯静态、零后端的浏览器端翻译回译分析工具。它把用户输入的英文先翻译成西班牙语，再把西语回译成英文，并逐句对比原文与回译的差异，给出变化成因、人写化改写建议与 AI 检测百分比参考。

**在线演示：** https://hairuoliu.github.io/roundtrip-diff/

**当前版本状态：** 已部署于 GitHub Pages；变化清单默认折叠；所有文档位于 `docs/` 与 `PROGRESS.md`。

---

## 1. 项目简介

工具解决一个具体问题：同一段英文经过「英文 → 西班牙语 → 英文」两步翻译后，通常不会回到完全相同的文本。观察这些回译变化，可以直观看到机器翻译对习语、语气、词义和句式的影响，也可作为英文写作「去 AI 腔」的辅助参考。

全部计算在浏览器本地完成。翻译请求直接发往 Google 翻译公共端点；AI 检测在用户自带 key 时直接发往 Sapling / GPTZero。项目没有服务器、没有数据库、没有密钥托管。

---

## 2. 核心能力

| 模块 | 能力 | 说明 |
|---|---|---|
| 翻译链路 | en → es → en | 顶部三框默认折叠在同一容器内，点击标题展开；支持自动翻译、手动翻译与快捷键 `Ctrl/Cmd + Enter` |
| 逐句对比 | 代码式左右 / 上下视图 | 按句对齐，红色删除线标出原文中被替换或删除的词，绿色标出回译中新增的词 |
| 变化清单 | 词语 / 短语 / 句型 | 默认折叠；展开后显示变化 chip、西语中间层片段、成因分类与自然度推断 |
| 成因解释 | 规则驱动 | 分类包括习语意译、词义偏移、口语缩略、措辞重组、合并省略等 |
| 改写建议 | 第三个结果 | 基于 humanizer 规则：删填充词、替换 AI 高频词、加缩略、拆分长句、换自然口语表达；可切换基于回译或原文，文本可编辑 |
| AI 检测百分比 | BYOK | 原文 / 回译 / 改写三行并列，对比本地启发式、Sapling、GPTZero；未配置 key 时明确标注本地估算不是检测器结果 |
| 复制与状态 | 实用功能 | 三个结果框均支持复制；长文本按句分块翻译，失败重试 3 次；异步竞态已处理 |

---

## 3. 页面结构

1. **顶部折叠区**：标题行「翻译链路」；展开后依次为原始英文、西语译文、回译英文。
2. **中部对比区**：按句对齐的左右代码式 diff，可切换「左右 / 上下」视图。
3. **变化清单区**：默认折叠，摘要显示改动数量；展开后列出变化 chip、成因解释、西语中间层与自然度推断。
4. **改写建议区**：逐句显示「原句 → 建议句」与所用技巧，附人工编辑提示。
5. **AI 检测区**：三份文本 × 三种检测来源的百分比对照表；API key 仅存本机 localStorage。

---

## 4. 快速开始

### 4.1 在线使用

直接打开：https://hairuoliu.github.io/roundtrip-diff/

页面加载后会自动翻译内置示例句。粘贴自己的英文后会在 900 ms 防抖后自动执行翻译链路，也可点击「翻译并对比」立即执行。

### 4.2 本地使用

打开 `index.html` 即可。无需安装依赖、无需构建、无需后端服务。

> 注意：本地 `file://` 环境下部分浏览器的剪贴板 API 可能受限；复制到剪贴板功能有 `execCommand` 回退。翻译与 diff 功能不受影响。

---

## 5. 使用流程

1. 在「原始英文」框粘贴英文文本。
2. 翻译链路自动执行：先 en → es，再把西语结果原样送回做 es → en。
3. 在中部对比区查看逐句差异；点击「变化清单」标题展开详细成因。
4. 在「改写建议」区查看更口语、更不像 AI 的候选版本，并按需手动编辑。
5. 如需真实检测百分比，在 AI 检测区填入自己的 Sapling 或 GPTZero key，点击「检测」。

---

## 6. 技术栈

| 层次 | 选型 | 理由 |
|---|---|---|
| 页面 | 单文件 HTML + 内联 CSS / JavaScript | 零构建、零依赖、可直接由 GitHub Pages 发布 |
| 翻译 | Google 翻译公共端点 `translate.googleapis.com/translate_a/single?client=gtx` | 浏览器直连，响应带 `Access-Control-Allow-Origin: *`；非官方端点，无 SLA |
| 差异算法 | LCS 动态规划 + 单调游标句对齐 | 词级 diff 与短语聚合；长文本有降级阈值 |
| 改写建议 | 本地规则表 + 正则映射 | 无需大模型调用；结果可解释、可编辑 |
| AI 检测 | BYOK：Sapling / GPTZero | key 仅存浏览器 localStorage，直接发往厂商，不经过本项目服务器 |
| 部署 | GitHub Pages，分支 `master`，路径 `/roundtrip-diff/` | 复用已开启的个人站 Pages，不需要 Actions、不需要自定义域 |

---

## 7. 目录结构

```text
roundtrip-diff/
├── index.html                          # 单文件应用，全部功能入口
├── README.md                           # 本文件：项目说明与使用指南
├── PROGRESS.md                         # 进度与验证记录
└── docs/
    ├── TECHNICAL_DETAILS.md            # 技术细节表：架构、API、算法、性能、安全
    ├── AGENTS_AND_MILESTONES.md        # Agent 分工与里程碑表
    └── FUTURE_ROADMAP.md               # 未来演进路线图
```

---

## 8. 文档索引

| 文档 | 内容 |
|---|---|
| [README.md](README.md) | 项目概览、功能、快速开始、隐私与限制 |
| [PROGRESS.md](PROGRESS.md) | 迭代进度、验证结果、当前状态 |
| [docs/TECHNICAL_DETAILS.md](docs/TECHNICAL_DETAILS.md) | 数据流、API 契约、算法、性能、安全、兼容性 |
| [docs/AGENTS_AND_MILESTONES.md](docs/AGENTS_AND_MILESTONES.md) | 4 轮工程审查与 5 路 GitHub 部署调研的分工、发现与决策 |
| [docs/FUTURE_ROADMAP.md](docs/FUTURE_ROADMAP.md) | 优先级、工作量、依赖与计划状态 |

---

## 9. 隐私与安全

- **文本流向**：用户文本会发往 Google 翻译端点；启用检测时，三份文本会发往用户所选的 Sapling / GPTZero。项目本身不保存、不上传文本。
- **密钥**：Sapling / GPTZero key 仅存于浏览器 localStorage（`rt_sapling_key`、`rt_gptzero_key`），不写入源码、不经过第三方服务器。
- **第三方脚本**：已移除原先的 jsdelivr analytics 统计脚本；页面运行时不向第三方统计域名上报。
- **XSS**：所有动态文本经 `esc()` 转义后写入 DOM；未使用 `innerHTML` 插入未经转义的用户输入。
- **公开仓库**：源码公开可见。不要在 `index.html` 中写入任何 API key 或私有数据。

---

## 10. 已知限制

1. 翻译接口是 Google 非官方公共端点，可能变更、限流或被封禁；没有 SLA。
2. AI 检测器误报率较高，尤其对非母语写作；短文本会触发 `low_confidence`。百分比只能作为参考信号，不能作为文本是否由 AI 生成的证据。
3. 改写建议是规则驱动的启发式结果，不能替用户编造真实细节；建议中的人工提示必须由用户自行完成。
4. GitHub Pages 为静态托管，无法提供服务端代理或密钥托管。
5. 变化清单与成因解释依赖本地规则表，覆盖的是常见模式，不保证对所有语言现象都准确。

---

## 11. 部署与更新

- 仓库：`HairuoLiu/HairuoLiu.github.io`
- 分支：`master`
- 路径：`roundtrip-diff/`
- 线上地址：https://hairuoliu.github.io/roundtrip-diff/
- Pages 配置：`Deploy from a branch` → `master` → `/(root)`；根目录已有 `.nojekyll`，无需 Actions。

更新方式：覆盖 `roundtrip-diff/index.html` 及相关文档并提交到 `master`；Pages 在数分钟内自动发布。首次部署时实际使用 REST Contents API 提交，commit 为 `08cd9376b6fe04e5c45167d707187b7a610fc0fa`。

---

## 12. 验证记录

- 27 项端到端断言通过：翻译调用、折叠面板、逐句 diff、视图切换、改写规则、三行检测表、百分比解析、请求头、localStorage 读写。
- 真实 Google 翻译示例输出：`I'm not feeling great today, so I'll push the party back. The new coach actually knows how to get things moving.`
- 浏览器端跨域实测：Google 返回 `ACAO: *`；Sapling 预检允许 `Authorization`；GPTZero 预检回显 Origin 并允许 `x-api-key`。
- 折叠改动 DOM 桩测试通过：默认关闭 → 展开 → 收起，计数与文案正确。
- 线上验证：`https://hairuoliu.github.io/roundtrip-diff/` 返回 200；主站 `https://hairuoliu.github.io/` 仍返回 200。

---

## 13. 许可与声明

当前未指定开源许可证，源码按「保留所有权利」处理；如需开放使用，请先由仓库所有者补充 LICENSE 文件。

本项目为实验性工具。翻译结果、检测结果与改写建议均仅供参考，不构成对文本来源或质量的确定性判断。
