# Emo 文档站点

[English](./README.md)

<https://docs.emo-lang.cn/> 背后的静态页面——Emo 编程语言的英文与中文文档。
本仓库收录生成的 HTML、每页旁边的 Markdown 源文件，以及站点 logo。

## 内容

| 路径 | 是什么 |
| --- | --- |
| `index.html`、`main.md` | 概览页——「Emo 是什么」（英文） |
| `zh/index.html`、`zh/main.md` | 概览页的中文镜像 |
| `guides/tour/` | 语言导览（`index.html`、`tour.md`） |
| `guides/emo-ui/intro/` | EmoUI 入门指南（`index.html`、`intro.md`） |
| `zh/guides/` | 指南的中文镜像 |
| `logo.png` | 站点 logo |

`guides/emo-ui/intro/index.html` 是 `guides/emo-ui/intro.html` 的目录索引副本：
它让不带斜杠的指南 URL（`/guides/emo-ui/intro`）在纯静态主机上也能解析到。
中文页面在 URL 前加 `/zh/` 前缀。

## 本地预览

用任意静态文件服务器在仓库根目录起服务即可：

```console
python3 -m http.server 8000
```

然后打开 <http://localhost:8000/>（中文：<http://localhost:8000/zh/>）。

## 页面从哪来

这些页面由主仓库 [emo-lang/emo](https://github.com/emo-lang/emo) 的文档树渲染而来：

- `docs/main.md` 与 `docs/zh-CN/main.md` → 概览页；
- `docs/intro/tour.md` 与 `docs/zh-CN/intro/tour.md` → 语言导览；
- `docs/emo-ui/intro.md` 与 `docs/zh-CN/emo-ui/intro.md` → EmoUI 指南；
- `public/assets/logo.png` → `logo.png`。

在主仓库里，`just docs-site`（`devtools/build-docs-site.py`）把站点重新构建到
`_build/docs-site`，`just publish-docs` 将它上传到 docs.emo-lang.cn。要改内容，
请改主仓库里的 Markdown 再重新导入构建产物——不要手改 HTML。

## 链接

- 站点：<https://docs.emo-lang.cn/>
- 语言导览：<https://docs.emo-lang.cn/guides/tour/>
- EmoUI 指南：<https://docs.emo-lang.cn/guides/emo-ui/intro>
- 主仓库：<https://github.com/emo-lang/emo>

## 许可证

MIT——见 [Emo 仓库](https://github.com/emo-lang/emo/blob/develop/LICENSE)。
