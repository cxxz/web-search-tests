# Web Search Tests

This project shows how to integrate and use the **web-search** skill from the
[`useful-agent-skills`](https://github.com/cxxz/useful-agent-skills) repository
inside a standalone Python project.

The `web-search` skill enables agents to perform **up-to-date web research**
by combining Google search with webpage reading and summarization.

## Project Layout

```text
web-search-tests/
├── CLAUDE.md
├── pyproject.toml
└── README.md
````

The actual `web-search` skill code is **not vendored directly** in this repo.
Instead, you download it into your agent framework’s `skills` directory.

## Prerequisites

* Python **3.12**
* [`uv`](https://github.com/astral-sh/uv)
* An agent framework (Claude Code, OpenCode, Cursor, etc.)
* API keys for:

  * Bright Data
  * Jina Reader
  * An OpenAI-compatible LLM provider (for summarization)

## Environment Setup

### 1. Install `uv` and create a virtual environment

From the project root:

```bash
uv venv --python 3.12
uv sync
```

This will create and sync a local virtual environment based on `pyproject.toml`.


## Installing the `web-search` Skill

Download or clone the `web-search` skill into your framework’s skills folder:

```text
.<framework>/skills/web-search
```

Where `<framework>` can be:

* `claude`
* `opencode`
* `cursor`
* or any other compatible agent framework

The source is here:

```
https://github.com/cxxz/useful-agent-skills/tree/main/skills/web-search
```

After installation, the folder should look like:

```text
web-search/
├── .env.sample
├── SKILL.md
└── scripts/
```

## API Keys & Configuration

### 1. Bright Data (Google Search)

Create an API token at:

```
https://brightdata.com/cp/setting/users
```

### 2. Jina Reader API

Get an API key from:

```
https://jina.ai/reader/
```

### 3. Summary LLM API Key

Use **any OpenAI-compatible provider** (OpenAI, Azure OpenAI, local gateway, etc.).


### Create `.env`

Inside the `web-search` folder, create a `.env` file:

```env
BRIGHTDATA_API_TOKEN=xxx-yyy-zzz
JINA_API_KEY=jina_xxxyyyzzz
SUMMARY_LLM_API_KEY=csk-xxxyyyzz
```

> You can copy from `.env.sample` as a starting point.


## Usage Examples

> When using `uv`, prefix commands with `uv run`.

### Google Search

```bash
uv run python <skill_folder>/scripts/google_search.py \
  --query "LLM scaling laws 2025"
```

### Read a Webpage

Read a **summary** (default):

```bash
uv run python <skill_folder>/scripts/read_webpage.py \
  --url "https://openai.com/index/openai-for-healthcare/"
```
