# ElegantBook PDF Format Extension for Quarto

[![Build and Deploy GitHub Pages](https://github.com/xinzhangseu/quarto-elegantbook-pdf-r1/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/xinzhangseu/quarto-elegantbook-pdf-r1/actions/workflows/deploy-pages.yml)

将 ElegantBook LaTeX 模板的视觉样式完整移植到 Quarto 的自定义 PDF 格式扩展，
同时兼容 HTML 输出。面向中文学术写作场景（数学、统计、金融等领域）。

- 在线阅读：[GitHub Pages](https://xinzhangseu.github.io/quarto-elegantbook-pdf-r1/)
- 构建状态：[GitHub Actions](https://github.com/xinzhangseu/quarto-elegantbook-pdf-r1/actions)
- 发布分支：[gh-pages](https://github.com/xinzhangseu/quarto-elegantbook-pdf-r1/tree/gh-pages)

## 功能概览

### PDF 输出（核心）

- **标题页** — 自定义 `\maketitle`：封面图片 + 色条 + 标题信息 + logo 叠加
- **页面版式** — 页眉居中显示章名，章首页底部居中页码；目录页码大写罗马数字（I, II, III…）；章从奇数页起始
- **定理环境** — 12 种 tcolorbox 彩色框，带花色符号结尾
  - 定义类（绿色框 ♣）：definition, example, exercise, problem
  - 定理类（橙色框 ♥）：theorem, lemma, corollary, axiom, postulate
  - 命题类（蓝色框 ♠）：proposition, note, assumption, conclusion, property
- **中文全流程** — 定理标签、目录标题、参考文献标题均为中文；PDF 默认使用 TeX Live 自带的 Fandol 字体
- **参考文献** — natbib 编号制 + `plainnat-doi.bst`（DOI 超链接支持），引用格式 `[1]`, `[1,2,5]`
- **特殊环境** — introduction（章节导读 double-column 框）、problemset（章后习题，装饰标题）
- **公式编号** — 仅带 `{#eq-xxx}` 标签的公式编号，无标签公式不编号；编号格式 `(1.1)`, `(1.2)` 按章编号；交叉引用自动加括号

### HTML 输出（辅助）

- 基于 cosmo 主题的自定义 SCSS（亮色/暗色双主题）
- Font Awesome 图标（页脚 ORCID / GitHub / Creative Commons 等）
- 可变章节标题（`[3]{.chapter-number}`）、自定义 callout 样式
- 侧边栏导航、页面搜索

### 双格式公用

- 同一套 `.qmd` 内容源文件，通过 HTML/PDF profiles 分别生成分节网页和连续 PDF
- 交叉引用（`@thm:label`、`@def:label`）在两种格式间通用

## GitHub Pages 自动发布

仓库通过 [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) 自动构建并发布 Quarto Book。

### 触发方式

- Push 到 `main`：构建 HTML 和 PDF，并部署到 `gh-pages`
- 向 `main` 提交 Pull Request：只验证构建，不执行发布
- 在 Actions 页面运行 `workflow_dispatch`：手动触发构建与发布

### 发布流程

```text
push 到 main
    ↓
安装 Quarto、TinyTeX、R、系统依赖及 Noto CJK 字体
    ↓
使用 _quarto-html.yml 构建分节 HTML → _book/
    ↓
运行 scripts/build_pdf_sources.py 合并 PDF 章节源文件
    ↓
使用 _quarto-pdf.yml 构建连续 PDF，并复制到 _book/
    ↓
JamesIves/github-pages-deploy-action@v4
    ↓
将 _book/ 的内容提交到 gh-pages
    ↓
GitHub Pages 从 gh-pages / (root) 发布网站
```

部署步骤的核心配置为：

```yaml
- name: Deploy to gh-pages
  if: github.event_name != 'pull_request'
  uses: JamesIves/github-pages-deploy-action@v4
  with:
    branch: gh-pages
    folder: _book
    clean: true
```

其中：

- `branch: gh-pages` 指定 GitHub Pages 发布分支
- `folder: _book` 只发布 Quarto 构建结果，不发布项目源文件
- `clean: true` 删除发布分支中已经不属于当前构建结果的旧文件
- `permissions: contents: write` 允许 Action 使用 `GITHUB_TOKEN` 更新 `gh-pages`

> `gh-pages` 是自动生成的发布分支，不应直接编辑。内容修改应提交到 `main`，由工作流重新构建并部署。

## 项目结构

```text
quarto-elegantbook-pdf-r1/
├── .github/workflows/deploy-pages.yml    # GitHub Pages 自动构建与部署
├── _quarto.yml                           # HTML/PDF 共用的 Quarto 配置
├── _quarto-html.yml                      # HTML 独立小节页面及章节顺序
├── _quarto-pdf.yml                       # 自动生成的 PDF 合并章节配置
├── _variables.yml                        # ORCID、GitHub、PGP 等模板变量
├── index.qmd                             # 书籍首页
├── chapter/
│   ├── template_chapter1.qmd             # 第一章章标题页
│   ├── chapter1/01.qmd ... 11.qmd        # 第一章各小节
│   ├── chap1.qmd / chap2.qmd             # 其他章标题页
│   ├── chapter2/                         # 第二章各小节
│   ├── chapter3/                         # 第三章各小节
│   ├── template_references.qmd
│   └── ref.qmd
├── pdf-merged/                           # 供 PDF 使用的连续合并章节
├── scripts/build_pdf_sources.py          # 从 chapter/ 自动生成 pdf-merged/
├── styles.css                            # HTML 页面与侧边栏样式
├── sidebar-sections.html                 # HTML 小节编号及当前章导航
├── theme.scss / theme-dark.scss          # HTML 亮色/暗色主题
├── references.bib                        # 参考文献数据库
├── images/                               # 封面、logo 和页面图片
└── _extensions/
    ├── elegantbook/                      # ElegantBook PDF 格式扩展
    └── quarto-ext/fontawesome/           # Font Awesome HTML 扩展
```

## 安装

### 方法一：本地使用（推荐）

将 `_extensions/elegantbook/` 目录复制到你的 Quarto 项目根目录：

```bash
cp -r quarto-elegantbook-pdf-r1/_extensions/elegantbook/ your-project/_extensions/
```

如果你的项目需要 Font Awesome 图标（HTML 输出），一并复制：

```bash
cp -r quarto-elegantbook-pdf-r1/_extensions/quarto-ext/fontawesome/ your-project/_extensions/quarto-ext/
```

### 方法二：Quarto 全局安装

```bash
quarto add /path/to/quarto-elegantbook-pdf-r1/_extensions/elegantbook
```

## 快速开始

### 最小 `_quarto.yml`

```yaml
project:
  type: book
  output-dir: _book

book:
  title: "你的书名"
  author:
    - name: 作者名
      affiliations:
        - name: 机构名
          department: 系所
          city: 城市
          country: 国家
  chapters:
    - index.qmd
    - chapter1.qmd
    - chapter2.qmd
    - references.qmd

bibliography: references.bib

format:
  elegantbook-pdf:
    pdf-engine: xelatex
    keep-tex: true                    # 保留中间 .tex 文件（调试用）
    toc: true
    toc-depth: 2                      # 1=仅章标题, 2=章+节标题
    number-sections: true
    filters:
      - div-environments.lua
    include-in-header:
      - text: |
          \subtitle{你的副标题}
          \institute{你的机构全称}
          \version{v1.0}

  html:
    lang: zh
    theme: cosmo
    toc: false
```

### 标题页定制

在 `_quarto.yml` 的 `elegantbook-pdf` 格式下，通过 `include-in-header` 内嵌 LaTeX 代码设置副标题、机构和版本：

```yaml
include-in-header:
  - text: |
      \subtitle{你的副标题}
      \institute{你的机构全称}
      \version{v1.0}
```

### 编译

本仓库的 HTML 与 PDF 使用不同的 project profile。完整命令如下：

```bash
# 生成分节 HTML
quarto render --profile html --to html

# 合并各章小节并生成连续 PDF
python3 scripts/build_pdf_sources.py
quarto render --profile pdf --to elegantbook-pdf

# GitHub Actions 会依次执行上述两套构建，并将 PDF 复制到 _book/
```

### RStudio 本地构建

若要在 RStudio 中复现 GitHub Actions 的完整构建顺序，可在项目的
**Terminal** 面板运行：

```bash
./scripts/build_local.sh
```

如果脚本没有执行权限，也可以运行：

```bash
bash scripts/build_local.sh
```

脚本会检查 Quarto、R、Python、Noto CJK 字体和 `rsvg-convert`，然后依次构建
HTML、合并连续 PDF 源文件、使用 `pdf` profile 编译 PDF，并将 PDF 复制到
`_book`。构建成功后会使用默认浏览器打开 `_book/index.html`。

若只想构建而不自动打开浏览器：

```bash
OPEN_BUILD_OUTPUT=0 ./scripts/build_local.sh
```

该脚本已经显式指定 `html` 和 `pdf` profile，也会主动运行
`scripts/build_pdf_sources.py`，因此不依赖 `_quarto.yml.local` 中的
`pre-render`。如果同时保留相同的 `pre-render`，合并脚本会执行两次，但结果
不受影响。

## 支持的环境

在 `.qmd` 文件中使用 fenced div 语法调用环境。带 `*` 的为不编号版本。

### 定理类环境

| 环境 | 颜色 | 符号 | .qmd 语法 |
|------|------|------|-----------|
| 定义 (Definition) | 绿色框 | ♣ | `::: {#def-label}` 或 `::: {.definition}` |
| 定理 (Theorem) | 橙色框 | ♥ | `::: {#thm-label}` 或 `::: {.theorem}` |
| 引理 (Lemma) | 橙色框 | ♥ | `::: {#lem-label}` 或 `::: {.lemma}` |
| 推论 (Corollary) | 橙色框 | ♥ | `::: {.corollary}` |
| 命题 (Proposition) | 蓝色框 | ♠ | `::: {#prp-label}` 或 `::: {.proposition}` |
| 公理 (Axiom) | 橙色框 | ♥ | `::: {.axiom}` |
| 公设 (Postulate) | 橙色框 | ♥ | `::: {.postulate}` |

用法示例：

```markdown
::: {#thm-hjb}

**HJB 方程。** 值函数 $V(t,x)$ 满足以下 Hamilton-Jacobi-Bellman 方程：

$$ -\frac{\partial V}{\partial t} = \sup_{u \in U} \left\{ f(t,x,u) + \mathcal{L}^u V(t,x) \right\}, \quad V(T,x) = g(x). $$

:::

参见 @thm-hjb。
```

### 其他环境

| 环境 | .qmd 语法 | 编号 | PDF 标签 |
|------|-----------|------|----------|
| 例 (Example) | `::: {.example}` | 否 | 例 |
| 练习 (Exercise) | `::: {.exercise}` | 否 | 练习 |
| 问题 (Problem) | `::: {.problem}` | 否 | 问题 |
| 注 (Note) | `::: {.note}` | 否 | 注 |
| 证明 (Proof) | `::: {.proof}` | 否 | 证明 |
| 解 (Solution) | `::: {.solution}` | 否 | 解 |
| 注记 (Remark) | `::: {.remark}` | 否 | 注记 |
| 假设 (Assumption) | `::: {.assumption}` | 否 | 假设 |
| 结论 (Conclusion) | `::: {.conclusion}` | 否 | 结论 |
| 性质 (Property) | `::: {.property}` | 否 | 性质 |
| 自定义 (Custom) | `::: {.custom}` | 否 | 自定义 |

### 特殊环境

**章节导读 (Introduction)**：

```markdown
::: {.introduction}

本章主要内容：随机微分方程的基本理论、Itô 公式及其在金融中的应用。

:::
```

**章后习题 (Problemset)**：

```markdown
::: {.problemset}

1. 证明 Black-Scholes 公式满足 Black-Scholes PDE。
2. 推导随机最优控制问题的最大值原理。

:::
```

## 参考文献配置

扩展使用 `natbib` + `plainnat-doi.bst`（编号制）。

### 引用语法

| 语法 | 输出 |
|------|------|
| `@karatzas1991brownian` | `[1]` |
| `[@karatzas1991brownian; @yong1999sch]` | `[1,2]` |

### 参考文献页

在你的 `.qmd` 文件末尾创建参考页：

```markdown
# 参考文献 {.unnumbered}

::: {#refs}
:::
```

### 参考文献数据库

`references.bib` 为标准 BibTeX 格式。模板已预置约 80 条随机控制、金融数学、保险数学相关文献。

## 页面版式细节

| 特性 | 实现方式 |
|------|----------|
| 页眉居中 | `\fancyhead[C]{\leftmark}` — 显示当前章名 |
| 章首页页码 | `\fancypagestyle{plain}` 添加 `\fancyfoot[C]{\thepage}` |
| 目录页码 | `\maketitle` 末尾设置 `\pagenumbering{Roman}`；文档体起始处 Lua filter 注入 `\pagenumbering{arabic}` |
| 目录深度 | `_quarto.yml` → `toc-depth: 2`（章 + 节） |
| PDF 侧边书签 | `bookmarksnumbered=true`、`bookmarksdepth=1` 和 `bookmarksopenlevel=1`，显示“章 → 节”层级及编号 |
| 章奇数页起始 | 重定义 `\cleardoublepage` 覆盖 `oneside` 下的默认行为 |
| 公式编号 | `\numberwithin{equation}{chapter}` + Lua 过滤器（仅标签公式编号） |
| 公式引用括号 | `header-includes.tex` 中重定义 `\ref` → 检测 `eq-` 前缀后包裹括号 |
| 参考文献页眉 | `before-bib.tex` 清除 running header |
| Bio 页无页码 | `after-body.tex` 开头 `\pagestyle{empty}` |
| 标题页日期 | 使用 `\zhtoday`（ctex 提供的中文日期，如 "2026 年 6 月 14 日"） |
| 标题页封面与色条 | `\nointerlineskip` 消除基线间距 |

## 公式编号控制

Quarto 默认对所有 display math（`$$...$$`）使用 `\begin{equation}` 环境（即全部编号）。本扩展通过 Lua 过滤器 `math-no-auto-number.lua` 实现：**仅带 `{#eq-xxx}` 标签的公式编号，无标签公式不编号**。

```markdown
$$ E = mc^2 $$                    <!-- 无编号 -->

$$ \nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0} $$ {#eq-maxwell}  <!-- 编号 (1.1) -->
```

公式交叉引用通过 `@eq-xxx` 语法，输出自动带括号：

```markdown
由 @eq-maxwell 可知...           <!-- PDF: 由 (1.1) 可知... -->
```

**技术实现**：

- `math-no-auto-number.lua` — 在 Pandoc AST 阶段拦截无标识符的 DisplayMath，转为 `RawInline("latex", "\\[...\\]")`
- `header-includes.tex` — 重定义 `\ref`（通过 xstring 检测 `eq-` 前缀）手动包裹括号，解决 Quarto 不使用 `\eqref{}` 的已知缺陷

## 颜色主题

当前使用 **Blue 主题**（默认）。颜色定义：

| 变量 | RGB | 用途 |
|------|-----|------|
| `structurecolor` | 60,113,183 | 章标题、页眉页脚、TOC |
| `main` | 0,166,82 | 定义类环境边框 |
| `second` | 255,134,24 | 定理类环境边框、封面导引线 |
| `third` | 0,174,247 | 命题类环境边框 |
| `winered` | rgb(0.5,0,0) | 超链接颜色 |
| `coverlinecolor` | RGB(255,134,24) | 封面底部色条 |

如需切换主题，编辑 `_extensions/elegantbook/includes/header-includes.tex` 中的颜色定义。

## 自定义指南

### 修改中文字体

当前字体由 `_quarto.yml` 的 `CJKmainfont`、`CJKsansfont` 和 `CJKmonofont`
配置。扩展提供 `CJKmainfontoptions`、`CJKsansfontoptions` 和
`CJKmonofontoptions`，可分别指定正规体、粗体、斜体和 CMap。为了让 YAML
保持字体配置的唯一来源，`header-includes.tex` 默认使用：

```latex
\usepackage[UTF8,scheme=plain,fontset=none]{ctex}
```

当前 Fandol 精细配置示例：

```yaml
CJKmainfontoptions:
  - "cmap=UniGB-UTF16-H"
  - "BoldFont=FandolSong-Bold.otf"
  - "ItalicFont=FandolKai-Regular.otf"
CJKsansfontoptions:
  - "cmap=UniGB-UTF16-H"
  - "BoldFont=FandolHei-Bold.otf"
CJKmonofontoptions:
  - "cmap=UniGB-UTF16-H"

format:
  elegantbook-pdf:
    CJKmainfont: "FandolSong-Regular.otf"
    CJKsansfont: "FandolHei-Regular.otf"
    CJKmonofont: "FandolFang-Regular.otf"
```

#### 使用 Fandol 的最简设置

如果不需要通过 YAML 分别控制粗体、斜体和等宽字体，最简便的方法是直接使用
`ctex` 自带的 Fandol 字体方案。

第一步，在 `_extensions/elegantbook/includes/header-includes.tex` 中将：

```latex
\usepackage[UTF8,scheme=plain,fontset=none]{ctex}
```

改为：

```latex
\usepackage[UTF8,scheme=plain,fontset=fandol]{ctex}
```

第二步，注释或删除 `_quarto.yml` 中的 CJK 字体及字体选项：

```yaml
# CJKmainfontoptions:
#   - "cmap=UniGB-UTF16-H"
#   - "BoldFont=FandolSong-Bold.otf"
#   - "ItalicFont=FandolKai-Regular.otf"
# CJKsansfontoptions:
#   - "cmap=UniGB-UTF16-H"
#   - "BoldFont=FandolHei-Bold.otf"
# CJKmonofontoptions:
#   - "cmap=UniGB-UTF16-H"

format:
  elegantbook-pdf:
    # CJKmainfont: "FandolSong-Regular.otf"
    # CJKsansfont: "FandolHei-Regular.otf"
    # CJKmonofont: "FandolFang-Regular.otf"
```

此时 `ctex` 会自动配置 FandolSong、FandolHei、FandolKai 和 FandolFang，
包括真正的粗体和楷体。Fandol 随 TeX Live/TinyTeX 提供，LaTeX 编译本身
不需要另行安装中文系统字体。

### 修改定理环境标签

编辑 `before-body.tex` 中 `\DeclareTColorBox` 的内部标题文本（如将 `定理` 改为 `Theorem`）。

### 修改标题页信息

直接编辑 `_quarto.yml` 中 `elegantbook-pdf` 格式下的 `include-in-header` 内嵌 LaTeX：

```yaml
include-in-header:
  - text: |
      \subtitle{新的副标题}
      \institute{新的机构名}
      \version{v2.0}
```

### 修改变量

编辑 `_variables.yml`：

```yaml
orcid: "0000-0001-2345-6789"
github-url: "https://github.com/yourname/yourrepo"
years: "2026"
```

## 依赖

### LaTeX 宏包

模板依赖以下 LaTeX 宏包（均为 TeX Live 标准分发）：

`geometry`, `xcolor`, `titlesec`, `fancyhdr`, `tcolorbox`, `enumitem`, `tikz`,
`bbding`, `manfnt`, `adforn`, `multicol`, `amsmath`, `extarrows`, `amsthm`, `caption`,
`booktabs`, `multirow`, `natbib`, `etoolbox`, `ctex`, `hyperref`, `orcidlink`, `xstring`

### 字体

- **默认中文字体**：FandolSong、FandolHei、FandolKai、FandolFang（随 TeX Live/TinyTeX 提供）
- **可选中文字体**：Noto Serif/Sans/Mono CJK SC，或 XeLaTeX 可识别的其他字体
- **英文字体**：Times New Roman（需单独安装或通过 `mainfont` 配置）

### 其他

- Quarto ≥ 1.4
- XeLaTeX（`pdf-engine: xelatex`）
- `rsvg-convert`（由 `librsvg` 提供，用于将 SVG 插图转换为 PDF）

macOS 可使用 Homebrew 安装缺少的依赖：

```bash
brew install --cask font-noto-serif-cjk-sc
brew install librsvg
```

## 常见构建问题

### 定理或定义编号后出现空的 `()`

Quarto 对没有名称的环境会生成 `\begin{theorem}[]`。模板必须检查可选标题是否
真正非空，不能只检查参数是否存在。当前 `before-body.tex` 使用
`\ifstrempty`，因此无名称环境显示为“定理 1.1”，有名称环境仍显示为
“定理 1.1（名称）”。

如果正文开头仍出现单独的 `()`，则它来自 QMD 正文中的字面量，应从内容源中删除；
模板不会自动删除正文文本。

### `Command \theexample undefined`

如果书中没有带 `#exm-...` 或 `#exr-...` 标签的环境，Quarto 可能不会自动创建
`example` 或 `exercise` 计数器。模板在 `before-body.tex` 中使用
`\@ifundefined` 防御性地创建缺少的计数器，因此带标签和不带标签的书籍均可编译。

## 已知限制

1. **ElegantBook 特有功能不完整**：封面装饰花纹、版本历史表等功能尚未完全移植
2. **自定义字体依赖**：改用 Noto 或其他系统字体时，本地与 CI 环境都必须安装并能识别相同字体；默认 Fandol 不受此限制
3. **颜色主题固定为 Blue**：切换其他 ElegantBook 内置主题（Green, Cyan, Custom 等）需手动编辑 `header-includes.tex`
4. **PDF 编译需多次 xelatex + bibtex**：Quarto 自动处理，但首次编译较慢
5. **`page-footer` 中的 `{{< fa >}}` 短代码在 PDF 编译时报 warning**：这不影响 PDF 输出，可忽略；如需消除，将 `page-footer` 从 `book:` 层移到 `format: html:` 层

## 版本历史

- **未发布**
  - 增加三组独立的 CJK 字体选项，可从 `_quarto.yml` 分别配置正文、无衬线和等宽字体
  - 默认使用 Fandol 正规体、真实粗体、楷体和仿宋，并记录 `fontset=fandol` 最简配置
- **v1.0.0** (2026-06-13) — 初始版本
  - ElegantBook Blue 主题完整移植
  - 12 种定理环境 + 10 种其他环境 + introduction / problemset
  - natbib 编号制 + plainnat-doi.bst
  - 页眉居中、章首页页码、目录罗马数字、章奇数页起始
  - 中文标题页日期（`\zhtoday`）
  - 中文字体支持（macOS）
  - HTML 双主题（亮色/暗色）支持
  - 双格式（PDF + HTML）共用同一套 `.qmd` 源文件

## 许可证

ElegantBook 模板使用 [LPPL-1.3c](https://www.latex-project.org/lppl/lppl-1-3c/) 许可证。

本扩展在此基础上开发。

## 作者

Alex (AI Assistant)
