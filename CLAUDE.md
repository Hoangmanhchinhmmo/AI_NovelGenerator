# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

No test suite, linter, or formatter is configured. `requirements.txt` pins exact versions; do not upgrade packages casually.

```bash
pip install -r requirements.txt    # install dependencies (Python 3.9+, 3.10–3.12 recommended)
python main.py                     # launch the GUI (customtkinter Tk window)
pyinstaller main.spec              # build a standalone binary into dist/
```

Runtime logs are appended to `app.log` at the working directory (configured by `logging.basicConfig` in each `novel_generator/*.py` module — the `filename='app.log'` block is duplicated across files). The console also receives verbose prompt/response dumps from `novel_generator/common.py::invoke_with_cleaning`.

`main.spec` contains a hard-coded absolute Windows path for `customtkinter_dir`; it must be edited before PyInstaller builds work on a different machine.

## Architecture

### Entry point and UI composition

`main.py` is a trivial launcher for `ui.NovelGeneratorGUI` (in `ui/main_window.py`). The GUI class uses a **mixin-by-assignment** pattern: tab-building and handler functions are defined as module-level functions across `ui/*.py`, imported into `main_window.py`, then reattached to the class via statements like `generate_novel_architecture_ui = generate_novel_architecture_ui` at the bottom of the class body. To add a UI action, add a module-level function with `self` as its first parameter and attach it the same way.

All long-running operations (LLM calls, generation) are dispatched to daemon threads via `threading.Thread(target=task, daemon=True).start()` inside `ui/generation_handlers.py`. UI updates from those threads must go through `self.safe_log` / `self.master.after(0, ...)` — never touch Tk widgets directly from a worker.

### Adapter layer (`llm_adapters.py`, `embedding_adapters.py`)

Both modules follow the same pattern: a `BaseAdapter` ABC, one subclass per provider, and a `create_*_adapter(interface_format, ...)` factory dispatched on a lowercased string. Supported `interface_format` values include `openai`, `deepseek`, `azure openai`, `azure ai`, `ollama`, `ml studio`, `gemini`, `grok`, `阿里云百炼`, `火山引擎`, `硅基流动` (and for embeddings: `siliconflow`). When adding a provider, add the class **and** the branch in the factory — both are required.

`check_base_url()` in `llm_adapters.py` auto-appends `/v1` to base URLs. If the user needs a raw URL with no suffix, they append `#` — the helper strips the `#` and uses the URL verbatim. Do not "fix" this by stripping unconditionally.

### Generation pipeline (`novel_generator/`)

The package exposes a four-stage pipeline through `novel_generator/__init__.py`:

1. **`Novel_architecture_generate`** (`architecture.py`) — sequentially runs four prompts (core seed → character dynamics → world building → plot architecture) plus an initial character-state pass. Intermediate results are persisted to `partial_architecture.json` inside the project folder after each step, and each step is skipped if its key is already present. On success, the partial file is deleted and `Novel_architecture.txt` is written. **Crash recovery relies on this file** — do not reorganize keys or rename steps without migrating.
2. **`Chapter_blueprint_generate`** (`blueprint.py`) — produces `Novel_directory.txt`. Uses `compute_chunk_size()` (derived from `max_tokens / 200 tokens-per-chapter`) to decide between single-shot and chunked generation. Chunked mode is resumable: if `Novel_directory.txt` already contains `第N章` entries, generation restarts from `N+1`. When the file gets long, `limit_chapter_blueprint(text, 100)` feeds only the last 100 chapter blocks back into the prompt to control context size.
3. **`generate_chapter_draft`** (`chapter.py`) — `build_chapter_prompt()` is the heavy lifter: reads all four state files, calls `summarize_recent_chapters` on the last 3 chapters, generates keyword groups with `knowledge_search_prompt`, runs a Chroma similarity search per keyword group, applies `apply_content_rules`/`apply_knowledge_rules` (which tag retrieved text with `[SKIP]`/`[MOD40%]`/`[OK]`/`[PRIOR]` by chapter distance), then runs `knowledge_filter_prompt` over the assembled context before producing either `first_chapter_draft_prompt` or `next_chapter_draft_prompt`. Chapter 1 is a dedicated path that skips retrieval.
4. **`finalize_chapter`** (`finalization.py`) — updates `global_summary.txt`, rewrites `character_state.txt` via `update_character_state_prompt`, and inserts the chapter into the Chroma vector store (creating it if missing). `enrich_chapter_text` is a separate helper invoked only when the draft is too short.

