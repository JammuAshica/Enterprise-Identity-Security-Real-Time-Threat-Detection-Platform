# Enterprise Identity Security & Real-Time Threat Detection Platform

A demonstration identity-security and security-operations platform. A React dashboard connects to a FastAPI service and PostgreSQL database to manage demo identities, record security events, evaluate suspicious activity, and support incident triage.

## About the project

The project illustrates an end-to-end security workflow:

1. A user signs in and receives JWT access and refresh tokens.
2. The API checks the user's role and active session when protected routes are called.
3. Authentication and authorization activity is stored as security events.
4. The threat engine evaluates applicable events against configurable rules.
5. Detections create alerts and incidents for analyst review.
6. Analysts can investigate incidents, assign ownership, apply account containment, and document resolution.

All demo identities, locations, IP addresses, and attack activity are synthetic. This project is intended for coursework and local demonstrations, not production security operations.

## Features

- **Authentication and sessions:** JWT access/refresh tokens, password hashing, session tracking, logout, and session revocation.
- **Role-based access:** administrator, security analyst, and employee roles.
- **Security event monitoring:** searchable audit logs, event details, dashboard metrics, and a periodically refreshed event feed.
- **Threat detection:** synthetic brute-force, impossible-travel, and privilege-escalation scenarios, plus benign baseline traffic.
- **Incident response:** alert review and acknowledgment, analyst assignment, account containment, and incident resolution.
- **Employee self-service:** user profile, directory, personal activity, and access-request submission.
- **API documentation:** interactive FastAPI documentation at `/docs`.

### Detection examples

| Scenario | Example rule |
|---|---|
| Brute force | Detects five or more failed logins in a five-minute window by username or source IP; repeated activity creates an alert and incident and may lock the target account. |
| Impossible travel | Compares consecutive geolocated sign-ins within 12 hours and alerts when calculated travel speed exceeds 800 km/h. |
| Privilege escalation | Detects at least three denied privileged-access attempts by a user within ten minutes. |

These are configurable, rule-based demonstrations. A detection is a signal for investigation, not proof of malicious activity.

## Technology

- **Frontend:** React 18, Vite, Tailwind CSS
- **Backend:** Python 3.11+, FastAPI, Pydantic, SQLAlchemy
- **Database:** PostgreSQL
- **Deployment:** Docker Compose and Nginx

The frontend uses same-origin `/api/v1` requests. Vite proxies these requests during frontend development; Nginx proxies them in the Compose deployment.

## Run with Docker Compose

Install Docker Desktop and start its engine. From the repository root, create a private environment file from the example:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and replace every placeholder. Configure a PostgreSQL password, a random JWT secret of at least 32 characters, and four distinct demo-account passwords of at least 12 characters. Use URL-safe characters for the PostgreSQL password because it is embedded in the database URL. Keep `.env` private and do not commit it.

Start the application:

```powershell
docker compose up --build
```

Open:

- Dashboard: `http://localhost:8081`
- API health: `http://localhost:8000/health`
- API documentation: `http://localhost:8000/docs`

Demo usernames are `admin`, `analyst_jane`, `john_doe`, and `sarah_connor`. Enter the password configured for the account in `.env`; do not store demo passwords in source code.

### Demonstrate a detection

1. Sign in with an administrator or analyst demo account.
2. Open **Attack Simulator** and select a synthetic scenario.
3. Review its events in the dashboard or **Live SOC Feed**.
4. Inspect the resulting alert and incident in the dashboard and incident-response view.
5. For an incident, try analyst assignment, temporary account containment, or resolution notes.

To stop the stack while retaining database data, press `Ctrl+C` or run `docker compose down`. The named PostgreSQL volume persists across restarts. `docker compose down -v` deletes the application and test database volumes; use it only if you intend to discard that data.

## Run backend tests

The tests use a separate PostgreSQL database and enforce a minimum of 80% statement coverage. The test setup creates and drops tables in that database, so do not point it at a database containing data you need to keep.

```powershell
docker compose --profile test run --build --rm tests
```

The test database uses its own named volume, separate from the application database.

## Security and project limitations

- This is a local demo, not a production-hardened service. It has no real identity-provider, geolocation, threat-intelligence, or SIEM integration.
- Simulator endpoints are demonstration controls and do not require authentication in the current API implementation. Do not expose the service to an untrusted network.
- Older reachable Git commits contain former synthetic demo passwords. Treat those historical values as exposed and do not reuse them; rotate any external account or service that may still use one.
- `.env` contains local secrets and is excluded by `.gitignore`. Do not commit it or share screenshots that show its contents.

## Repository layout

```text
backend/             FastAPI application, models, services, routes, and tests
frontend/            React dashboard and API client
docker-compose.yml   PostgreSQL, backend, frontend, and isolated test services
```

For the detailed architecture, data model, authentication flow, detection rules, incident workflow, and verification results, see [PROJECT_REPORT.md](./PROJECT_REPORT.md).
