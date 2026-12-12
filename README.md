# Deadline Mate

English · [Русский](README.ru.md)

Teachers manage student groups, assign work with deadlines and review progress. Students see their assignments and due dates and can try to mark work complete by submitting an answer. **Submission currently fails** in the API. See the [submission flow](docs/architecture.md#submissions) for the two known blockers.

The Next.js and Chakra UI interface supports Russian and English, with light and dark themes. The MVC design uses Django and Django REST Framework for the API. Group analytics and personal completion statistics are project goals. The progress, analytics and notification URL lists are still empty.

The project is under development. Follow [Issues](https://github.com/Gribbirg/deadline-mate/issues) for plans and status. The previously listed [demo](http://89.169.144.112:3000) has not been verified.

## Local development

Use Python 3.10 and Node.js 18 with npm, matching the Dockerfiles. These shell commands use SQLite, the Django default. Pillow is required by the avatar fields and is missing from the requirements file.

~~~sh
git clone https://github.com/Gribbirg/deadline-mate.git
cd deadline-mate/backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt Pillow
python manage.py check
python manage.py migrate
python manage.py runserver
~~~

In PowerShell, activate with `.\.venv\Scripts\Activate.ps1`. In another terminal, start from the repository root.

~~~sh
cd frontend
npm install
npm run dev
~~~

Open [API status](http://localhost:8000/api/status) without a trailing slash and check for `"status": "ok"`. Open the [web app](http://localhost:3000), switch languages and change the theme. Inspect API operations in [Swagger](http://localhost:8000/swagger/).

## Docker Compose and PostgreSQL

The original `docker-compose up` command (now `docker compose up`) expects a root `.env` copied from [sample.env](sample.env). Set a private Django key and database credentials. For PostgreSQL 14, add `USE_SQLITE=False` and include a PostgreSQL driver such as `psycopg2-binary` alongside Pillow in the backend image.

A fresh checkout needs a frontend lockfile for the Dockerfile’s `npm ci`. Running `npm install` in `frontend/` generates it. Next.js server-side proxies also target localhost, which points back to the frontend inside Docker. See [runtime boundaries](docs/architecture.md#runtime-boundaries) before using the full stack.

## Contributing

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Branch from `main`, open a pull request against `main` and leave merging to a human reviewer.

[Architecture](docs/architecture.md) · [Decision log](docs/decisions/README.md) · [Changelog](CHANGELOG.md)
