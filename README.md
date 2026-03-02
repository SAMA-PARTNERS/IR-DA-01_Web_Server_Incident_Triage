# IR-DA-01 Web Server Incident Triage (ORYXYBER) — v1.4

This package contains **one sandbox (lab)** + **one linear training definition**.

## Deployment (platform v2025.11+)
### 1) Publish the sandbox as a Git repository
Your platform imports sandbox definitions **from Git**, so you must:
1. Create a Git repo (internal GitLab/Gitea/GitHub) and push the folder content (the same structure as this ZIP).
2. In the platform UI: **Sandboxes → Definition → Create**
   - **Git URL**: repository URL (HTTPS/SSH)
   - **Revision**: `main` (or the commit SHA / tag)

> Tip: keep repo names short to avoid Windows path issues when working locally.

### 2) Import the training definition (JSON upload)
In the platform UI: **Trainings → Definition → Linear → Upload** and select `training.json`.

### 3) Run
Create a **training instance**, attach the sandbox definition, start the run.

## Credentials
- `user` / `Password123` (sudo enabled)

## Evidence (what trainees will analyze)
### web01 (Ubuntu)
- NGINX access log: `/var/log/nginx/access.log`
- NGINX error log: `/var/log/nginx/error.log`

These logs are **seeded during provisioning** and intentionally made **multi‑MB** so trainees can practice:
- fast filtering (`grep`, `awk`, `cut`, `sort`, `uniq`)
- identifying suspicious sources/paths and pivoting on time windows
- correlating access + error log behavior

Quick validation:
```bash
sudo ls -lh /var/log/nginx/access.log /var/log/nginx/error.log
sudo tail -n 5 /var/log/nginx/access.log
```

### analyst (Debian/Ubuntu)
- PCAP for Wireshark: `/home/user/case/ir-da-01_traffic.pcap`

## Notes for instructors
See `artifacts/instructor_notes.md`.
