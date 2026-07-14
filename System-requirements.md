# System requirements

This page describes the recommended software, hardware and infrastructure requirements for running SinergiaCRM.

> **Recommended environment**
>
> SinergiaCRM is primarily developed and tested on Debian-based Linux distributions with Apache and MariaDB. Other Linux distributions and web servers may also be used if they meet the requirements described below.

---

# Compatibility Matrix

| Component | Recommended Version |
|-----------|---------------------|
| Operating System | Debian 12 or newer |
| Web Server | Apache 2.4+ or Nginx |
| PHP | 8.4 |
| Database | MariaDB 10.11.15 |
| Cron | Every hour |
| HTTPS | Recommended for production |

---

# Operating system

The recommended operating system is:

- Debian 12 (or newer)

Other modern Linux distributions should also work, provided they support the required versions of PHP, the web server and the database.

---

# Web Server

Supported web servers:

- Apache 2.4 or newer
- Nginx

---

# PHP

Required version:

- PHP 8.4

## Required PHP extensions

The following PHP extensions must be enabled:

- bcmath
- ctype
- curl
- dom
- gd
- iconv
- intl
- json
- mbstring
- mysqli
- openssl
- pcre
- session
- simplexml
- soap
- tokenizer
- xml
- zip
- zlib

---

# Database

Supported database engines:

- MariaDB
- MySQL

**Recommended version:**

- MariaDB 10.11.15

UTF-8 (`utf8mb4`) support is strongly recommended.

---

# Hardware

Hardware requirements depend on the number of users, enabled modules, scheduled jobs and external integrations.

## Small deployments

Suitable for development, testing, demonstrations or organizations with a small number of users.

- 2 CPU cores
- 4 GB RAM
- 20 GB SSD storage

## Medium deployments

Recommended for most production environments.

- 4 CPU cores
- 8 GB RAM
- 50 GB SSD storage

## Large deployments

For large organizations or installations with many concurrent users, email processing, scheduled jobs and external integrations, allocate additional CPU, memory and storage according to the expected workload.

---

# Cron service

A cron service is required in production environments.

Scheduled tasks should be executed, at least, every hour.

The recommended method is running:

```bash
php /path/to/sinergiacrm/cron.php
```

If PHP CLI is not available, scheduled tasks can also be executed by periodically requesting:

```
https://<SITE_URL>/SticCron.php
```

See the **Cron Jobs** guide for configuration examples.

---

# Docker

SinergiaCRM can be deployed using Docker containers.

A typical deployment includes:

- Apache or Nginx
- PHP 8.4
- MariaDB or MySQL
- Persistent storage for application files
- Persistent storage for the database

Although the project does not currently provide official Docker images or Docker Compose configurations, SinergiaCRM is compatible with containerized deployments.

---

# Browser compatibility

The latest stable versions of the following browsers are recommended:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

JavaScript and cookies must be enabled.

---

# Network requirements

For production environments, the following are recommended:

- HTTPS with a valid TLS certificate.
- SMTP server for outbound email.
- IMAP access if inbound email processing is required.
- Internet connectivity for integrations with external services.

---

# File permissions

The application files must be owned by the web server user and group.

Typical values on Debian-based systems are:

- User: `www-data`
- Group: `www-data`

Read and write permissions are required for the directories used by SinergiaCRM to store uploaded files, logs, cache and generated content.

---

# Recommended production environment

A typical production deployment consists of:

- Debian 12
- Apache 2.4
- PHP 8.4
- MariaDB 10.11.15
- 4 CPU cores
- 8 GB RAM
- 50 GB SSD storage
- HTTPS enabled
- Cron running at least every hour