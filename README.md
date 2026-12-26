# Atithi — Property and Transport Listing Platform

A legacy PHP administration panel and HTTP API for managing property and transport listings, categories, cities, users and app settings. The repository contains the web administration and API source; it does not include a standalone mobile client.

## Features represented in the source

- Administrator sign-in and session-based administration.
- Add, edit and manage property and transport listings, categories and cities.
- User management, profile and application settings.
- Listing images, ratings, searches, location/distance and price filters.
- API operations for listing discovery and maintenance; external push-notification and Firebase integration code is present.

These describe the source, not a guarantee that every feature runs with modern services.

## Technology

- PHP (procedural, without a framework; MySQLi database access)
- MySQL-compatible database
- HTML, CSS, JavaScript, Bootstrap, jQuery and bundled UI assets
- PHP GD/image handling and cURL for relevant image and network operations

## Repository structure

| Path | Purpose |
| --- | --- |
| `index.php`, `login.php`, `home.php` | Administration entry point, login and dashboard |
| `controller/` | Administrative request handlers |
| `includes/` | Shared helpers, settings and session-related code |
| `api.php` | HTTP API dispatcher |
| `asset/`, `images/` | Bundled frontend assets and images |
| `language/` | UI language definitions |

## Local setup (legacy source; not a turnkey install)

**Do not run this project against a live client database or external service.** The historical source requires environment-specific configuration and a compatible database schema. A sanitized schema/migration set was not verified in this checkout, so a complete functional installation cannot be reproduced from it alone.

1. Clone into a disposable development directory.

   ```bash
   git clone https://github.com/abhaysingh7295/Atithi.git
   cd Atithi
   ```

2. Select a compatible PHP runtime with MySQLi, GD and cURL enabled, and a local MySQL-compatible database. There is no root dependency manifest specifying a supported PHP version; modern PHP compatibility must be tested. Use an isolated environment for any older runtime.
3. Obtain a sanitized database schema and synthetic fixture data from the maintainer. Create a new local database and a least-privilege database user; do not import client records.
4. In a private local working copy, replace environment-specific database settings and base URL with local development values. Disable or mock all external notification, Firebase and other network integrations before execution.
5. After reviewing the code, configuration and legacy tools for security and resolving the schema dependency, start a local-only PHP server.

   ```bash
   php -S 127.0.0.1:8080
   ```

6. Open `http://127.0.0.1:8080/`. Use a locally created test administrator account. No shared/default credentials are provided.

## Smoke-test checklist (once setup is complete)

- Verify that invalid credentials are rejected and valid local test credentials open the administration panel.
- Add and edit synthetic categories, cities and listings.
- Verify search/filter behaviour using synthetic data and validate image handling.
- Confirm authenticated API requests are authorized and all external calls are disabled or mocked.
- Check the PHP logs and database connection without exposing sensitive information.

## Project status and deployment

This is a historical codebase. This documentation was derived from the repository structure and source, not a completed local installation. No runtime, integration or security tests were executed. Before any deployment, review authentication, authorization, SQL queries, file uploads, external integrations, dependency maintenance and configuration/data handling; upgrade to supported dependencies and remove development-only tools. Keep secrets and real data outside version control.

