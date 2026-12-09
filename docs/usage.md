Usage
===

The usage section is a set of workflows. See `task help` for details about the project commands.

## Docker

Run Nextcloud with Docker container.

**Start and initialize Nextcloud with Docker**

Run docker compose.

```bash
task start
```

**Remove Nextcloud**

Remove the containers and the volumes.

```bash
task remove
```

## Commands

### Nextcloud

Run an `occ` command as the web server user inside the container.

```bash
task occ status
task occ app:list
```

Show the Nextcloud `config.php`.

```bash
task show-config
```

Copy `config.php` from the container into the project folder and back.

```bash
task copy-config-from-container
task copy-config-to-container
```

`copy-config-to-container` expects a `config.php` file in the project folder and restores the ownership of the file after copying.

### Database

Switch Nextcloud from MariaDB to Postgres by importing the database with [pgloader](https://pgloader.io/).

```bash
task install-pgloader
task run-pgload
```

`task install-pgloader` installs pgloader with `yay`. `run-pgload` imports the MariaDB database `nextcloud` into the Postgres database `nextcloud`, using the `POSTGRES_PASSWORD` from `.env`.

Install the Mint System MySQL or Postgres helper scripts.

```bash
task install-mysql-scripts
task install-postgres-scripts
```

### Documentation

Build the Zensical documentation site.

```bash
task init-zensical-docs
task prepare-docs
task build-zensical-docs
task serve-zensical-docs
```

`task prepare-docs` links the README and the logo into `docs` and must run before a build.

