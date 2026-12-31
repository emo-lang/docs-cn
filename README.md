# Emo documentation site

[中文](./README.zh-CN.md)

The static pages behind <https://docs.emo-lang.cn/> — the Emo programming
language documentation in English and Chinese. This repository carries the
generated HTML, the Markdown sources beside each page, and the site logo.

## Contents

| Path | What it is |
| --- | --- |
| `index.html`, `main.md` | Overview — "What Emo is" (English) |
| `zh/index.html`, `zh/main.md` | Chinese mirror of the overview |
| `guides/tour/` | The language tour (`index.html`, `tour.md`) |
| `guides/emo-ui/intro/` | The EmoUI getting-started guide (`index.html`, `intro.md`) |
| `zh/guides/` | Chinese mirrors of the guides |
| `logo.png` | Site logo |

`guides/emo-ui/intro/index.html` is a directory-index copy of
`guides/emo-ui/intro.html`: it lets the pretty guide URL
(`/guides/emo-ui/intro`) resolve on a plain static host. Page URLs take a
`/zh/` prefix for the Chinese versions.

## Preview locally

Serve the repository root with any static file server:

```console
python3 -m http.server 8000
```

Then open <http://localhost:8000/> (Chinese: <http://localhost:8000/zh/>).

## Where the pages come from

The pages are rendered from the documentation tree in the main repository,
[emo-lang/emo](https://github.com/emo-lang/emo):

- `docs/main.md` and `docs/zh-CN/main.md` → the overview pages;
- `docs/intro/tour.md` and `docs/zh-CN/intro/tour.md` → the language tour;
- `docs/emo-ui/intro.md` and `docs/zh-CN/emo-ui/intro.md` → the EmoUI guide;
- `public/assets/logo.png` → `logo.png`.

In the main repository, `just docs-site` (`devtools/build-docs-site.py`)
rebuilds the site into `_build/docs-site`, and `just publish-docs` uploads it
to docs.emo-lang.cn. Edit the Markdown there and re-import the built output
here — do not edit the HTML by hand.

## Links

- Site: <https://docs.emo-lang.cn/>
- Language tour: <https://docs.emo-lang.cn/guides/tour/>
- EmoUI guide: <https://docs.emo-lang.cn/guides/emo-ui/intro>
- Main repository: <https://github.com/emo-lang/emo>

## License

MIT — see the [Emo repository](https://github.com/emo-lang/emo/blob/develop/LICENSE).
