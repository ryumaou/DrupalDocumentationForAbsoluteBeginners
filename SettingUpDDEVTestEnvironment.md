# Set up a local Drupal site with DDEV on Windows

DDEV runs Drupal, PHP, and a database on your computer so you can practice before changing a live site. These steps use Ubuntu in Windows Subsystem for Linux (WSL 2) with Docker Desktop.

## 1. Prepare Windows

Open PowerShell as administrator and install WSL with Ubuntu. Restart Windows if prompted, then open Ubuntu and finish creating your Linux user.

```powershell
wsl --install -d Ubuntu
```

Back in PowerShell, run `wsl --list --verbose`. Ubuntu should show version `2`.

Install Docker Desktop using its WSL 2 backend. In Docker Desktop, enable Ubuntu under **Settings > Resources > WSL Integration**. Keep Docker Desktop running and follow DDEV’s Windows instructions for installing DDEV in Ubuntu. [DDEV installation](https://docs.ddev.com/en/stable/users/install/ddev-installation/)

## 2. Create a Drupal project

Run the remaining commands in **Ubuntu**. Keep the project under your Linux home directory for better filesystem performance.

```bash
docker info
ddev version
cd ~
mkdir drupal-test
cd drupal-test
ddev config --project-type=drupal11 --docroot=web
ddev start
ddev composer create-project 'drupal/recommended-project:^11'
ddev composer require 'drush/drush:^13'
```

Composer downloads Drupal and its dependencies. DDEV serves the project's `web` folder, and Drush gives you commands for installing and managing the site. [DDEV Drupal quickstart](https://docs.ddev.com/en/stable/users/quickstart/#drupal)

## 3. Run the Drupal installer

```bash
ddev drush site:install standard --site-name='Drupal Test'
ddev drush status
ddev launch
```

Confirm the installation prompt for **this new local site**. Save the generated administrator credentials if Drush prints them. You can also run `ddev drush user:login` for a one-time login link. Treat that link like a password.

The homepage should load in your browser. Run `ddev describe` to see the site URL again.

## Stop, restart, or troubleshoot

- Run `ddev stop` when you are done. Return to `~/drupal-test` and run `ddev start` to continue. Stopping preserves the local database.
- If Docker is unreachable, check that Docker Desktop is running and its Ubuntu integration is enabled.
- If Composer reports a PHP mismatch, run `ddev php --version`. Check the [Drupal PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements), then set a compatible version with `ddev config --php-version=8.4` and run `ddev restart`. Use `ddev composer` so Composer sees the project’s PHP version.
