## djangoproject-init

An opinionated Django project initializer, command gateway, and AI-ready workspace generator.

Built for developers who prefer:
- clear boundaries between application code and infrastructure
- predictable, reproducible environments
- auditable command execution
- AI coding agents that follow your architecture out of the box

### TLDR; What this is

- `djangoproject-init` bootstraps a Django 6.x project with a fixed, infrastructure-aware directory layout, pre-configured `django-hosts`, `python-decouple`, Docker templates, and AI agent `.rules`.
- `manage` acts as a unified command gateway — wrapping Django `manage.py`, `pip`, and `git` with consistent execution context and audit logging.
- `backup2gdrive` automates encrypted PostgreSQL dumps (`.7z`) and incremental `/uploads` sync to Google Drive via `rclone`.
- `pg-execute` provides a clean CLI wrapper for PostgreSQL schema/data dumps, restores, and routine execution.

### TLDR; What this is not

- not a framework
- not a replacement for Django’s native tools
- not a “one size fits all” solution

---

## Background

This project started as a personal attempt to reduce cognitive load when working with Django.

After years of rebuilding the same project structure, configuring subdomain routing, rethinking virtual environments, and debugging environment-related issues, a simple idea emerged:

> The project structure should teach itself — to both humans and AI assistants.

This project is intentionally opinionated. If the opinions match yours, it will save you hours on every new project.

---

## Quick Start

### 1. Install `djangoproject-init`
```bash
mkdir -p ~/.local/bin
curl -fsSL https://githubusercontent.com -o ~/.local/bin/djangoproject-init
chmod +x ~/.local/bin/djangoproject-init
```
*(Ensure `~/.local/bin` is included in your `$PATH`).*

### 2. Bootstrap a New Project
```bash
djangoproject-init myproject
# Or specify a Django minor version:
djangoproject-init myproject --version=6.0
# Preview commands without executing:
djangoproject-init myproject --dry-run
```

---

## Directory Architecture

```text
myproject/
├── 1nfra/                  # Infrastructure concerns (first-class citizens)
│   ├── backup/             # db.conf.example & backup documentation
│   ├── certs/              # Local/production TLS certificates
│   ├── env/                # Environment templates
│   ├── logs/               # Audit logs (bash_history.log) & backup logs
│   └── nginx-example.local.conf
├── concepts/               # Architecture notes, specs, and design drafts
├── src/                    # Application code boundary
│   ├── workspace/          # Django project config (settings.py, hosts.py, urls.py)
│   ├── manage.py
│   ├── pyproject.toml      # Black & isort configuration
│   ├── pyrightconfig.json  # Basedpyright / Pyright configuration
│   └── .flake8
├── theming/                # Frontend assets separated from app logic
│   ├── static/
│   ├── static.collect/
│   └── template-overrides/
├── uploads/                # User-uploaded media root
├── utils/                  # Bundled CLI utilities (manage, backup2gdrive, pg-execute)
├── Dockerfile
├── docker-compose.yml
└── .rules                  # Opinionated instructions for Zed / AI coding agents
```

---

## Core Components

### `djangoproject-init`
Beyond creating directories and a local `.venv`, it automatically wires up:
- **Opinionated `settings.py` & `hosts.py`:** Pre-configured with `python-decouple`, PostgreSQL defaults, `django-hosts` (`HostsRequestMiddleware` & `HostsResponseMiddleware`), `Asia/Jakarta` timezone, and `theming/` + `uploads/` path bindings.
- **Linter & Formatter Configs:** Ready-to-use `black` (88 chars), `isort`, `flake8`, and `pyrightconfig.json` (`basedpyright` compatible).
- **AI Agent `.rules`:** Generates a root `.rules` file (Zed / ACP compatible) so AI coding assistants strictly respect `src/` boundaries, `django-hosts` conventions, and the `manage` command wrapper.

### `manage`
A command gateway inspired by Laravel’s Artisan, built for Django workflows:
- Executes Django commands directly inside `src/` regardless of your current working directory.
- Wraps `pip` and `git` within the project scope.
- Logs every executed command with timestamps and exit status to `1nfra/logs/bash_history.log`.

Run `manage toc` inside any initialized project to see all available commands.

### `pg-execute` and `backup2gdrive`
Database and media backup utilities located in `utils/`. Read `1nfra/backup/README.md` inside a generated project for step-by-step setup with `rclone` and `7z`.

---

**eRQee** (q@serverq.org)
