# 3-tier-Docker-Project-
This project uses a three-tier architecture: the browser loads the frontend served by Nginx, the frontend communicates with a Node.js API, and the API reads from and writes to a PostgreSQL database.

docker-3-tier/
├── compose.yaml
├── frontend/
│   └── Dockerfile
├── api/
│   ├── Dockerfile
│   └── package.json
└── db/
    └── init.sql
