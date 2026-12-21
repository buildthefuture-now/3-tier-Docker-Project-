# 3-Tier Docker Compose Project

A starter project that runs an Nginx frontend, a Node.js API, and a PostgreSQL database using Docker Compose. The API connects to the database. The frontend currently serves a static page and does not yet call the API.

## Architecture

```text
Browser → Nginx frontend

Node.js API → PostgreSQL database
```

## Project Structure

```text
docker-3-tier/
├── compose.yaml
├── frontend/
│   ├── Dockerfile
│   └── index.html
├── api/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── db/
    └── init.sql
```

## Docker Compose Configuration

The services are defined in `compose.yaml`:

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "8080:80"
    depends_on:
      - api

  api:
    build: ./api
    environment:
      PORT: 3000
      DATABASE_URL: postgres://app:secret@db:5432/appdb
    expose:
      - "3000"
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  postgres_data:
```

## Run the Project

From the project root—the folder containing `compose.yaml`—start the services:

```powershell
docker compose up --build
```

Open the frontend at:

```text
http://localhost:8080
```

Stop the services by pressing **Ctrl+C**, or run:

```powershell
docker compose down
```

To also remove the database volume and its stored data, run:

```powershell
docker compose down -v
```

## Note

The database credentials shown in `compose.yaml` are for local learning only. Do not use real passwords or production credentials in a public repository.