The state lives entirely in **plain text files under the user-selected `filepath`**:

```
<filepath>/
├── Novel_architecture.txt       # final combined architecture
├── Novel_directory.txt          # chapter blueprint, parsed by chapter_directory_parser.py
├── character_state.txt          # rewritten after every finalize
├── global_summary.txt           # rolling summary
├── partial_architecture.json    # exists only mid-architecture-generation
├── plot_arcs.txt                # optional, used by consistency checker
├── chapters/chapter_N.txt       # one file per chapter
├── vectorstore/                 # Chroma persist_directory, collection "novel_collection"
└── 角色库/                       # role library (created by UI)
```

Chapter blueprint parsing (`chapter_directory_parser.py`) depends on **exact Chinese section labels**: `第N章 - 标题`, `本章定位：`, `核心作用：`, `悬念密度：`, `伏笔操作：`, `认知颠覆：`, `本章简述：`. If you change these labels anywhere, update both the parser regexes and `prompt_definitions.py`.

### Per-step LLM routing

`config.json::choose_configs` maps pipeline roles (`architecture_llm`, `chapter_outline_llm`, `prompt_draft_llm`, `final_chapter_llm`, `consistency_review_llm`) to **keys in `llm_configs`**, not to provider names. The handlers in `ui/generation_handlers.py` resolve `choose_configs[role]` → `llm_configs[that_key]` and read `api_key`/`base_url`/`interface_format`/`model_name`/`temperature`/`max_tokens`/`timeout` from there. This is what allows different stages to run on different providers in one session. Preserve this two-level indirection when touching config code.

`config_manager.py::load_config` auto-creates a default `config.json` on first run; the defaults in `create_config()` are the source of truth for the config schema. `config.json` is gitignored — don't commit project configs.

### Prompts and retries

`prompt_definitions.py` is a flat collection of f-string templates used across the pipeline; changing a placeholder name there requires updating every `.format(...)` call site. `novel_generator/common.py::invoke_with_cleaning` wraps all LLM calls with up-to-3 retries, strips triple-backtick fences, and prints full prompts/responses to stdout; `call_with_retry` is the more generic retry helper used by the vector-store wrappers. `remove_think_tags()` is available for stripping `<think>...</think>` from reasoning-model responses but isn't wired in by default.

### Vector store

`novel_generator/vectorstore_utils.py` wraps `langchain_chroma.Chroma` with an `LCEmbeddingWrapper` that routes through the project's embedding adapter with retry logic. The collection name is hard-coded to `novel_collection`. Switching embedding models requires clearing the `vectorstore/` directory (exposed in the UI as "clear vectorstore") because Chroma rejects mismatched embedding dimensions.

## Conventions

- Comments, log messages, user-facing strings, and prompt templates are primarily Simplified Chinese. Match the surrounding language when editing.
- Every module in `novel_generator/` re-calls `logging.basicConfig(filename='app.log', ...)` at import time. This is intentional and redundant — leave it alone unless consolidating logging setup project-wide.
- File I/O helpers in `utils.py` (`read_file`, `save_string_to_txt`, `clear_file_content`) swallow exceptions and return `""`/`None`. Downstream code assumes missing files are equivalent to empty strings.
- Contributing guide (`.github/CONTRIBUTING.md`) is in Chinese and explicitly declines support for API/configuration/deployment issues — scope bug investigation to code problems.
