# AGENTS.md — Python-Notebook-Toolkit

Notebooks for a first look at a new dataset: folder trees, columns, missing values, summary statistics, merges and a GeoPandas preview. Public.

## Project facts

| Item | Value |
| --- | --- |
| Run | `uv sync` · open a notebook in `notebooks/` with the project's environment as its kernel |
| Python | 3.14 via uv — `pyproject.toml` + `uv.lock` |
| Data | outside the repo; each notebook takes its paths in its first cells |
| Licence | BSD 3-Clause (`LICENSE.txt`) |
| Read-only | the numbered notebook order (`01_` … `09_`) |

## Gotchas

- `07_folder_preserved_delete_files.ipynb` deletes every file under its `folder_path` (the folders stay), and its second cell replaces each file with an empty `.json`: point it at a copy.
- The paths in the first cells are examples from older projects; change them before running.

## House rules not visible from the code

1. Public repository: client, employer and personal data stay outside it, cell outputs included.
2. Derek approves each deletion of data, each force-push, and anything sent (skill 10 §3).
3. Agents commit locally and the owner pushes; an agent pushes, force-pushes or opens a pull request only when Derek asks in the session (skill 03 §5.1).
4. Several agents may work here at once: before the first edit, read `git status --porcelain` and `.git/CLAIMS.md`, claim your paths there, and never commit or overwrite a change you did not make (Derek-skills skill 13 §15). An agent that is not a frontier model, or is unsure, reads `D:\Github-2026\Derek-skills\AGENTS.md` first.

## Skills

Derek's skills are installed on the agent platform and trigger on demand; this file names skills and their text stays in the skills. Master repo: `D:\Github-2026\Derek-skills` (GitHub `zihjyunderek/Derek-skills`). If a needed skill is not installed in this environment, read it from the master repo when accessible; otherwise say so and ask Derek for the convention.

This file wins over Derek's skills inside this repo; the skills fill what it leaves open.

## Decisions & state

The README lists the notebooks; a new notebook takes the next number and a line there.
