# tasky

A tiny task manager CLI, written as a learning project. Pure standard library,
no runtime dependencies.

## Install

From a clone of this repository:

```bash
python -m pip install -e .
```

Or install the latest `main` directly from GitHub:

```bash
python -m pip install git+https://github.com/olympus-xi/tasky
```

## Usage

```bash
tasky add "buy milk"     # add a task
tasky list               # list pending tasks
tasky list --all         # include completed tasks
tasky done 1             # mark task 1 as completed
tasky rm 1               # remove task 1
tasky clear              # remove all completed tasks
```

Tasks are stored as JSON under `$XDG_DATA_HOME/tasky/tasks.json`
(default: `~/.local/share/tasky/tasks.json`). Override with `--file PATH`:

```bash
tasky --file ./tasks.json list
```

You can also run it without installing:

```bash
python -m tasky add "hello"
```

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## Landing page

A static landing page lives in [`web/`](web/). It is plain HTML, CSS, and
JavaScript with no build step. Asset paths are relative to that folder, so
serve it from `web/`:

```bash
python -m http.server 8000 --directory web
# then visit http://localhost:8000
```

The install snippet on the page matches the GitHub install command above.

## Layout

```
src/tasky/
  __init__.py   # version
  __main__.py   # python -m tasky entry point
  models.py     # Task dataclass
  storage.py    # JSON persistence
  cli.py        # argparse CLI
tests/
  test_storage.py
  test_cli.py
web/
  index.html      # landing page
  css/styles.css  # styles and theme variables
  js/main.js      # theme, nav, copy, footer year
  README.md       # how to preview the page
```
