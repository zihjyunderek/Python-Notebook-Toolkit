# AGENTS.md — Python-Notebook-Toolkit

Notebooks for a first look at a new dataset: folder trees, columns, missing values, summary statistics, merges and a GeoPandas preview. Public.

## Project facts

| Item | Value |
| --- | --- |
| Run | `uv sync` · open a notebook in `notebooks/` with the project's environment as its kernel |
| Python | 3.14 via uv — `pyproject.toml` + `uv.lock` |
| Data | none in the repo; each notebook takes its paths in its first cells |
| Licence | BSD 3-Clause (`LICENSE.txt`) |
| Do not touch | the numbered notebook order (`01_` … `09_`) |

## Gotchas

- `07_folder_preserved_delete_files.ipynb` deletes every file under its `folder_path` (the folders stay), and its second cell replaces each file with an empty `.json`: point it at a copy.
- The paths in the first cells are examples from older projects; change them before running.

## House rules not visible from the code

1. Public repository: no client, employer or personal data, not even in a cell's output.
2. Ask Derek before deleting data, force-pushing, or sending anything (skill 10 §3).
3. Agents commit locally; the owner pushes; no pull requests unless asked (skill 03 §5.1).

## Skills

Derek's skills are installed on the agent platform and trigger on demand — don't paste their contents here. Master repo: `D:\Github-2026\Derek-skills` (GitHub `zihjyunderek/Derek-skills`). If a needed skill is not installed in this environment, read it from the master repo when accessible; otherwise say so and ask Derek rather than improvising the convention.

This file wins over Derek's skills inside this repo; the skills fill what it leaves open.

## Decisions & state

The README lists the notebooks; a new notebook takes the next number and a line there.
