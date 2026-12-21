# 3-tier-Docker-Project-
This project runs an Nginx frontend, a Node.js API, and a PostgreSQL database using Docker Compose. The API connects to the database; the frontend currently serves a static page.”
_____________________________________________________________________________________________________________________________
##Suggested project structure:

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
_____________________________________________________________________________________________________________________________
compose.yaml:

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

Run: docker compose up --build
_________________________________________________________________________________________________________________________
From your current prompt, create the folders
Run: mkdir frontend, api, db

docker-3-tier/
├── compose.yaml
├── frontend/
│   └── Dockerfile
├── api/
│   ├── Dockerfile
│   └── package.json
└── db/
    └── init.sql

Next, add the files inside them; Compose needs a Dockerfile in both frontend and api, plus db/init.sql because the Compose file mounts it.

In VS Code, open C:\docker-3-tier and create these files:

frontend/Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html

api/Dockerfile
Dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install
COPY server.js ./
EXPOSE 3000
CMD ["npm", "start"]

api/package.json
json
{
  "name": "docker-3-tier-api",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "pg": "^8.13.1"
  }
}

api/server.js
javascript
const http = require("http");
const { Pool } = require("pg");

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

http.createServer(async (_req, res) => {
  try {
    await pool.query("SELECT 1");
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("API is running and connected to PostgreSQL.");
  } catch {
    res.writeHead(500, { "Content-Type": "text/plain" });
    res.end("API is running, but the database connection failed.");
  }
}).listen(process.env.PORT || 3000, "0.0.0.0");

db/init.sql
sql
SELECT 1;

notepad .\frontend\index.html
html
<!doctype html>
<html>
  <head><title>Docker 3-Tier App</title></head>
  <body>
    <h1>Frontend is running</h1>
    <p>Served by Nginx.</p>
  </body>
</html>

Your folders should now contain those files alongside compose.yaml. Then run: docker compose up --build

In VS Code, create each file inside its matching folder, then paste the matching code into it:

Open C:\docker-3-tier in VS Code.
In the Explorer panel, right-click frontend → New File → enter Dockerfile. Open it, paste the frontend/Dockerfile code, then press Ctrl+S.
Repeat inside frontend for index.html.
Right-click api → New File. Create Dockerfile, package.json, and server.js one at a time; paste each matching code into its file and press Ctrl+S.
Right-click db → New File → enter init.sql, paste its code, and press Ctrl+S.
Be careful to create the file inside the correct folder and use the exact filename—especially Dockerfile with no extension. Then run docker compose up --build from the folder containing compose.yaml.

