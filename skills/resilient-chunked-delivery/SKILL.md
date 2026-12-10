---
name: resilient-chunked-delivery
description: "Use when generating very long single-file deliverables (>300-line HTML, offline handbooks, long illustrated reports with Base64 images or SVG diagrams), compiling multi-chapter content, or batch-fetching and compressing assets, or when a long-running task risks server timeout, dropped streams, session interruption, or context compaction. Enforces early on-disk checkpoints, serial chunked writes, deterministic assembly, and verification/cleanup. 长任务防超时与断点续传交付协议：当任务涉及生成超长单文件交付物（>300行HTML/离线手册/长篇报告/带Base64嵌图或SVG图解）、多章节内容编译、批量素材抓取与压缩处理，或预计耗时较长、存在服务端超时/会话中断/上下文压缩风险时自动启用。强制执行项目内早落盘、单模块串行分块写入、检查点契约、确定性脚本拼装与自动核验清理。简单问答、局部小改或单次短脚本不启用。"
metadata:
  display_name: "长任务防超时与断点续传交付协议"
  author: "Albert73277"
  version: "1.0.0"
  license: "MIT"
---

# 长任务防超时与断点续传交付协议

## 使命

把“高失败率的单次巨型生成”改造为“可断点续传、单步低耗时、确定性拼装”的流水线，彻底消除长任务因服务端超时、重试断流、上下文压缩或跨天暂停导致的返工与总耗时膨胀。

## 何时自动启用

满足以下任一条件时，**在动手写第一行生成代码之前**自动启用本协议：
1. 最终交付物为超长单文件（预计 > 300 行或 > 15 KB），例如离线 HTML 手册、长篇图文报告、含多幅内联 SVG / Base64 图片的互动页面。
2. 任务包含“多来源素材抓取/清洗/压缩 + 大篇幅内容改写 + 统一样式拼装”等 3 个以上重型阶段。
3. 会话已较长、刚经历上下文压缩，或出现过一次工具超时/断流/取消。

**不启用场景**：简单事实问答、局部 Bug 修复、单文件 < 200 行的代码修改、纯只读调研。

---

## 核心铁律（源自真实长任务中断复盘）

### 铁律 1：禁止单体巨型写入，强制分块上限
- **绝不在单次 `write_file` / `edit_file` 调用中一次性生成完整长文档或巨型内联构建脚本**（> 350 行 / > 14 KB 是超时和断流的高发悬崖区）。
- 将交付物按职责拆为紧凑模块放入项目内工作目录 `_wip/build_parts/`：
  - `styles_shell.py`（CSS 视觉体系 + 顶栏/页脚 + JS 交互壳层）
  - `part1.py`、`part2.py`、`part3.py`…（按篇/章切分，**每模块控制在 150–320 行**）
  - `assemble.py`（纯确定性拼装与断言脚本，仅 ~60 行）
- 图片/音频等二进制资产严禁硬编码进正文模块：统一用 `{{asset_key}}` 占位符，由 `assemble.py` 从 `_wip/assets.json` 一次性注入。

### 铁律 2：中大型模块严禁并行写入，坚持串行落盘
- **只读探索（`read_file` 或 `run_command` 执行 `rg` / `Select-String` 搜索）可以并行；中大型 `write_file` / `edit_file`（> 100 行）必须一次一个、串行执行。**
- 原因：并行发起多个长内容写入在上下文临界压缩或桥接抖动时极易触发部分调用取消（cancelled），反而浪费首轮生成时间并破坏状态一致性。

### 铁律 3：重资产就地固化，绝不依赖易失临时目录
- 所有已完成清洗/备份/压缩的中间资产（原稿备份、图片 Base64 JSON、核验后的结构化摘录）**第一时间写入当前项目下的独立 `_wip/` 目录**，严禁长期滞留在 `%TEMP%`、`/tmp` 或易被同步软件回收的外部目录。
- 清理阶段只删除本任务在项目内创建的 `_wip/` 目录，**绝不对系统共享 `%TEMP%` 执行通配符删除**（避免误删及触发安全拦截）。

### 铁律 4：重型生成前必写检查点契约（Checkpoint）
在开始分块编写内容前，先落盘 `_wip/PROGRESS_CHECKPOINT.md`，至少记录四项：
1. **资产索引**：每个 `asset_key` 的用途、分辨率/宽高比、署名来源；
2. **结构与勘误表**：已获用户批准的章节骨架、逐条勘误清单；
3. **接口契约**：`styles_shell.py` 暴露的关键 CSS 类名、JS 绑定的精确 DOM ID（如交互控件、Lightbox、Checklist 存储键）；
4. **进度状态**：已完成模块与剩余模块。

这样即使发生跨天暂停、网络中断或上下文压缩，恢复时只需读检查点即可 1 分钟内无损续跑，零重复计算。

### 铁律 5：首错即降级，严禁盲目原地重试
- 若某次大文件写入或长命令触发超时/中断/取消，**禁止原样重试同一巨型调用**。
- 立刻把该步骤再拆小 50%（例如拆成两个子模块），先落盘已稳固成果，再继续推进。

---

## 标准四阶段执行流水线

### Stage 1 · 资产固化与校验（Asset Freeze）
1. 备份用户原始输入文本/数据至 `_wip/source_backup.*`。
2. 批量压缩/转换媒体资产，输出单一索引文件 `_wip/assets.json`，同时记录每张图的宽高比以防后续版面变形。
3. 完成后即视为“不可逆沉没成本已落袋”，后续绝不重复抓图或重复压缩。

### Stage 2 · 契约与壳层锁定（Shell & Contract）
1. 写入 `_wip/PROGRESS_CHECKPOINT.md`。
2. 编写 `_wip/build_parts/styles_shell.py`，一次性锁定配色、排版、响应式规则与所有 JS 交互 DOM ID。

### Stage 3 · 串行分块内容写入（Chunked Serial Authoring）
1. 按章节顺序**逐个串行**写入 `part1.py`、`part2.py`……
2. 每个模块只负责自己的语义内容与 SVG，通过 `{{key}}` 引用资产，并严格对齐 `styles_shell.py` 中的类名与 ID。

### Stage 4 · 确定性拼装、实机核验与精准清理（Assemble, Verify & Clean）
1. 通过 `run_command` 编写并运行 `assemble.py`，脚本内必须自动断言：
   - 0 个未替换的 `{{...}}` 占位符；
   - 资产键命中率 100%（无漏用、无拼写错）；
   - 关键结构计数（章节数、图片数、SVG 数）与预期完全一致。
2. 对可预览交付物执行真实浏览器核验（在 Antigravity 中优先调用内置 **`browser` subagent**）：
   - 检查控制台 0 报错/警告；
   - DOM 审计所有图片 `complete && naturalWidth > 0`、内链锚点无断裂、勘误旧词零残留；
   - 真实点击交互控件（切换按钮、Lightbox、Checklist 等）；
   - **视觉截图自查**（重点排查 SVG 文字出框、裁切、移动端横向溢出），发现瑕疵直接修对应小模块并重新 `assemble.py`（耗时仅数秒）。
3. 核验全部通过后，删除项目内 `_wip/` 目录，保留干净的最终交付文件。

---

## 进度沟通规范

- 全程使用 `update_steps` / `update_focus` 维护可见任务进度列表，阶段切换时同步更新。
- 若遇到中断或需要跨会话续做，主动汇报三件事：**已落盘可复用资产、当前停驻节点、下次一键续跑路径**。
