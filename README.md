# Django Todo App

Simple Django Todo application with Docker support.

## Prerequisites

- Python 3.x (for local run)
- Docker and Docker Compose (for containerized run)

## Run Locally

1. Create and activate a virtual environment.
2. Install dependencies:

   ```bash
   pip install django==2.2.7
   ```

3. Run migrations:

   ```bash
   python manage.py migrate
   ```

4. Start the development server:

   ```bash
   python manage.py runserver
   ```

5. Open [http://localhost:8000](http://localhost:8000)

## Run with Docker

Build and run with Docker Compose:

```bash
docker compose up --build
```

Then open [http://localhost:8000](http://localhost:8000)

To stop containers:

```bash
docker compose down
```

## Project Structure

- `todoApp/` - Django project settings and URLs
- `todos/` - Todo application code
- `Dockerfile` - Container image configuration
- `docker-compose.yml` - Multi-container run configuration
