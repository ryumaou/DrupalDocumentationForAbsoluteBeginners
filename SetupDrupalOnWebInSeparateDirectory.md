# Add Drupal at a URL such as /drupal/

Use this layout when an existing site stays at `https://example.com/` and Drupal lives at `https://example.com/drupal/`. If Drupal will serve the whole domain, follow the [domain-root guide](HidingDrupalSubdirectory.md).

## 1. Check your hosting

You need shell access, compatible PHP and database versions, and HTTPS. Composer can be installed in your hosting account in the next step. Ask your host whether it can map the public URL path `/drupal/` to the `web/` directory of a Drupal project stored outside the existing site's public files. On Apache, ask for an `Alias` for `/drupal/` and a matching `<Directory>` configuration that allows Drupal’s `.htaccess` rules. For Nginx, ask the administrator to configure Drupal routing, PHP handling, and access controls for that URL prefix.

If the host cannot provide a path mapping, ask whether a subdomain can use Drupal’s `web/` directory as its document root. See the [version requirements](README.md#versions-covered) and [Drupal web server requirements](https://www.drupal.org/docs/getting-started/system-requirements/web-server-requirements). [Apache Alias directive](https://httpd.apache.org/docs/2.4/mod/mod_alias.html#alias)

## 2. Install Composer if your host does not provide it

Run these commands on the hosting server over SSH or in your hosting panel’s terminal.

```bash
php --version
composer --version
```

If Composer reports a version that meets the [Drupal requirements](README.md#versions-covered), continue to the next step. If the command is missing, you can install Composer in your own account without administrator access. If `php` reports an older version than your Drupal release needs, ask your host for the command or full path to a compatible PHP executable. Use that executable in place of `php` throughout these steps.

Create a directory for Composer outside your public web directory and switch to it.

```bash
mkdir -p "$HOME/.local/bin"
cd "$HOME/.local/bin"
```

Run these two commands to download the installer and verify its SHA-384 checksum.

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'c8c37e2f8c0204c6b378c28a7894181507c6fd0d4b2d84eea3afa2c0d53b5da2443a7b202cc6134ae01e73d1a32b93a4') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
```

Continue only if the verification prints `Installer verified`. Composer changes the checksum when it updates the installer. If verification fails, get the current commands and retry. [Official Composer download page](https://getcomposer.org/download/)

Install the verified file and remove the installer after a successful install.

```bash
php composer-setup.php --install-dir="$HOME/.local/bin" --filename=composer && rm composer-setup.php
php "$HOME/.local/bin/composer" --version
```

To use the shorter `composer` command in this session, add the directory to your shell’s search path and check the result. Repeat the export after reconnecting, or add it to the startup file for your shell.

```bash
export PATH="$HOME/.local/bin:$PATH"
composer --version
```

If you need a host-specific PHP executable, use it with the full Composer path for the rest of the guide. For example, replace `composer create-project …` with `/path/to/php "$HOME/.local/bin/composer" create-project …` and keep the original arguments.

If your plan offers no shell access or blocks the installer’s outgoing HTTPS connection, ask your hosting provider which deployment methods it supports. [Composer installation documentation](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-macos)

## 3. Download Drupal outside the public directory

This example assumes `~/public_html` serves the existing site. Run these commands on the server. Replace the project location if your host uses a different layout.

```bash
cd ~
composer create-project 'drupal/recommended-project:^11' drupal
cd drupal
```

The project root is `~/drupal`, which contains `composer.json` and `vendor/`. Ask your host to map public requests for `/drupal/` to the absolute path of `~/drupal/web`. The site at `/` continues to use its existing document root. [Drupal Composer project templates](https://www.drupal.org/docs/develop/using-composer/starting-a-site-using-drupal-composer-project-templates)

## 4. Run the web installer

1. In your hosting panel, create a database and a database user. Give that user access to the new database only. Record the database name, username, password, and host.
2. Open `https://example.com/drupal/`. Choose your language and the **Standard** installation profile.
3. Enter the database credentials, then create the site’s administrator account. If the installer reports a permissions problem, use the file ownership and permissions recommended by your host.
4. Set the allowed hostnames in `web/sites/default/settings.php` using the [trusted host example](HidingDrupalSubdirectory.md#configure-trusted-hosts). Use hostnames without the URL path.

## 5. Check the site

Open the existing homepage and the Drupal homepage. In Drupal, open an internal page and save a test page. Confirm Drupal’s links, uploaded images, and redirects stay under `/drupal/`. Check **Reports > Status report** for setup issues. If routes return 404 or lose the prefix, ask the host to check the path mapping and PHP configuration.

Drush is optional. To install it for the project and check the site, run these commands from `~/drupal`.

```bash
composer require 'drush/drush:^13'
./vendor/bin/drush --uri=https://example.com/drupal/ status
```
