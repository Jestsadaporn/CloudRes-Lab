# CloudRes Lab

**Cloud Infrastructure & Resilience Engineering Lab** is a hands-on project for learning to deploy, monitor, troubleshoot, and recover a containerized application on Microsoft Azure. Work starts locally so the application can be understood and tested before cloud resources are introduced.

The business scenario is a small company that needs an accessible service, secure infrastructure, useful alerts, and a documented recovery process within a controlled budget.

The lab runs **FixFlow**, a fictional computer repair shop with a Thai single-page website and a Node.js health endpoint. The repository includes the application, its Docker image definition, the local Nginx and Uptime Kuma stack, and the Azure public HTTPS configuration.

## Project status (December 27, 2026)

CloudRes Lab reached **Step 12**. The owner reports completing **Steps 01–08 and 10–12**. **Step 09, Terraform and cloud-init, was skipped in this lab and will be developed in the next project.** The public deployment uses a manually configured Linux VM on Microsoft Azure. [Latest Notion status and project diary](https://app.notion.com/p/438ecdb194c080a585f9c755be1cf08f)

| Step | Focus | Status and evidence |
| --- | --- | --- |
| 01 | Requirements and architecture | Complete. Defined the lab scope, request flow, and acceptance criteria. |
| 02 | Run the demo app locally | Complete. FixFlow, its health endpoint, and HTTP integration tests are in the repo. |
| 03 | Containerize the app | Complete. The Dockerfile builds the FixFlow image. |
| 04 | Nginx and Docker Compose | Complete. The local stack routes traffic through Nginx to FixFlow. |
| 05 | Local monitoring and alerting | Complete. Uptime Kuma monitored the app through Nginx and sent Telegram Down/Up notifications. |
| 06 | Incident and recovery | Complete by owner report. The local app-stop drill produced an HTTP 502, a Down alert, and recovery. The recorded timeline leaves the timing targets and two consecutive healthy checks unverified. |
| 07 | Azure readiness and cost | Complete by owner report. An Azure VM was provisioned and used. Final billing scope, actual costs against the THB 500 target, and budget alerts lack verification. |
| 08 | Azure public deployment | Complete by owner report. Public HTTPS, HTTP redirect, CSS, and `/fixflow/health` passed reported checks. The owner reported recovery after a VM stop/start, and Certbot renewal was exercised in a dry run. Final NSG evidence and live endpoint availability remain unverified. |
| 09 | Terraform and cloud-init | **Skipped and deferred to the next project.** |
| 10 | Azure monitoring and alerting | Complete by owner report. Email evidence shows the VM Availability metric alert fired and resolved, and the Resource Health alert fired. The end-to-end CPU alert result remains unverified. |
| 11 | Maintenance, backup, and restore | Complete by owner report. The Kuma volume was backed up and reportedly copied off the VM. The [operations runbook](docs/runnbook.md) is in the repo. A successful configuration backup after a permissions error and a restore with data validation remain unverified. |
| 12 | Failure exercise, portfolio, and cleanup | Complete by owner report. Detailed results for the final failure exercise and Azure resource cleanup remain unverified. |

The table reflects the latest Notion update and files in the repository. Azure results are based on project records and owner reports. The live VM was outside the scope of this README update. The [original roadmap summary](docs/roadmap-summary.md) and [work and learning log](docs/work-log.md) document earlier stages. Zabbix remains an optional monitoring extension in the [Zabbix plan](https://app.notion.com/p/43eecdb194c081b6a130d2b66e4dde52).

## Current architecture and capabilities

The application can run directly on the host:

```text
Browser or curl -> HTTP -> Node.js application (0.0.0.0:PORT)
                          |-- GET /           HTML demo page
                          |-- GET /styles.css Local stylesheet
                          `-- GET /health     JSON application liveness
```

- Responsive Thai **FixFlow** website with service information, section navigation, and keyboard-accessible FAQ disclosure controls.
- External contact button links to `https://example.com/` and is clearly labeled as a demonstration. It does not send a message, accept a repair booking, or contact a real shop.
- `GET /health` returns HTTP `200`, `Content-Type: application/json`, and `{"status":"ok"}`.
- Binds to `0.0.0.0`; `PORT` defaults to `3000` and can be overridden.
- Uses only Node.js built-in modules, with no runtime or test dependencies, external fonts, or third-party assets.
- Supports `HEAD` for the documented routes; unknown routes return `404` and unsupported methods on known routes return `405`.

The shop, services, and website copy are fictional sample content. `/health` confirms only that this application can respond to an HTTP request. It does **not** verify shop opening hours, the external contact link, the VM, network, reverse proxy, security controls, other services, or the health of the entire infrastructure. It does not collect metrics or send alerts.

## Run locally

Prerequisites: Node.js **22 or newer** and npm. A browser and `curl` are useful for manual checks. Docker, Terraform, and Azure CLI are not needed for this step.

```bash
node --version
npm --version
npm start
```

There is no dependency installation or build step. Open <http://localhost:3000>. Stop the application with `Ctrl+C`.

Choose another port on Linux:

```bash
PORT=8080 npm start
```

Then open <http://localhost:8080>. `PORT` accepts whole numbers from `0` to `65535`; `0` lets the operating system select a free port, which is printed at startup and used by the integration tests. Invalid values cause startup to fail with an explanatory message. If a port is already occupied, stop the conflicting process or choose another port.

Binding to `0.0.0.0` supports container use and allows access through the machine's network interfaces where firewall rules permit. Use `localhost` in the local browser.

## Run the local Compose stack

With Docker Engine and the Compose plugin available, from the repository root run:

```bash
docker compose up -d --build
docker compose ps
curl -i http://127.0.0.1:8080/health
```

Open the website at <http://127.0.0.1:8080/> and Uptime Kuma at <http://127.0.0.1:3002/>. The local request path is browser → Nginx → app; a Kuma monitor can probe `http://nginx/health` on the Compose network. Configure the monitor and notification channel in Kuma before expecting alerts. The app has no published host port; Nginx and Kuma bind to loopback. Kuma data uses the `kuma-data` named volume.

Stop the stack with `docker compose down` to keep the named volume.

## Azure deployment

The public deployment uses [compose.public.yaml](compose.public.yaml) with the base Compose file and [nginx/public.conf](nginx/public.conf). Nginx redirects HTTP to HTTPS and proxies `/fixflow/` and `/fixflow/health` to the app. The override mounts the VM's Let's Encrypt certificate and ACME challenge directories. Uptime Kuma remains bound to loopback.

This is a single-VM lab. The bundled Kuma instance shares the VM's failure domain, and Azure Monitor handled the documented VM availability alerts. See the [operations runbook](docs/runnbook.md) for service checks and backup and recovery procedures.

## Application handoff

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | HTTP listening port; whole number from `0` to `65535` |

No other application environment variables or secrets are required. There is no database, login, booking backend, or persistent application data.

Startup URLs are printed to standard output. Invalid configuration, listener failures, and unexpected request errors are printed to standard error. View these messages in the terminal running `npm start`; stop with `Ctrl+C`. The application does not write log files or log every request. The owner can connect process logs to their chosen infrastructure tooling later.

Website content and the example contact destination are in `public/index.html`; styling and the decorative laptop illustration are local CSS in `public/styles.css`. To use a real contact destination later, replace the `https://example.com/` URL and update its sample label, accessible new-tab description, and explanatory note together. The current example does not require a real contact channel.

The assistant's original delivery covered the demo application, its documentation, and application verification. The owner carries out infrastructure, operations, and cloud work as part of the lab.

## Test locally

With the application running on the default port:

```bash
curl -i http://localhost:3000/
curl -i http://localhost:3000/health
```

Expected: the page returns `200` and HTML with a title beginning `FixFlow`; `/health` returns `200` and `{"status":"ok"}`. An unknown path such as `/not-found` returns `404`. Substitute your chosen port when needed.

Run the automated HTTP integration tests separately:

```bash
npm test
```

The tests launch temporary application processes on operating-system-assigned ports and stop them afterward. They check the FixFlow page and stylesheet, JSON liveness, method and route handling, binding to all IPv4 interfaces, and invalid configuration. For a visual check, open the page at desktop and mobile widths, navigate the section links, expand the FAQs, and use Tab/Enter to check keyboard focus and operation. The example contact button opens an external placeholder in a new tab; it is not a working shop contact.

## Repository structure

```text
.
|-- .gitignore            Local files and secrets excluded from Git
|-- README.md             Overview, usage, and learning roadmap
|-- package.json          Start and test commands; no dependencies
|-- Dockerfile            Application image
|-- compose.yaml          Local app, Nginx, and Uptime Kuma stack
|-- compose.public.yaml   Azure public deployment override
|-- nginx/
|   |-- default.conf      Local reverse proxy configuration
|   `-- public.conf       Public TLS and FixFlow reverse proxy configuration
|-- docs/
|   |-- roadmap-summary.md Thai summary of the original roadmap and app scope
|   |-- runnbook.md         Azure operations runbook
|   `-- work-log.md         Learning log and evidence through December 21
|-- public/
|   |-- index.html        Thai FixFlow demo website
|   `-- styles.css        Responsive styling
|-- src/
|   |-- route/
|   |   `-- index.js              URL routing, methods, and successful responses
|   |-- server/
|   |   |-- index.js              Entry point, PORT validation, and listening
|   |   `-- app.js                HTTP server and request flow composition
|   |-- repo/
|   |   `-- assets.js             Reads and stores the allowed local assets
|   |-- middleware/
|   |   `-- response-headers.js   Shared cache and security headers
|   `-- error/
|       |-- http-error.js         Expected HTTP error type
|       `-- handle-error.js       Central error responses and unexpected error logging
`-- tests/
    `-- server.test.js    HTTP integration tests
```

Request flow: `server/app.js` applies the response-header middleware, calls the router, and forwards thrown errors to the error handler. Routes use the asset repository for the page and stylesheet; `/health` generates its JSON directly. The repository handles local file access only; no database is required. Unexpected request errors return a generic `500` response while details are logged to the terminal.

No passwords, access tokens, or cloud credentials are required. Keep future secrets out of Git; ignore rules are a convenience, not a substitute for reviewing changes before committing.

## Project references

- [12-step roadmap — Local to Azure](https://app.notion.com/p/436ecdb194c08145817bd6308ad9bd9e)
- [Step 1 — Infrastructure Design and Requirements](https://app.notion.com/p/420ecdb194c08100be95fea5e4a3b0b0)
- [Project context and Azure decision](https://app.notion.com/p/41decdb194c081d89cd7f40dcc89ff73)
