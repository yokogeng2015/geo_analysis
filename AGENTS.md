# AGENTS.md

## 项目概览
GEO Analyzer - Generative Engine Optimization 分析工具。从 Technical GEO 和 Content GEO 两大维度，共 12 个细分指标，深度分析网页在 AI 搜索引擎中的优化程度。

## 技术栈
- **Framework**: Next.js 16 (App Router)
- **Core**: React 19
- **Language**: TypeScript 5
- **UI**: shadcn/ui + Tailwind CSS 4
- **Charts**: Chart.js + react-chartjs-2
- **PDF**: jsPDF + html-to-image（浏览器原生 SVG foreignObject 渲染，完美支持 oklch/lab）

## 目录结构
```
docs/
├── index.html                 # 静态版入口（GitHub Pages，main 分支 /docs 目录部署）
└── analyzer.bundle.js          # tsup 打包的引擎 IIFE（pnpm run build:static 生成）
src/
── app/
│   ├── api/analyze/route.ts    # GEO 分析 API
│   ├── api/describe-image/route.ts # AI 识图生成 alt（SSE 流式，多模态 LLM）
│   ├── api/optimize-copy/route.ts  # GEO 文案优化（SSE 流式，智能选用 4 大原则 + 总结性总起句）
│   ├── api/extract-text/route.ts   # 截图 OCR 提取文案（SSE 流式，多模态 LLM）
│   ├── layout.tsx              # 根布局
│   ├── page.tsx                # 主页面（URL输入 + 结果展示）
│   └── globals.css             # 全局样式
├── components/
│   ├── radar-chart.tsx         # 雷达图组件（forwardRef 暴露 Chart 实例）
│   ├── pdf-layout.tsx          # PDF 导出布局（平铺双雷达图 + 维度详情）
│   ├── code-suggestion-card.tsx # 代码建议卡片（含语法高亮 + 折叠）
│   ├── dimension-detail.tsx    # 维度详情组件
│   ├── score-gauge.tsx         # 分数仪表组件
│   ├── code-optimizer.tsx      # 代码优化组件（alt 检测 + FAQ Schema）
│   ├── copy-optimizer.tsx      # 文案优化组件（4 大 GEO 原则 + 流式重写）
│   ├── alt-issue-item.tsx      # Alt 问题项（左侧缩略图点击放大 + AI 识图勾选框，memoized + 防抖）
│   ├── image-describe-panel.tsx # 直接识图面板（上传/Ctrl+V 粘贴/拖拽任意图片 → 流式生成描述）
│   └── optimization-modal.tsx  # Comparison Context 优化弹窗（低置信度提示条 / Escape 关闭 / 剪贴板失败反馈）
├── lib/
│   ├── geo-analyzer.ts         # GEO 分析引擎核心逻辑（纯 TS，浏览器/Node 双端通用）
│   ├── code-optimizer.ts       # HTML 代码优化分析（alt 检测增强）
│   ├── static-entry.ts         # 静态版浏览器入口（打包为 window.GeoAnalyzer）
│   ├── pdf-export.ts           # PDF 导出（onclone 修复 lab/oklch 颜色）
│   ├── image-client.ts         # 客户端图片工具（fileToCompressedDataUri：>1.5MB canvas 压缩到 2000px）
│   └── utils.ts                # 工具函数
└── types/
    └── geo.ts                  # 类型定义（含中英文维度映射）
```

## 开发命令
- `pnpm dev` - 启动开发服务
- `pnpm build` - 构建生产版本
- `pnpm start` - 启动生产服务
- `pnpm ts-check` - TypeScript 类型检查
- `pnpm lint` - ESLint 检查
- `pnpm run build:static` - 重新打包静态版引擎到 docs/analyzer.bundle.js（tsup IIFE + minify）

