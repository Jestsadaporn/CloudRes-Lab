# CloudRes Lab

**Cloud Infrastructure & Resilience Engineering Lab** is a hands-on project for learning to deploy, monitor, troubleshoot, and recover a containerized application on Microsoft Azure. Work starts locally so the application can be understood and tested before cloud resources are introduced.

The business scenario is a small company that needs an accessible service, secure infrastructure, useful alerts, and a documented recovery process within a controlled budget.

**Current scope:** this repository includes the FixFlow application, a Dockerfile, and a local Compose stack with Nginx and Uptime Kuma. The owner also reports a working public Azure VM deployment; its public configuration is not present in this checkout. Infrastructure automation and further operational work remain planned.

The application is **FixFlow**, a fictional computer repair shop from the Notion Step 1 scenario. Its Thai single-page website presents repair, system setup, and hardware upgrade services, the service process, FAQs, and an example external contact link. It extends the original demo using the same Node.js server and HTTP endpoints.

Read the Thai [Roadmap and Demo App scope summary](docs/roadmap-summary.md) for the original 12-step plan and application handoff. For current status, use the dated update below and its Notion sources; older summaries may describe earlier stages.

Read the Thai [work and learning log](docs/work-log.md) for recorded progress, evidence, and follow-up work through December 21, 2026, starting from the Notion page “สรุปงาน step 1”.

## Current status (December 22, 2026)

The [Notion operational readiness update](https://app.notion.com/p/438ecdb194c080a585f9c755be1cf08f) describes a functional lab MVP when the Azure VM and services are running. This assessment is based on screenshots and the owner's reports, not live verification for this README.

- Local Docker, Nginx, and Uptime Kuma were exercised. An app-stop incident produced Down/Up notifications and service recovery; the agreed detection and recovery targets still need complete timestamps and two consecutive healthy monitor checks.
- The owner reports that the public FixFlow site, HTTPS, HTTP redirect, CSS, and `/fixflow/health` work on Azure. Certificate renewal was simulated with a successful dry run, and service recovery after a VM stop/start was reported. A dry run is not an actual certificate renewal.
- Final evidence remains to be collected, including NSG rules and Azure monitoring and recovery results. Billing scope, the regional cost estimate, and budget alerts remain open. A monitor on the same VM cannot independently detect that VM's failure; backup/restore and high availability are not established.
- Step 09 (Terraform and cloud-init) is next; inspect existing resources and the plan before import or apply. Azure monitoring and alerting (Step 10), maintenance and backup/restore (Step 11), and failure exercise, portfolio, and cleanup (Step 12) remain ahead. Zabbix is a separate future option.

The Azure lab uses one Linux VM. The configuration recorded in Notion includes Southeast Asia, Ubuntu Server 24.04 LTS and Standard B2ls_v2; these are recorded choices, not a live inventory. Public traffic reaches Nginx over HTTPS and is forwarded to the app. The intended public paths are `/fixflow/` and `/fixflow/health`; HTTP redirects to HTTPS. SSH access is intended to use a key and a restricted administrator IP, subject to verification of the final NSG rules. The public override and certificate configuration need to be brought back into version control after review for secrets.

For the local incident exercise, the agreed targets are detection within 90 seconds, notification within 120 seconds of the incident, and recovery within 5 minutes of starting recovery, followed by two healthy monitoring cycles. The recorded Down-to-Up interval alone does not establish whether those targets were met. The cost target recorded in the project is 500 THB; the actual costs, billing scope, and alerts still need confirmation.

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

Stop the stack with `docker compose down`; this keeps the named volume. The local Compose file does not contain the Azure public TLS configuration. The owner reports a separate public override on the VM, which is not in this checkout.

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
|-- nginx/default.conf    Local reverse proxy configuration
|-- docs/
|   |-- roadmap-summary.md Thai summary of the original roadmap and app scope
|   `-- work-log.md        Learning log and evidence through December 21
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

## Roadmap and learning objectives

The 12-step [Notion roadmap](https://app.notion.com/p/436ecdb194c08145817bd6308ad9bd9e) covers requirements and local application work, containers and proxy, monitoring and incident recovery, Azure readiness and public deployment, followed by infrastructure automation and operations. The current status and outstanding evidence are summarized above.

| Step | Focus | Status from Notion, December 22 |
| --- | --- | --- |
| 01 | Requirements and architecture | Scope and request flow established |
| 02 | Run the demo app locally | Owner reported completion |
| 03 | Containerize the app | Owner reported completion; Dockerfile is in this checkout |
| 04 | Nginx and Docker Compose | Owner reported completion; local configuration is in this checkout |
| 05 | Local monitoring and alerting | Local Kuma and Down/Up notification exercised |
| 06 | Incident and recovery | Recovery observed; timing targets and two healthy cycles remain to be verified |
| 07 | Azure readiness and cost | VM used; billing, budget alerts, and regional cost estimate remain open |
| 08 | Azure public deployment | Main checks reported successful; final security and portfolio evidence remains open |
| 09 | Terraform and cloud-init | Next: study and inspect existing resources before import or apply |
| 10 | Azure monitoring and alerting | Planned |
| 11 | Maintenance, backup, and restore | Planned; restore not yet tested |
| 12 | Failure exercise, portfolio, and cleanup | Planned |

The learning focus is Linux administration, network request flow, least-privilege access, reproducible infrastructure, observability, maintenance, incident investigation, and recovery. Tool choices should follow requirements and cost limits.

## Future portfolio evidence

As each stage is completed, add actual architecture and network diagrams, deployment instructions with validation output, security decisions, monitoring screenshots, tested alert evidence, and cost/cleanup records. Incident reports should include the trigger, timeline, investigation, root cause, recovery verification, and follow-up actions. Report availability and recovery measurements only after collecting evidence; redact credentials, account identifiers, and personal data from screenshots and logs.

## Planning sources and scope

- [Project Context](https://app.notion.com/p/41decdb194c081d89cd7f40dcc89ff73)
- [Step 1 — Infrastructure Design and Requirements](https://app.notion.com/p/420ecdb194c08100be95fea5e4a3b0b0)
- [12-step Roadmap — Local to Azure](https://app.notion.com/p/436ecdb194c08145817bd6308ad9bd9e)
- [Operational readiness and project diary](https://app.notion.com/p/438ecdb194c080a585f9c755be1cf08f)
- [Zabbix — Infrastructure Monitoring](https://app.notion.com/p/43eecdb194c081b6a130d2b66e4dde52)

The November 22, 2026 project decision selects Azure; older AWS sections are historical. The operational readiness update dated December 22 is the source for the status above; reported Azure results are separate from the files available in this checkout.
