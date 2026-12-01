# Serve Drupal at the root of a domain

Use this guide when visitors should see `https://example.com/about` and Drupal’s files live in a Composer project such as `/home/account/drupal/web`. To keep another website at the domain root and serve Drupal under `/drupal/`, see [Add Drupal under a URL path](SetupDrupalOnWebInSeparateDirectory.md).

If your host does not provide Composer, follow the [shared-hosting Composer installation steps](SetupDrupalOnWebInSeparateDirectory.md#2-install-composer-if-your-host-does-not-provide-it).

## Set the document root

The **document root** is the directory the web server exposes for a domain. In the hosting panel, set it to the Drupal project’s `web/` directory. On Apache this is the virtual host’s `DocumentRoot`. On Nginx it is the server block’s `root`, with Drupal-specific routing, PHP handling, and access controls configured by the server administrator.

Keep `composer.json`, `composer.lock`, and `vendor/` one level above the document root. If the domain already serves another site, test the Drupal setup on a staging hostname before switching the live domain. [Drupal web server requirements](https://www.drupal.org/docs/getting-started/system-requirements/web-server-requirements)

## If you cannot change the document root

Ask hosting support whether they can change the primary domain’s document root. If the primary domain is fixed, a subdomain pointing directly to `web/` is another option.

### Apache workaround for a fixed document root

This example assumes that Apache serves `~/public_html` and Drupal lives in `~/public_html/drupal/web`. The public URL is `https://www.example.com/`. Test on staging first and keep copies of the three files you edit outside the public directory.

The request-path adjustment below is a workaround for Drupal 11.4.x. The exact edits can depend on your host’s Apache and PHP configuration, and later Drupal releases may change or remove the need for them. Drupal’s shared-hosting guide also notes limitations during installation and emergency rebuilds. [Drupal’s shared-hosting guide](https://www.drupal.org/docs/getting-started/system-requirements/relocated-web-root-on-shared-hosting) · [Drupal issue #2612160](https://www.drupal.org/project/drupal/issues/2612160)

#### 1. Edit the outer `.htaccess`

Open `~/public_html/.htaccess`, creating it if needed.

```bash
nano "$HOME/public_html/.htaccess"
```

Add these rules before any existing catch-all rewrite rules. Keep unrelated host directives. Replace `example.com` and `www.example.com` with your own hostnames. The first redirect assumes HTTPS is already configured for the preferred hostname. Use a temporary redirect while testing.

```apache
RewriteEngine On

# Send the bare hostname to the preferred HTTPS hostname.
RewriteCond %{HTTP_HOST} ^example\.com$ [NC]
RewriteRule ^ https://www.example.com%{REQUEST_URI} [R=302,L]

# Keep the Composer project files outside web/ inaccessible.
RewriteRule ^drupal(?:$|/(?!web(?:/|$))) - [F,L,NC]

# Serve the homepage and route other requests into Drupal's web directory.
RewriteRule ^$ drupal/web/index.php [L]
RewriteCond %{REQUEST_URI} !^/drupal/web(?:/|$)
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.+)$ drupal/web/$1 [L]
```

The final rule leaves existing files and directories in `public_html` available. Once the preferred-host redirect works, change `R=302` to `R=301` if it should be permanent.

#### 2. Edit Drupal’s `.htaccess`

Open the `.htaccess` file Composer installed inside Drupal’s `web/` directory.

```bash
nano "$HOME/public_html/drupal/web/.htaccess"
```

Find the commented `RewriteBase` examples in the `mod_rewrite` section. Add or update the active directive so it matches the internal URL path. Keep the rest of Drupal’s rules and leave only one active `RewriteBase` in that section.

```apache
RewriteBase /drupal/web
```

#### 3. Adjust the script path in `autoload_runtime.php`

Open the Drupal runtime file.

```bash
nano "$HOME/public_html/drupal/web/autoload_runtime.php"
```

Find `use Drupal\Core\Runtime\DrupalRuntime;` and add the following block immediately after it. Keep the existing runtime setup and final `return require` below this block.

```php
$internal_webroot = '/drupal/web';
$script_name = $_SERVER['SCRIPT_NAME'] ?? '';

if (str_starts_with($script_name, $internal_webroot . '/')) {
  $_SERVER['SCRIPT_NAME'] = substr($script_name, strlen($internal_webroot));
}
```

This changes the script path Drupal sees from `/drupal/web/index.php` to `/index.php` before it works out the public base path. That can fix the external-redirect error when saving content or configuration.

If your internal path differs, update the paths in both `.htaccess` files and the prefix in the PHP block to match. If the runtime file or the `use` line has changed, check the guidance for your Drupal version before applying the edit.

#### 4. Check the edits after updates

Check the PHP syntax and rebuild Drupal’s cache from the Composer project root. If Drush is unavailable, clear caches from **Configuration > Development > Performance** after the syntax check.

```bash
cd "$HOME/public_html/drupal"
php -l web/autoload_runtime.php
./vendor/bin/drush --uri=https://www.example.com cache:rebuild
```

Run the public-site checks below. For this layout, also confirm that `/drupal/composer.json`, `/drupal/composer.lock`, and `/drupal/vendor/` return a refusal such as HTTP 403 or 404. Check that Drupal-generated links and redirects omit `/drupal/web`.

Composer updates can replace `web/.htaccess` and `web/autoload_runtime.php`. After each core update, check whether the installed version still needs the workaround. If it does, reapply the specific edits to the new files as needed and run the checks again. [Drupal Composer Scaffold](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold)

## Configure trusted hosts

In `web/sites/default/settings.php`, list the hostnames Drupal will accept. Replace the example names and include both only if your server sends both to Drupal. Configure any HTTPS or preferred-host redirect with your host.

```php
$settings['trusted_host_patterns'] = [
  '^example\.com$',
  '^www\.example\.com$',
];
```

[Drupal trusted host settings](https://www.drupal.org/docs/getting-started/installing-drupal/trusted-host-settings)

## Check the public site

1. Open the homepage and an internal page. The browser URL should stay at the intended hostname without the server’s internal folder names.
2. Check that styles and uploaded images load. Sign in, save a test page, and sign out to test redirects.
3. Confirm the site refuses public requests for Composer files and the dependency directory. If your old setup exposed an internal path such as `/drupal/web/`, check that it no longer provides a second public URL for the same site.
