# DataFlash

## ICDM 2026 Teen Research Track paper

**DataFlash: A Secure, Intent-Driven Visual Workflow Framework for Autonomous Data Mining and Analytics**  
Minyang Han and Zhiping Xu · Paper ID: S30229

[Read the camera-ready paper / 阅读最终论文](paper/DataFlash_S30229_CameraReady.pdf)

Author-prepared camera-ready manuscript. This is not the IEEE Xplore publisher-formatted version.


本地 AI 数据分析流水线：拖拽节点构图 → 清洗 / 分析 / 可视化 / 报告 → 导出 MD / PDF / HTML。

![DataFlash demo](docs/assets/demo.gif)

**English:** [README below ↓](#dataflash-english)

---

## 中文

### 特性

- **可视化编排**：React Flow 画布，节点拖拽、连线、撤销重做
- **内置节点**：文件输入、筛选、Join、GroupBy、预览、导出，以及 AI 清洗 / 分析 / 图表 / 报告
- **自定义节点**：上传 `manifest.json` + `transform.py`（沙箱 AST 白名单）；可声明 `is_ai: true` 按意图生成代码
- **安全**：用户 / AI 代码默认在沙箱执行；ZenMux API Key **仅本机加密存储**，不进入仓库、不明文回传前端
- **示例与导入导出**：预置示例工作流；支持 `.flow.json` 导入导出

### 环境要求

- Python ≥ 3.11（推荐 3.12）
- Node.js ≥ 18（前端构建）
- macOS 导出 PDF 时建议安装：`brew install pango libffi`

### 快速开始

```bash
git clone https://github.com/bennix/DataFlash.git
cd DataFlash

# 后端
uv venv --python 3.12 .venv
uv pip install -e ".[dev]"
# macOS + WeasyPrint：
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib

# 前端（构建到 app/static/dist，由 Flask 托管）
cd frontend && npm install && npm run build && cd ..

# 启动
./start.sh
# 或：.venv/bin/python -m app
```

浏览器打开 http://127.0.0.1:5000 ，在「设置」中配置 API Key 后即可使用 AI 节点。

无 Key 时可本地 mock（仅便于开发 / 测试）：

```bash
# 终端 1
AI_MOCK=1 .venv/bin/python -c "from app import create_app; create_app({'AI_MOCK': True}).run(port=5000, debug=True)"
# 终端 2（热更新）
cd frontend && npm run dev
```

### 自定义节点

1. 左侧「+ 上传 / 管理自定义节点」，或顶栏「自定义节点」
2. 下载样例 zip：
   - **沙箱样例** `scale_numeric`：固定 `transform.py`
   - **AI 样例** `ai_flag_rows`：`is_ai: true`，按意图生成代码
3. 修改后打 zip 上传；类型为 `custom.<id>`，不可覆盖内置节点

包结构示例：

```text
my_node/
  manifest.json    # id / ports / params_schema / is_ai?
  transform.py     # 非 AI 包必填；赋值 result（或 fig）
  prompt.md        # 可选，AI 包的生成约束
```

### 测试

```bash
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
.venv/bin/python -m pytest
cd frontend && npm test
```

### 文档

- 设计 SPEC：`docs/plans/2026-07-25-ai-dataflow-app-design.md`
- Orange3 借鉴增补：`docs/plans/2026-07-26-orange3-spec-delta.md`

### 许可证

源码默认按仓库所有者约定使用；若后续添加 `LICENSE` 文件则以该文件为准。

---

<a id="dataflash-english"></a>

## DataFlash (English)

Local AI data-analysis pipeline: drag-and-drop nodes → clean / analyze / visualize / report → export Markdown, PDF, or HTML.

![DataFlash demo](docs/assets/demo.gif)

### Features

- **Visual editor**: React Flow canvas with drag, connect, undo/redo
- **Built-in nodes**: file input, filter, Join, GroupBy, preview, export, plus AI clean / analyze / chart / report
- **Custom nodes**: upload `manifest.json` + `transform.py` (sandboxed AST allowlist); set `is_ai: true` to generate code from natural-language intent
- **Security**: user/AI code runs in a sandbox by default; ZenMux API keys are **encrypted on this machine only** — never committed, never returned in plaintext to the browser
- **Examples & I/O**: bundled example workflows; import/export `.flow.json`

### Requirements

- Python ≥ 3.11 (3.12 recommended)
- Node.js ≥ 18
- On macOS for PDF export: `brew install pango libffi`

### Quick start

```bash
git clone https://github.com/bennix/DataFlash.git
cd DataFlash

uv venv --python 3.12 .venv
uv pip install -e ".[dev]"
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib   # macOS + WeasyPrint

cd frontend && npm install && npm run build && cd ..
./start.sh
# or: .venv/bin/python -m app
```

Open http://127.0.0.1:5000 and set your API key in Settings.

Mock AI (dev/test only, no key):

```bash
AI_MOCK=1 .venv/bin/python -c "from app import create_app; create_app({'AI_MOCK': True}).run(port=5000, debug=True)"
cd frontend && npm run dev
```

### Custom nodes

1. Use **+ Upload / manage custom nodes** in the left palette (or the top-bar button)
2. Download sample zips:
   - **Sandbox** `scale_numeric` — fixed `transform.py`
   - **AI** `ai_flag_rows` — `is_ai: true`, intent-driven codegen
3. Zip and upload; type is `custom.<id>` (cannot override builtins)

```text
my_node/
  manifest.json
  transform.py     # required unless is_ai
  prompt.md        # optional AI hint
```

### Tests

```bash
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
.venv/bin/python -m pytest
cd frontend && npm test
```

### Docs

- Design SPEC: `docs/plans/2026-07-25-ai-dataflow-app-design.md`
- Orange3 delta: `docs/plans/2026-07-26-orange3-spec-delta.md`

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
