# Emo documentation site

[中文](./README.zh-CN.md)

The static pages behind <https://docs.emo-lang.cn/> — the Emo programming
language documentation and compiler-checked Web API reference (standard
library and `projects/` packages) in English and Chinese. This repository
carries the generated HTML, the Markdown sources beside the prose pages,
the search indexes, and the site logo.

## Contents

| Path | What it is |
| --- | --- |
| `index.html`, `main.md` | Overview — "What Emo is" (English) |
| `zh/index.html`, `zh/main.md` | Chinese mirror of the overview |
| `api/`, `zh/api/` | Web API reference index: global symbol search and all 43 standard-library packages |
| `api/core/`, `zh/api/core/` | Core language API: built-in functions, core types and methods, the `emo` runtime namespace, and memory/GC builtins |
| `api/<pkg>/`, `zh/api/<pkg>/` | Per-package API pages with every function, method, struct, class, interface, and enum signature, parameter and return types, field types, usage examples, and source-line links |
| `api/search-index.js` | Shared client-side search index used by the stdlib/core API pages |
| `projects/`, `zh/projects/` | Project API reference: `/projects/` index plus `/projects/<project>/` pages for reusable packages and module trees under `projects/` |
| `projects/search-index.js` | Dedicated search index used by the project API pages |
| `intro/`, `zh/intro/` | Language reference pages rendered from `docs/intro/` |
| `lang/`, `zh/lang/` | Core type guides rendered from `docs/lang/` |
| `stdlib/`, `zh/stdlib/` | Prose standard-library package guides rendered from `docs/stdlib/` |
| `guides/tour/` | The language tour (`index.html`, `tour.md`) |
| `guides/emo-ui/intro.html`, `guides/emo-ui/intro/` | The EmoUI getting-started guide (`.html` file plus directory-index copy) |
| `zh/guides/` | Chinese mirrors of the tour and EmoUI guides |
| `logo.png` | Site logo |

All new sections use directory-index URLs (`<section>/<page>/index.html`)
so links ending in `/` resolve on any static file server. The EmoUI guide
keeps both `intro.html` and `intro/index.html` so `/guides/emo-ui/intro`
also resolves without a trailing slash. Chinese pages take a `/zh/` prefix.

## Preview locally

Serve this repository's root with any static file server:

```console
python3 -m http.server 8000
```

Then open <http://localhost:8000/> (Chinese: <http://localhost:8000/zh/>,
stdlib API reference: <http://localhost:8000/api/>, project API reference:
<http://localhost:8000/projects/>).

## Where the pages come from

The pages are rendered from the documentation and standard-library sources
in the main repository, [emo-lang/emo](https://github.com/emo-lang/emo):

- `docs/main.md` and `docs/zh-CN/main.md` → the overview pages;
- `docs/intro/` and `docs/zh-CN/intro/` → language introduction pages and tour;
- `docs/lang/` and `docs/zh-CN/lang/` → core type guides;
- `docs/stdlib.md`, `docs/stdlib/`, and their `docs/zh-CN/` mirrors → prose package guides;
- `docs/emo-ui/intro.md` and `docs/zh-CN/emo-ui/intro.md` → the EmoUI guide;
- `stdlib/registry/*/*/*.emo` → extracted by `devtools/api_doc/extract_api.ml`
  from the compiler AST and checked by `Emo_check` into the stdlib API pages
  and `api/search-index.js`;
- `projects/` reusable packages and project root modules (`project_api_model.py`
  plan consumed by `extract_api.ml --plan`) → the `projects/` pages and
  `projects/search-index.js`; test-only corpus, golden, probe, and demo packages
  are omitted;
- `public/assets/logo.png` → `logo.png`.

In the main repository, `just docs-site` (`devtools/build-docs-site.py`)
rebuilds the site into `_build/docs-site`. It needs Python with the
`markdown` package (`PYTHON=` selects an interpreter) and `dune` for the
API extractor. `just api-docs-check` verifies extraction completeness,
core method coverage against checker arms, generated usage snippets via
`emo check`, and every internal link and anchor of the built site.

To import a fresh build into this repository, copy `_build/docs-site/`
into this root without deleting files, then review the git diff. Edit the
sources or generators in the main repository — do not edit the HTML by
hand.

## Links

- Site: <https://docs.emo-lang.cn/>
- API reference: <https://docs.emo-lang.cn/api/> (Chinese: <https://docs.emo-lang.cn/zh/api/>)
- Project API: <https://docs.emo-lang.cn/projects/> (Chinese: <https://docs.emo-lang.cn/zh/projects/>)
- Language tour: <https://docs.emo-lang.cn/guides/tour/>
- EmoUI guide: <https://docs.emo-lang.cn/guides/emo-ui/intro>
- Main repository: <https://github.com/emo-lang/emo>

## License

MIT — see the [Emo repository](https://github.com/emo-lang/emo/blob/develop/LICENSE).
