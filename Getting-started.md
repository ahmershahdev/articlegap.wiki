Run the web app, submit a search, and save its results link. Use [Docker Compose](https://github.com/ahmershahdev/articlegap/blob/main/docs/docker.md) for a MariaDB setup with the worker started automatically.

## Run with SQLite

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), clone the repository, and run these commands from its root.

```sh
uv sync --locked
uv run --locked python manage.py migrate
uv run --locked python manage.py runserver
```

Start the run worker in a second terminal.

```sh
uv run --locked python manage.py process_gap_runs
```

1. Open <http://127.0.0.1:8000/>.
2. Enter `Semantic Web` as the WikiProject and `ur` as the target Wikipedia code.
3. Submit the run and keep its status URL. Refresh the page to see its progress and open the saved results once it completes.
4. Use the [editing workflow](Editing-workflow) to review candidates or create a work list.

The search calls Wikimedia services and queue time varies by project size. The README covers [frontend assets and local verification](https://github.com/ahmershahdev/articlegap#local-development) and [Wikimedia sign-in](https://github.com/ahmershahdev/articlegap#wikimedia-sign-in). For hosting, see the [Toolforge runbook](https://github.com/ahmershahdev/articlegap/blob/main/docs/toolforge.md).
