# Deadline Mate architecture

## Runtime boundaries

The browser opens Next.js on port 3000. [The app wrapper](../frontend/src/pages/_app.tsx) nests authentication, group and assignment providers around the Chakra UI page. Pages under `frontend/src/pages/` consume state and actions from `frontend/src/contexts/`. Keep translation keys in both `frontend/public/locales/{ru,en}/common.json` files per the [localization rules](../.cursor/rules/l10n-rule.mdc).

[AuthContext](../frontend/src/contexts/AuthContext.tsx) uses Axios for registration, JWT login, profile lookup and token refresh. Browser requests default to `http://localhost:8000/api` via `NEXT_PUBLIC_API_URL`. [Next.js rewrites](../frontend/next.config.js) and handlers under `frontend/src/pages/api/` also contain fixed localhost targets. For Compose, route server-side calls to `http://backend:8000`, allow the backend hostname in Django and keep browser URLs reachable from the host.

[Compose](../docker-compose.yml) runs migrations and Django’s development server through [manage.py](../backend/manage.py). The backend image alone selects `deadline_mate.wsgi:application` and expects Gunicorn, absent from [requirements.txt](../backend/requirements.txt). [Settings](../backend/deadline_mate/settings.py) read process environment variables. SQLite is the default even when the PostgreSQL 14 service is running. Set `USE_SQLITE=False` with a PostgreSQL driver to use the database service and its `pg_data` volume. Uploaded files live separately under `backend/media/`.

## Requests and persistence

[Django routing](../backend/deadline_mate/urls.py) delegates to each app’s URL configuration. Use the actual routes alongside the [API notes](api-endpoints.md). The progress, analytics and notification modules currently expose no operations.

- `backend/authentication/models.py` creates a student or teacher profile through a user save signal. A profile identifies the role used by assignment views.
- `backend/groups/models.py` stores group membership and teacher associations. Active membership matters when calculating deadlines.
- [Assignment routes](../backend/assignments/urls.py) use a router without trailing slashes. The assignment collection is `/api/assignments/assignments`. Separate resources handle group links, submissions and attachments. View sets use serializers to convert records to API responses.

## Submissions

A student posts `assignment_id` and an optional `comment` to `/api/assignments/submissions`. [SubmissionViewSet.create](../backend/assignments/views.py) checks the student profile, assignment, group access and duplicate submissions. Two errors block this path in order.

1. The view calls `student.get_active_groups()`, which [StudentProfile](../backend/authentication/models.py) does not define.
2. It then calls `assignment.is_deadline_expired()` while preparing the record. The [model](../backend/assignments/models.py) defines this as a boolean property.

The database permits one submission per assignment and student. On every save, `Submission.save()` uses the first matching active group link, taking its custom deadline when present and the assignment deadline otherwise. Later edits can therefore change the late flag. On first save, a late answer with late submissions enabled receives points calculated from the maximum and penalty percentage.

## Verification

Run the [local checks](../README.md#local-development) before exercising changes. The status route echoes request headers, so omit credentials and avoid sharing its full response. A frontend build alone skips TypeScript and ESLint errors by [configuration](../frontend/next.config.js).

For a regression check after repairing the submission path, assign work to one group with a past general deadline and a future group deadline. An active student’s first submission should return HTTP 201 and `is_late=false`. A repeat should return 400, and a student outside the assigned group should receive 403. Verify that only one answer was saved.

Record design changes and trade-offs in the [decision log](decisions/README.md).
