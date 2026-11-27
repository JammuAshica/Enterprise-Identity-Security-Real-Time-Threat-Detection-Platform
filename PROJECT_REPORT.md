# Enterprise Identity Security & Real-Time Threat Detection Platform

**Project report**

**Repository:** [JammuAshica/Enterprise-Identity-Security-Real-Time-Threat-Detection-Platform](https://github.com/JammuAshica/Enterprise-Identity-Security-Real-Time-Threat-Detection-Platform)
**Updated:** 27 November 2026

## 1. Project overview

The Enterprise Identity Security & Real-Time Threat Detection Platform is a demonstration security operations system for identity and access management (IAM), security event monitoring, rule-based threat detection, and incident response. It provides a browser dashboard backed by a REST API and a PostgreSQL database.

The project shows how identity activity—such as logins, failed authentication attempts, and denied access—can be recorded, evaluated against detection rules, and presented to security staff as alerts and incidents. Its threat scenarios and account data are synthetic. It is intended for coursework and demonstration, not production security operations.

## 2. Objectives and scope

The platform is designed to:

- Authenticate users and issue short-lived access tokens and refresh tokens.
- Enforce administrator, security analyst, and employee permissions.
- Track and revoke user sessions.
- Record authentication and authorization activity for review.
- Demonstrate brute-force, impossible-travel, and privilege-escalation detections.
- Create alerts and incidents from detections and support analyst triage.
- Provide employee self-service and synthetic normal traffic for comparison.

The application does not connect to a real identity provider, threat-intelligence service, geolocation provider, endpoint detection system, or SIEM. Simulated IP addresses, locations, and attacks are examples, not evidence of real-world activity.

## 3. Technology and architecture

| Component | Technology and responsibility |
|---|---|
| Web client | React 18, Vite, and Tailwind CSS; login, dashboards, event review, user management, simulation, and incident workflows |
| API service | Python 3.11+, FastAPI, and Pydantic; authentication, authorization, event, alert, incident, and simulator endpoints |
| Persistence | PostgreSQL accessed through SQLAlchemy; stores users, sessions, events, alerts, and incidents |
| Container deployment | Docker Compose; runs PostgreSQL, the API, and an Nginx-served frontend |
| API documentation | FastAPI OpenAPI documentation at `/docs` |

In the Compose deployment, the frontend is available on port `8081`, the API on port `8000`, and PostgreSQL on its internal Compose network. Nginx serves the frontend and proxies `/api/` requests to FastAPI. The application uses same-origin API paths. In frontend development mode, Vite proxies `/api` requests to the local API.

At backend startup, the application creates database tables from its SQLAlchemy models and seeds the synthetic demo users. If the event table has fewer than five entries, it also inserts baseline events. This project currently uses schema creation at startup rather than a database migration tool.

## 4. Data model

The primary database entities are:

| Entity | Purpose and key information |
|---|---|
| User | Username, email, department, role, bcrypt password hash, active/locked state, failed-login count, and lockout expiry |
| User session | User association, access-token and refresh-token identifiers (`jti`), creation and expiry times, IP/user agent, and revocation state |
| Security log | Event type, timestamp, username/user ID, IP address, optional location coordinates, user agent, HTTP endpoint/status, and event details |
| Security alert | Detection rule, title, description, severity, target user/source IP, metadata, acknowledgment state, and associated incident |
| Incident | Title, description, severity/status, target user/source IP, assigned analyst, mitigation actions, resolution notes, and timestamps |

Alerts may reference an incident. Incidents may reference an assigned or resolving user. User sessions are revoked when their user is deleted. Security logs capture the audit trail used by the dashboard and detection engine.

## 5. Authentication and authorization

Users sign in with a username or email and a password. Passwords are checked against bcrypt hashes; the application seeds hashes from four separately configured environment variables and does not store those configured demo passwords in its source code.

On successful login, the API issues:

- A signed JWT access token, valid for 30 minutes by default.
- A signed JWT refresh token, valid for seven days by default.
- A database session record containing the token identifiers and session metadata.

Protected API requests validate the access-token signature, expiry, token type, user state, and matching unrevoked session record. Refresh requests validate the refresh-token identifier against its session, then issue a new access token and update the access-token identifier stored for that session. Logging out revokes the current session. Users can list their sessions and revoke a session; administrators can revoke other users’ sessions. A password change invalidates existing sessions.

Role-based authorization is enforced in API dependencies, not only by hiding dashboard navigation. The main role capabilities are:

- **Administrator:** user administration and access to security and incident operations.
- **Security analyst:** review security events, alerts, and incidents; manage incident response and supported account lock/unlock actions.
- **Employee:** use their profile, directory, personal activity, and access-request functions. Security-event and incident APIs require the administrator or analyst role, even where a shared dashboard navigation item is visible.

Failed password attempts are counted. The default configuration locks an account after five consecutive failures for 15 minutes. A lockout expiry allows the account to unlock automatically on a later authentication check.

## 6. Event processing and detection rules

Authentication and access events are stored as security logs. The API and simulator pass relevant log entries to the threat engine, which evaluates rules and persists any resulting alerts and incidents. Dashboard statistics, recent alerts, and event lists are fetched from the API. The dashboard refreshes its data periodically; the live feed polls for updates every three seconds. The API also exposes a WebSocket endpoint for security-event streaming.

The main rules use configurable thresholds:

| Rule | Evaluation | Result |
|---|---|---|
| Brute-force attack | Counts failed logins in a five-minute window by target username and by source IP. The default alert threshold is five. | Creates a HIGH alert and incident at threshold; the alert/incident becomes CRITICAL at ten or more failures. When the target is a known user, the rule also applies a temporary lockout using the configured lockout duration. Duplicate alerts within the evaluation window are suppressed. |
| Impossible travel | Compares a geolocated sign-in with the user’s previous geolocated event within the prior 12 hours. It calculates great-circle distance using the Haversine formula, ignores displacements under 20 km, and compares travel speed with the default 800 km/h threshold. | A speed above the threshold creates a HIGH alert and an OPEN HIGH incident. A recent alert for the same user suppresses a duplicate for one hour. |
| Privilege escalation | Counts denied privileged-access events for a user in a ten-minute window. The default threshold is three denials. | Creates a CRITICAL alert and incident describing the user, endpoint, and IP address. Duplicate alerts in the rule window are suppressed. |
| Account lockout | Processes an account-locked event. | Creates a HIGH account-lockout alert. |

These are deterministic demonstration rules, not a trained model or a complete threat-detection system. Their effectiveness depends on the quality of event fields and configuration. Synthetic coordinates and fixed thresholds can produce results that should not be interpreted as a real compromise assessment.

## 7. Application workflows

### 7.1 Security dashboard

After an authorized user signs in, the dashboard displays event and failure counts, alert severity totals, active incident counts, locked accounts, recent alerts, and recent security logs. It also summarizes the configured detection rules. Data is refreshed from the API on a timer.

### 7.2 Live event review

The Live SOC Feed presents recent events with filtering by event type and searching by username, IP address, or event details. Selecting an event opens its stored fields, such as location, timestamp, user agent, response status, and endpoint. The page polls for updates and can pause or resume that polling.

### 7.3 Attack simulator

The Attack Simulator provides four synthetic actions:

1. **Brute force:** generates six failed-login events for the selected target from a demonstration IP.
2. **Impossible travel:** generates successful sign-ins for the selected account in London and Tokyo, 20 minutes apart.
3. **Privilege escalation:** generates repeated denied requests to privileged endpoints for the employee demo user.
4. **Benign traffic:** inserts routine sign-in and token-refresh events as baseline activity.

The simulator calls the same threat evaluation logic used by event processing. It is for local demonstration and testing only; it does not perform real attacks against external systems.

### 7.4 Incident response

Detections create incidents with an initial status of `OPEN`. Analysts can review incident details, assign an administrator or analyst (which moves an open incident to `INVESTIGATING`), update incident information, and record resolution notes. Supported statuses include `OPEN`, `INVESTIGATING`, `CONTAINED`, `RESOLVED`, and `CLOSED`.

The incident view also offers a temporary account-suspension action. It locks the target for a selected duration, revokes that user’s active sessions, records a security event, appends mitigation details, and changes the incident status to `CONTAINED`. Resolving an incident records its resolution notes, resolver, and time.

### 7.5 Identity and employee self-service

Authorized administrators can provision and update users. Administrators and analysts can review the user directory and perform supported lock/unlock actions. Employees can view their profile, directory, and personal activity, and submit an access request with a resource, justification, and requested duration. Access requests are recorded in the audit log and returned as pending security approval; this demonstration does not implement a full approval workflow.

## 8. API surface

The API is versioned under `/api/v1`:

| Route family | Main operations |
|---|---|
| `/auth` | Login, refresh access token, logout, current profile, list sessions, revoke session |
| `/users` | List, create, retrieve, update, lock/unlock accounts, change password |
| `/employees` | Profile, directory, personal activity, submit access request |
| `/security-events` | Search audit events, ingest an event, dashboard statistics, WebSocket feed |
| `/alerts` | List/filter alerts and acknowledge an alert |
| `/incidents` | List, retrieve, create, update, assign, contain, and resolve incidents |
| `/simulator` | Seed demo data, run attack scenarios, or generate benign traffic |

Interactive API documentation is available at `http://localhost:8000/docs` when the service is running.

## 9. Running the project

### Docker Compose (recommended)

Install Docker Desktop and start its engine. From the repository root, copy `.env.example` to `.env`. Replace every placeholder with private values: a PostgreSQL password, a JWT secret, and four distinct demo-account passwords of at least 12 characters. Use URL-safe characters for the PostgreSQL password because Compose embeds it in the database URL. Never commit or share `.env`.

```powershell
Copy-Item .env.example .env
docker compose up --build
```

Open the dashboard at `http://localhost:8081`, the API health check at `http://localhost:8000/health`, and API documentation at `http://localhost:8000/docs`. Demo usernames are `admin`, `analyst_jane`, `john_doe`, and `sarah_connor`; their passwords are the values configured in `.env`.

To run the backend test profile in its separate PostgreSQL database:

```powershell
docker compose --profile test run --build --rm tests
```

Press `Ctrl+C` to stop a foreground Compose run, or run `docker compose down` to stop services while retaining named database volumes. `docker compose down -v` deletes the application and test database volumes; use it only when their data can be discarded.

### Demonstration sequence

1. Sign in with a demo account configured in `.env`.
2. Open **Attack Simulator** and choose a synthetic scenario.
3. Review its events in the dashboard or **Live SOC Feed**.
4. Review the generated alert and open incident; assign an analyst or exercise containment and resolution controls.
5. Compare permissions by signing in with accounts for different roles.

## 10. Verification

The Docker Compose stack was built and run with PostgreSQL 16. The backend and database reported healthy, the dashboard returned HTTP 200, and the API health endpoint returned `healthy`.

The impossible-travel scenario was run against this Compose deployment. It generated the London and Tokyo events and one alert. Authenticated API checks confirmed both events, the impossible-travel alert, and an `OPEN` incident for `sarah_connor` were available to the dashboard.

The isolated Docker Compose backend test profile completed with **25 passing tests** and **87.47% statement coverage**, above the configured 80% minimum. The run took approximately 8 minutes 14 seconds in this environment. A frontend production build also completed successfully; `npm ci` reported two dependency advisories (one moderate and one high).

## 11. Security considerations and limitations

- The project is a coursework/demo system; it is not production-hardened and has no real identity-provider integration, external threat feeds, or real geolocation service.
- The simulator endpoints are demonstration controls and do not require authentication in the current API implementation. Do not expose this service to an untrusted network.
- Demo users and generated event attributes are synthetic. The demo passwords and JWT secret must be private and unique to the local environment.
- A previously shared screenshot exposed credentials, and older reachable Git commits contain former seeded demo passwords. The current local Compose setup uses fresh distinct passwords and a new JWT secret, but this does not remove older values from Git history or verify whether they were reused outside this checkout. Rotate any external account or service that may still use an exposed value.
- The application creates schema at startup rather than applying versioned migrations. The simulator’s seed action can update seeded account password hashes to match the currently configured environment values.
- Detection rules are simple configurable heuristics. They do not establish intent, distinguish every legitimate travel pattern, or replace analyst review.
- Test execution creates and drops tables in its dedicated test database. Do not configure the test database to point at data that must be retained.

## 12. Repository guide

- [README.md](./README.md) — quick-start, setup, and test commands.
- [CONTRIBUTING.md](./CONTRIBUTING.md) — contribution and AI-assistance disclosure.
- [SUBMISSION.md](./SUBMISSION.md) — concise submission and verification status.
