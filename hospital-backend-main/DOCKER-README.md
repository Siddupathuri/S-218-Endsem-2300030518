Deploying hospital backend with Docker Compose

This repository contains a Dockerfile and a docker-compose configuration to run the Hospital backend together with a MySQL database.

Quick start (PowerShell on Windows):

1. From the project root (where `docker-compose.yml` and `Dockerfile` live):

```powershell
docker compose up --build
```

2. The backend will be reachable at http://localhost:8081 (the application exposes port 8081).

Notes:
- The compose file will create a MySQL 8 container with database `hospital` and user `root` / `root`.
- The Spring Boot app reads database settings from environment variables set in the compose file (they override `application.properties`).
- For production, do NOT use root/root credentials. Use a `.env` file or CI secrets and secure volumes.

If you want to stop and remove containers and volumes:

```powershell
docker compose down -v
```

Troubleshooting:
- If the app starts before MySQL is ready, the app may fail to connect initially. Restarting the app container (or running `docker compose restart app`) usually fixes this once MySQL is up.
- To inspect logs:

```powershell
docker compose logs -f
```

Advanced: consider adding a small entrypoint script that waits for the MySQL port before launching the JVM for more robust startup ordering.
