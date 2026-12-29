# SentinelScan

A web-based website vulnerability scanner built for the GLS University hackathon. Enter a URL, confirm you are authorised to test it, and get a report of findings mapped to the OWASP Top 10:2025.

## Features

- Nuclei scan using the `cve`, `exposure`, `misconfig` and `tech` template tags
- Technology detection, with NVD CVE lookup for supported products and versions
- CISA Known Exploited Vulnerabilities (KEV) flagging
- SPF, DMARC, DKIM and cookie flag checks
- Severity scoring and OWASP Top 10:2025 mapping
- Background scans with Celery and Redis
- Web report, with PDF and CycloneDX SBOM export endpoints
- Rejects localhost, private and reserved targets

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| API | FastAPI |
| Scan worker | Celery, Redis, Nuclei |
| Database | PostgreSQL |
| Reports | Jinja2, WeasyPrint |
| Deployment | Docker Compose |

## How it works

```mermaid
flowchart LR
    U[Browser] --> F[Next.js frontend]
    F --> A[FastAPI]
    A --> R[(Redis queue)]
    R --> W[Celery worker + Nuclei]
    W --> D[(PostgreSQL)]
    A --> D
```

## Getting started

You need Git, Docker and Docker Compose, on a 64-bit Intel or AMD machine.

```bash
git clone https://github.com/YOUR_USERNAME/SentinelScan.git
cd SentinelScan
cp .env.example .env
docker compose up --build -d
docker compose exec worker nuclei -update-templates
```

On some Linux systems, use `docker-compose` in place of `docker compose`, and add `sudo`.

Open http://localhost:3000. API documentation is at http://localhost:8000/docs.

A scan can take several minutes. Run the template update again whenever the worker container is recreated or restarted.

To stop:

```bash
docker compose down
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/scan` | Start a scan |
| GET | `/api/scan/{id}/status` | Check progress |
| GET | `/api/scan/{id}/report` | Get the report |
| GET | `/api/scan/{id}/report.pdf` | Download the PDF |
| GET | `/api/scan/{id}/sbom` | Download the SBOM |

## Current limitations

- Remediation guidance is not generated yet
- The scan and report endpoints have no authentication, so run it locally only
- Similar findings are not grouped

## Roadmap

- [ ] Remediation guidance for common findings
- [ ] Grouping of repeated findings
- [ ] API authentication and rate limiting
- [ ] SOAR playbook integration

## Legal

Scan only systems you own or have written permission to test.
