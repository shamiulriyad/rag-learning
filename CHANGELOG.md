# Changelog

## 0.1.3 (2026-11-29)

Fixes for problems a first-time user hits today.

- **Default model:** `LLM_MODEL` now defaults to `gemini-flash-lite-latest`
  (settings, `.env.example` and the generator's template). The old default,
  `gemini-2.5-flash`, is no longer available to new API keys, so `rag-kit ask`
  failed with `404 NOT_FOUND` for them. Existing projects keep whatever their
  `.env` sets; if yours says `gemini-2.5-flash` and answers fail with 404,
  change it.
- **Generator:** with uv, the project's `.venv` is created with `--seed`, so it
  contains pip. Before, `pip install "ragkit-dev[ui]"` in an activated project
  either failed or installed into a different Python found on `PATH`.
- **UI:** `rag-kit ui` listens on `localhost` only, like `rag-kit serve`, and
  no longer prints the machine's network and public addresses. A new `--host`
  option opens it to the network on purpose (`--host 0.0.0.0`).

## 0.1.2 (2026-11-26)

A new chat UI, and cleaner ingestion of typeset books.

- **UI (`rag-kit ui`):** a chat page. The question box stays at the bottom of
  the page after every answer, and the chat keeps its history. Each answer
  shows its sources as cards (file, page, relevance, full text) and a footer
  with the number of sources and the time taken. **Sources only** shows the
  matching chunks without an AI call. The sidebar library adds documents in a
  dialog (drag and drop) and deletes them after a confirmation. A new project
  shows "Your library is empty" instead of an error, and Streamlit's unrelated
  "Deploy" button is hidden.
- **Ingest:** table-of-contents pages (lines ending in dot leaders) are no
  longer indexed. They matched every question that named a chapter and pushed
  the real content out of the results. Text and Markdown files are never
  dropped this way.
- **Ingest:** ligature characters such as `ﬁ` become plain letters, so
  "efﬁcient" is stored and searched as "efficient". Superscripts are kept.
- **Ingest:** the page report separates table-of-contents, diagram/formula and
  scrambled pages. Only scrambled pages warn, and the hint no longer suggests
  font repair for ordinary PDFs.
- **Docs:** the README is rewritten for first-time users.
- To apply the ingest fixes to documents indexed with an older version, ingest
  them again; re-ingesting replaces their chunks.

## 0.1.1 (2026-11-10)

Release fix only; the `ragkit-dev` package code is the same as 0.1.0.

- **npm:** `rag-kit-dev` 0.1.1 is the first generator release on npm. Its 0.1.0
  was never published: the release workflow passed the tarball to `npm publish`
  as `dist-npm/…tgz`, which npm reads as a GitHub `owner/repo` shorthand; it now
  passes `./dist-npm/…tgz`. Use `npx rag-kit-dev@latest` (0.1.1 or later).
- **PyPI:** `ragkit-dev` 0.1.0 is published and stays valid; 0.1.1 is released
  alongside it because the generator pins `ragkit-dev==<its own version>`.

## 0.1.0rc1 (release candidate)

Release candidate for 0.1.0, used to rehearse the release on TestPyPI. It
contains everything listed under 0.1.0 below; the generator's npm version is
`0.1.0-rc.1`. Rehearsals never publish to PyPI or npm.

## 0.1.0 (2026-11-10)

First packaged release: the toolkit is now the installable Python package
`ragkit-dev` on PyPI (import name `rag_kit`) with a `rag-kit` command. The
distribution is not called `rag-kit`: PyPI's name-similarity check would reject
`rag-kit` as too close to the existing, unrelated `ragkit` project.

### Migrating from the script-based checkout

Install the checkout as a package first (`pip install -e ".[local,gemini]"`,
plus `api`, `ui` or `dev` as needed; see the README).

| Before | Now |
| ------ | --- |
| `pip install -r requirements.txt` | `pip install -e ".[local,gemini]"` |
| `pip install -r requirements-api.txt` / `-ui.txt` / `-dev.txt` | extras `api`, `ui`, `dev` |
| `python cli.py <command> …` | `rag-kit <command> …` or `python -m rag_kit <command> …` |
| `python ingest.py FILE` | `rag-kit ingest FILE` |
| `python ingest.py --pdf FILE` | `rag-kit ingest FILE` (`--pdf` was removed) |
| `python ask.py "question"` | `rag-kit ask "question"` |
| `uvicorn main:app` | `rag-kit serve`, or `uvicorn rag_kit.api:app` |
| `streamlit run streamlit_app.py` | `rag-kit ui` |
| `python scripts/smoke_bge_m3.py` | `rag-kit check --deep` |
| `from rag.pipeline import Pipeline` | `from rag_kit import Pipeline` (or `rag_kit.pipeline`) |
| `from rag.<module> import …` | `from rag_kit.<module> import …` (same module names) |
| `import config; config.TOP_K` | `from rag_kit import Settings; Settings.load().top_k` |
| `main.create_app(...)` | `rag_kit.api.create_app(...)` |
| logger `rag` | logger `rag_kit` |
| `rag.step07_user_question` | removed (unused; the CLI and API take the question) |

### Changed behaviour

- **Project folder.** Commands work on the project given by `--project DIR`,
  else `RAG_PROJECT_DIR`, else the nearest folder at or above the current
  directory that contains `rag-kit.toml`. Without one they stop with an error.
  Previously paths were tied to the folder `cli.py` lived in, so commands
  worked from anywhere; now run them inside the project or pass `--project`.
  This repository contains a `rag-kit.toml`, so its `.env` and `qdrant_data/`
  keep working.
- **Environment export.** Importing `config` used to copy every `.env` key,
  including `GOOGLE_API_KEY`, into `os.environ`. Now only the `rag-kit`
  command, the default API app and the UI export, and only an allow-list
  (Hugging Face / PyTorch runtime variables, proxies, CA bundles, plus names
  in `RAG_EXPORT_ENV`). rag-kit's own settings are never exported. See
  "Variables for other libraries" in the README.
- **`rag-kit serve` / `ui`** always pass the project to the server process in
  `RAG_PROJECT_DIR`; `--collection` still applies to that process only.
- **`rag-kit check`** reads dependencies from the installed package's extras
  and names the extra to install (`pip install "ragkit-dev[api]"`). It also
  prints the project folder and the names of exported variables, and explains
  how to create `.env` from `.env.example` when it is missing.
- **UI uploads** go to the project's `uploads/` folder.
- **API** returns 503 when no project can be found.

### Unchanged

Collection defaults (`pdf_rag`, `BAAI/bge-m3`), the chunk ID namespace and
metadata keys, the `[S1]` source markers, the `/health`, `/query` and
`documents --json` schemas, and the 4000-character question limit. Existing
Qdrant collections need no migration.

### Project generator

- New npm package `rag-kit-dev` (in `generator/`, version-locked to rag-kit):
  `npx rag-kit-dev my-rag` creates a project with `rag-kit.toml`,
  `.env.example`, `.gitignore`, `requirements.txt`, `data/`, `example.py` and
  a README, and installs rag-kit into `.venv` with uv or pip. It never creates
  `.env`, asks for API keys, downloads the embedding model, overwrites files or
  deletes anything.

### Earlier fixes in this release

- Header/footer removal no longer deletes matching words from body text.
- The Gemini SDK is imported only when an answer is generated.
- Settings are an injectable, side-effect-free `Settings` object.
- Library code logs instead of printing; `--json` keeps stdout pure.
- API application factory (`create_app`) with a race-free pipeline and a
  4000-character question limit.