## 静态版（docs/，GitHub Pages）
- **双端同源引擎**：geo-analyzer.ts 与 code-optimizer.ts 为纯 TS（无 Node API），同一份代码服务 `/api/analyze`（analyzeUrl）与浏览器（parseHTML + analyzeParsedPage）
- **导出面**（static-entry.ts → window.GeoAnalyzer）：parseHTML(html, url) / analyzeParsedPage(page, url?) / countEffectiveChars(text) / analyzeHTMLCode(html) / generateFaqSchema(qa) / isMeaninglessAlt(alt)
- **引擎改动同步义务**：修改 geo-analyzer.ts 或 code-optimizer.ts 后必须重跑 `pnpm run build:static`，否则静态版与主站行为漂移
- **docs/index.html 三 Tab**：①页面分析（URL 经公共 CORS 代理抓取，allorigins/codetabs/corsproxy 依次尝试，粘贴 HTML 兜底）②代码优化（analyzeHTMLCode 纯本地）③AI 工具（火山方舟 OpenAI 兼容接口浏览器直连，Key 存 localStorage，可选）
- **GitHub Pages 启用**：仓库 Settings → Pages → Deploy from a branch → main + /docs 目录

## 核心功能
1. **URL 输入与分析**: 用户输入 URL，后端抓取页面 HTML 并分析
2. **Technical GEO 分析**: Crawlability / Content Accessibility / Semantic Structure / Entity & Schema / Internal Context / Metadata & AI Signals
   - **维度去重原则**：H1 唯一归属 Semantic Structure（缺失 -20 / 多个 H1 -10），Content Accessibility 不再评 H1
   - **Content Accessibility**：聚焦 alt 有效性（按覆盖率比例计分，权重 40：`score -= round(无效数/总数 * 40)`，有效 = alt 存在且非 isMeaninglessAlt，与代码优化 tab 同一标准）+ 有效字数（countEffectiveChars：CJK 逐字 + 非 CJK 按词，<300 有效字 -20，低置信度时豁免扣分仅提示）+ 结构化容器（列表与表格均计入，均缺失且 >200 有效字 -10）
   - **提取质量元数据（parseHTML.extractionMeta）**：`{ confidence: high|medium|low, effectiveCharCount, isLikelyTruncated, reasons }`；effectiveCharCount < 120 且存在列表/表格/大脚本数据，或 HTML >60KB 但有效字 <400 → isLikelyTruncated（confidence=low），AnalysisResult.extractionMeta 透传给前端，optimization-modal 据此显示低置信度提示条，Content Accessibility 维度标记 lowConfidence
   - **JSON-LD 解析（collectSchemaTypes）**：递归收集 @graph、数组型 @type 及任意嵌套对象的 @type（深度上限 8），Entity & Schema / FAQ 检测 / HowTo 检测统一使用，避免结构差异误报
   - **CJK 元数据阈值**：Metadata & AI Signals 按中文语境切换（title >30 字、description <60 字 / >160 字；英文维持 60/70/100），AI-friendly 信号判定 description >60 字（CJK）
   - **img 提取**：alt 与 src 顺序无关、兼容多行属性（按属性独立匹配，`(?:^|\s)` 前缀防 data-src 误配）
   - **Semantic Structure**：H1/H2/H3 层级 + 多 H1 检查 + HTML5 语义标签 + 层级跳跃
3. **Content GEO 分析**: Product Facts / Feature Explainability / User Intent / Q&A / Use Cases / Comparison Context / Evidence & Trust
4. **雷达图可视化**: 使用 Chart.js 渲染两个雷达图（支持多站点对比叠加）
5. **代码优化建议**: 使用 react-syntax-highlighter 展示优化代码，原始代码可折叠
6. **代码优化模式**: 粘贴 HTML body，检测 alt 属性问题和 FAQ Schema 缺失；支持 AI 识图生成 alt（输入型号名后，多模态 LLM 识别图片内容并按 Apple 官网风格生成描述）
9. **文案优化模式（优化文案 tab）**: 粘贴描述文字，AI 按 4 大 GEO 原则重写（结论先行 / 场景驱动映射 / 实体精确 / 结构化易读），SSE 流式输出，原文参数原样保留
7. **竞品对比分析**: 基于双方页面真实内容生成对比点（场景化叙事 / 量化数据 / 结构化步骤），引用具体原文并解释 AI 理解差异；每个对比点带 `evidenceSource` 标注证据来源类型
8. **PDF 导出**: 使用 html-to-image（浏览器原生 SVG foreignObject 渲染）导出完整报告，完美支持 Tailwind v4 的 oklch/lab 颜色

