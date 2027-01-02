# Emo 文档站点

[English](./README.md)

<https://docs.emo-lang.cn/> 背后的静态页面——Emo 编程语言文档和经编译器检查的
Web API 参考（标准库与 `projects/` 项目包，英文与中文）。本仓库收录生成的
HTML、说明页旁边的 Markdown 源文件、搜索索引，以及站点 logo。

## 内容

| 路径 | 是什么 |
| --- | --- |
| `index.html`、`main.md` | 概览页——「Emo 是什么」（英文） |
| `zh/index.html`、`zh/main.md` | 概览页的中文镜像 |
| `api/`、`zh/api/` | Web API 参考总览：全局符号搜索与全部 43 个标准库包 |
| `api/core/`、`zh/api/core/` | 核心语言 API：内建函数、核心类型与方法、内置 `emo` 命名空间和内存/GC 内建接口 |
| `api/<pkg>/`、`zh/api/<pkg>/` | 各包 API 页：每个函数、方法、struct、class、interface、enum 的签名、参数与返回值类型、字段类型、用法示例和精确到行的源码链接 |
| `api/search-index.js` | 标准库/核心 API 页面共享的前端搜索索引 |
| `projects/`、`zh/projects/` | 项目 API 参考：`/projects/` 总览及 `/projects/<project>/` 下 `projects/` 目录里各可复用包与模块树的 API 页 |
| `projects/search-index.js` | 项目 API 页面专用的搜索索引 |
| `intro/`、`zh/intro/` | 由 `docs/intro/` 渲染的语言参考页面 |
| `lang/`、`zh/lang/` | 由 `docs/lang/` 渲染的核心类型指南 |
| `stdlib/`、`zh/stdlib/` | 由 `docs/stdlib/` 渲染的标准库文字指南 |
| `guides/tour/` | 语言导览（`index.html`、`tour.md`） |
| `guides/emo-ui/intro.html`、`guides/emo-ui/intro/` | EmoUI 入门指南（`.html` 文件加目录索引副本） |
| `zh/guides/` | 语言导览与 EmoUI 指南的中文镜像 |
| `logo.png` | 站点 logo |

新加的栏目都使用目录索引 URL（`<栏目>/<页面>/index.html`），所以以 `/` 结尾的
链接在任何静态文件服务器上都能直接打开。EmoUI 指南同时保留 `intro.html` 和
`intro/index.html`，使 `/guides/emo-ui/intro` 不带尾斜杠也能访问。中文页面的
URL 前加 `/zh/` 前缀。

## 本地预览

在本仓库根目录用任意静态文件服务器起服务：

```console
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>（中文：<http://localhost:8000/zh/>，标准库
API：<http://localhost:8000/zh/api/>，项目 API：<http://localhost:8000/zh/projects/>）。

## 页面从哪来

这些页面由主仓库 [emo-lang/emo](https://github.com/emo-lang/emo) 的文档树与
标准库源码生成：

- `docs/main.md` 与 `docs/zh-CN/main.md` → 概览页；
- `docs/intro/` 与 `docs/zh-CN/intro/` → 语言介绍页与语言导览；
- `docs/lang/` 与 `docs/zh-CN/lang/` → 核心类型指南；
- `docs/stdlib.md`、`docs/stdlib/` 及 `docs/zh-CN/` 对应镜像 → 标准库文字指南；
- `docs/emo-ui/intro.md` 与 `docs/zh-CN/emo-ui/intro.md` → EmoUI 指南；
- `stdlib/registry/*/*/*.emo` → 由 `devtools/api_doc/extract_api.ml` 从编译器
  AST 提取并经 `Emo_check` 检查，生成标准库 API 页面和 `api/search-index.js`；
- `projects/` 下的可复用包与项目根模块 → 经 `project_api_model.py` 生成计划并
  由 `extract_api.ml --plan` 提取检查，生成 `projects/` 页面与
  `projects/search-index.js`；测试专用的 corpus、golden、probe、demo 包不计入；
- `public/assets/logo.png` → `logo.png`。

在主仓库里，`just docs-site`（`devtools/build-docs-site.py`）把站点重新构建到
`_build/docs-site`：需要装有 `markdown` 包的 Python（可用 `PYTHON=` 指定解释器）
以及构建 API 提取器的 `dune`。`just api-docs-check` 会检查提取完整性、核心方法
与检查器分支的覆盖一致性、生成示例经 `emo check` 的类型检查，以及整站内部链接
与锚点。

把新构建产物导入本仓库时，把 `_build/docs-site/` 直接复制到本仓库根目录覆盖同名
文件（不删除已有文件），再检查 git diff。要改内容请改主仓库里的源文件或生成器，
不要手改 HTML。

## 链接

- 站点：<https://docs.emo-lang.cn/>
- API 参考：<https://docs.emo-lang.cn/zh/api/>（英文：<https://docs.emo-lang.cn/api/>）
- 项目 API：<https://docs.emo-lang.cn/zh/projects/>（英文：<https://docs.emo-lang.cn/projects/>）
- 语言导览：<https://docs.emo-lang.cn/guides/tour/>
- EmoUI 指南：<https://docs.emo-lang.cn/guides/emo-ui/intro>
- 主仓库：<https://github.com/emo-lang/emo>

## 许可证

MIT——见 [Emo 仓库](https://github.com/emo-lang/emo/blob/develop/LICENSE)。
