# Deadline Mate

[English](README.md) · Русский

Преподаватели управляют группами студентов, назначают задания со сроками и следят за выполнением. Студенты видят свои задания и сроки, а для отметки о выполнении отправляют ответ. **Сейчас сдача задания завершается ошибкой** в API. Две известные причины описаны в [разделе о сдаче](docs/architecture.md#submissions).

Интерфейс на Next.js и Chakra UI поддерживает русский и английский языки, светлую и тёмную темы. В архитектуре MVC за API отвечают Django и Django REST Framework. В планах есть аналитика по группам и персональная статистика выполнения. Списки маршрутов для прогресса, аналитики и уведомлений пока пусты.

Проект в разработке. Планы и статус доступны в [Issues](https://github.com/Gribbirg/deadline-mate/issues). Доступность указанной ранее [демоверсии](http://89.169.144.112:3000) не проверялась.

## Локальная разработка

Понадобятся Python 3.10 и Node.js 18 с npm, как в Dockerfile обоих сервисов. При таком запуске Django по умолчанию использует SQLite. Для аватаров нужна библиотека Pillow, которой пока нет в списке зависимостей.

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

В PowerShell для активации используйте `.\.venv\Scripts\Activate.ps1`. Во втором терминале из корня репозитория запустите клиент.

~~~sh
cd frontend
npm install
npm run dev
~~~

Откройте [страницу состояния API](http://localhost:8000/api/status) без завершающего слеша и проверьте наличие `"status": "ok"`. В [веб-приложении](http://localhost:3000) переключите язык и тему. Операции API доступны в [Swagger](http://localhost:8000/swagger/).

## Docker Compose и PostgreSQL

Для исходной команды `docker-compose up` (сейчас `docker compose up`) скопируйте [sample.env](sample.env) в `.env` в корне проекта. Задайте собственный секретный ключ Django и учётные данные базы. Для PostgreSQL 14 добавьте `USE_SQLITE=False` и включите в образ серверной части Pillow и драйвер PostgreSQL, например `psycopg2-binary`.

В свежей копии проекта нет файла фиксации версий для команды `npm ci` из Dockerfile клиента. Команда `npm install` в `frontend/` создаст его. Серверные прокси Next.js обращаются к localhost, который внутри Docker указывает на сам контейнер клиента. Перед запуском всех сервисов изучите [схему подключений](docs/architecture.md#runtime-boundaries).

## Участие в разработке

Прочитайте [AGENTS.md](AGENTS.md) и [CONTRIBUTING.md](CONTRIBUTING.md). Создайте тематическую ветку от `main` и откройте pull request в `main`. После проверки участник проекта выполнит слияние вручную.

[Архитектура](docs/architecture.md) · [Журнал решений](docs/decisions/README.md) · [История изменений](CHANGELOG.md)