## 注意事项
- 分析引擎在 `src/lib/geo-analyzer.ts`，基于正则解析 HTML
- **FAQ 内容提取（parseHTML.faqContent）**：优先 FAQPage JSON-LD schema；无 schema 时按 4 层 DOM 模式兜底（互斥，取第一个命中层）：①`<details>/<summary>` 折叠面板 ②`<dl>` 的 dt/dd 配对 ③class 同时含 faq 与 item/listitem/entry 的列表项内 question/answer 标记位置配对（如索尼 feature-faq-listitem）④id/class 含 faq 的容器内「问句标题（? 结尾）+ 相邻内容」启发式；上限 20 条，question≤200 字、answer≥5 字防误报
- **文本提取（collectContentTexts）**：SPA 页面数据常藏在 script JSON 和标签属性（如华为的 `<input data-xxx="JSON">`）中，提取路径包括：可见段落/列表 → script 块 → 属性值 JSON → body JSON 兜底；处理时先解码实体（`&#34;`/`&lt;`）再反转义 `\"`，避免破坏标签边界
- **引文清洗**：findScenarioTexts/findQuantTexts 通过 FOOTER_NOISE 过滤页脚/客服/备案噪声，按长度+信息密度评分排序，确保引用真实完整句子
- **意图缺口检测（generateIntentGaps）**：对比类关键词收紧——"升级/提升"等高频营销词单独出现不构成对比证据（需"值得升级/升级为/新一代/compared"等明确表述）；表格需内容含对比词才算横评证据（任意表格都算会误判）
- 竞品对比点数据由 `generateComparisonPoints` 生成，API 返回 `comparisonPoints: Record<compUrl, ComparisonPoint[]>`
- 代码建议组件使用深色主题，优化代码有左侧彩色边框区分
- 原始代码默认折叠，点击可展开
- PDF 导出使用 `html-to-image`，基于浏览器原生 SVG `<foreignObject>` 渲染，无需手动处理 `lab()`/`oklch()` 颜色转换
- **AI 识图（/api/describe-image）**：POST `{ imageUrl, modelName? }`，SSE 流式返回 `{delta}`/`{done}`/`{error}`；`imageUrl` 同时支持 **http/https 绝对地址**（服务端代理下载：UA/Referer 防盗链、解码 `&amp;` 实体、8MB 上限）与 **data:image dataURI**（前端上传/粘贴，直接使用，仅校验 base64 长度对应 8MB 上限），统一转 dataURI 后调用 doubao-seed-2-0-lite 多模态模型；前端通过 `src/lib/ai-describe-client.ts` 的 `streamAltDescription`（fetch `body.getReader()` 逐帧解析 SSE）消费；列表项支持勾选多选后「一键 AI 识图」按列表顺序**串行**逐张识别（识别中按钮变「停止 N/M」可中断，流式增量 150ms 节流写入编辑态），批量完成后结果进入编辑态、参与「一键应用所有修改」
- **直接识图面板（image-describe-panel.tsx）**：常驻于「优化代码」tab 输入区下方（分析前后始终可见），独立于 HTML 解析——上传 / 粘贴图片 URL（URL_INPUT_RE 校验，识别时服务端代理下载绕过防盗链）/ Ctrl+V 粘贴（window paste 监听仅拦截 image 类型）/ 拖拽任意图片入面板，逐张流式生成 Apple 官网风格 alt 描述；自带「产品型号名（选填）」输入与内置图片放大预览弹窗（无外部 props，独立可用）；每张图可重新生成、中断（AbortController Map 管理）、编辑 textarea、复制（2 秒「已复制」反馈）、移除；缩略图 64×48 点击放大（onError 降级占位图）；复用 `src/lib/image-client.ts` 的 `fileToCompressedDataUri`（copy-optimizer 截图压缩同源）
- **文案优化（/api/optimize-copy）**：POST `{ text, modelName?, includeSubtitle? }`，SSE 流式返回 `{delta}`/`{warning,words}`/`{done}`/`{error}`；系统提示词内嵌 4 大 GEO 文案原则（结论先行 30 字内 / 场景驱动三合一公式 / 实体精确替代营销话术 / 结构化易读仅限超 4 行长段落才拆分）+ 总结性总起规则（通读全文后综合提炼的总起句，30 字内，禁止照搬原文某条要点）；**广告法合规为最高优先级规则**：禁用绝对化用语（最好/最佳/最新/第一/唯一/顶级等）与虚假承诺，内置替换策略（最X→更X/具体参数，「最新」→「新一代/新款」，年份代际仅限运行时注入的当前年份 `CURRENT_YEAR`、严禁其它任何年份，防示例年份泄漏）；服务端流结束后用 AD_LAW_PATTERN 扫描全文，并对「YYYY款/年」做编造年份检测（非当前年份且原文未含该年份 → 记为 `编造年份:YYYY款`），命中以 `{warning:'广告法风险词', words:'a,b'}` 事件提示，前端输出卡内 amber 警告条展示风险词（streamText 的 onWarning 透传）；**智能诊断按需选用原则子集**（如仅 1、或 1+3、或 2+3 等），输出形态跟随原文（要点列表保持列表、连贯段落保持段落，不强制拆点），要求保留原文参数、禁止编造；**三输出形态**：A. 原文含"主标题+多个'-标签：描述'小段" → 仅 `[TITLE]`+`[BODY]`（小段保留行内加粗标签、严禁为小段生成副标题/标题/总起）；B. 原文含"标题+单一正文段" → `[TITLE]`+`[BODY]`；C. 原文无标题 → "总起句 → 空行 → 正文"；**副标题开关**：`includeSubtitle=true` 时才在 `[TITLE]` 前输出 `[SUBTITLE]`（2~8 字能力域眉题），默认关闭；前端组件 `copy-optimizer.tsx` 含 4 原则参考卡（❌反例/✅正例）、型号名输入、生成副标题勾选框（默认不勾）、停止生成与一键复制（复制时自动剥离结构标记）；输出区形态化渲染：总起句高亮块（violet 左边框）或 副标题灰字/主标题大号加粗/正文的层级布局
- **截图提取（/api/extract-text）**：POST `{ imageData }`（dataURI 或图片 URL，服务端代理下载带 UA 防盗链、8MB 上限），多模态 LLM 按原始顺序逐行提取截图中产品描述文字（忽略导航/按钮/水印，保留 *1 上标），SSE 流式返回；无文字时输出 `[未识别到文字]`；前端 `copy-optimizer.tsx` 支持上传按钮 / Ctrl+V 粘贴 / 拖拽截图（>1.5MB 时 canvas 压缩到 2000px），流程：截图 → 提取文字填充原文区（可编辑）→ 4 原则优化；「仅提取文字」按钮可单独执行第一步
- **客户端流式工具（src/lib/ai-describe-client.ts）**：通用 `streamText({ endpoint, body, signal, onDelta })` 解析 SSE `{delta}`/`{error}` 事件；`streamAltDescription` 为其 describe-image 封装
- 雷达图组件使用 `forwardRef` 暴露 Chart 实例，供 PDF 导出使用 `toBase64Image()`
