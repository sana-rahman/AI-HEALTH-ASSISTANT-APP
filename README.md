# AI Health Assistant UI

## Setup
```bash
npm install
npm run dev
```

## Localhost
Open:
http://localhost:5173

## Pages
- Home
- Symptom Chat
- Dashboard

## Run with Docker Compose

The app runs as three containers: the React/Nginx web frontend, the Node API, and MySQL.
The API handles registration, login, rule-based symptom guidance, and consultation history.

1. Copy `.env.example` to `.env`.
2. Replace `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`, and `SESSION_SECRET` with unique random values. Do not commit `.env`.
3. From the project root, run:

   ```bash
   docker compose up --build
   ```

4. Open [http://localhost:8080](http://localhost:8080). MySQL data is kept in the `mysql_data` Docker volume.

If port 8080 is already in use, set `APP_PORT=8081` in `.env` and open [http://localhost:8081](http://localhost:8081).

Stop the containers with `docker compose down`. To remove the database and all saved accounts/consultations, explicitly run `docker compose down -v`.

The API creates an HTTP-only session cookie and stores password hashes rather than passwords. The sample Compose setup uses HTTP and is for local development only. For a public deployment, use HTTPS, set `COOKIE_SECURE=true`, protect secrets with the platform's secret manager, and configure backups and appropriate health-data privacy controls.

Symptoms and generated guidance are stored in the user's account history. The current rule-based guidance is informational and is not a diagnosis or substitute for a qualified health professional. Do not use this sample setup for real patient data without a security, privacy, and regulatory review.
