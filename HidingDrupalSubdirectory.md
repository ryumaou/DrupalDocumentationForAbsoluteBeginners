# Hiding the Drupal Subdirectory (Composer-based install)

To make Drupal appear as if it's running from the root of your website,
even though it's installed in a `/drupal` subdirectory, you can use URL
rewrites.

This assumes a Composer-based Drupal install where the real Drupal
document root is:

```text
/drupal/web
```

The goal is for visitors to see URLs such as:

```text
https://www.yoursite.com/about
```

instead of:

```text
https://www.yoursite.com/drupal/web/about
```

This method is especially useful on shared hosting where you cannot
change the site's Apache `DocumentRoot` to point directly to
`/drupal/web`.

---

# For Apache

## 1. Edit the `.htaccess` file in your website's root directory

Create or open the `.htaccess` file in the root directory of your
website, at least one level above your `/drupal` subdirectory.

Add the following rewrite rules:

```apache
RewriteEngine on

# Force the canonical host.
# Adjust this to match your preferred www / non-www hostname.
RewriteCond %{HTTP_HOST} ^yoursite\.com$ [NC]
RewriteRule ^(.*)$ https://www.yoursite.com/$1 [R=301,L]

# Block direct access to the Composer root outside of web/.
# composer.json, composer.lock, vendor/, etc. must never
# be directly accessible from the web.
RewriteRule ^drupal/(?!web/) - [F,L]

# Internally route clean public URLs into Drupal's actual webroot.
RewriteCond %{REQUEST_URI} !^/drupal/web/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /drupal/web/$1 [L]

# Handle the site root explicitly.
RewriteCond %{REQUEST_URI} ^/$
RewriteRule ^(.*)$ /drupal/web/index.php [L]
```

This allows Apache to serve Drupal from:

```text
/drupal/web
```

while keeping the public-facing URL rooted at:

```text
https://www.yoursite.com/
```

---

## 2. Edit the `.htaccess` file in `/drupal/web`

Locate the Drupal `.htaccess` file at:

```text
/drupal/web/.htaccess
```

Locate the `RewriteBase` directive and set it to:

```apache
RewriteBase /drupal/web
```

This is important in this shared-hosting configuration because Apache
is internally routing requests into `/drupal/web`.

### Important upgrade warning

Drupal core updates performed through Composer may replace or
regenerate:

```text
/drupal/web/.htaccess
```

If that happens, your custom:

```apache
RewriteBase /drupal/web
```

may be removed or reset to Drupal's stock commented-out configuration.

After every Drupal core update, check this file and make sure the line
still exists.

If it has reverted, restore:

```apache
RewriteBase /drupal/web
```

before troubleshooting other URL or redirect problems.

A reverted `RewriteBase` can cause:

- broken clean URLs
- redirect loops
- incorrect base-path detection
- administrative redirect failures
- Drupal errors involving external redirects

---

# 3. Correct Drupal 11.4 Base-Path Detection

Drupal 11.4 changed request and redirect handling in a way that can
cause problems with installations that are internally rewritten into a
subdirectory such as:

```text
/drupal/web
```

The public URL may be:

```text
https://www.yoursite.com/about
```

but internally Apache may expose the executing script to PHP as:

```text
/drupal/web/index.php
```

Drupal/Symfony can then incorrectly determine that the application
itself is mounted at:

```text
/drupal/web
```

instead of at:

```text
/
```

This can cause perfectly valid same-site redirects to be treated as
external redirects.

A common symptom is the following error after saving content,
configuration, blocks, menus, or other administrative forms:

```text
Redirects to external URLs are not allowed by default, use
\Drupal\Core\Routing\TrustedRedirectResponse for it.
```

To correct that behavior, edit:

```text
/drupal/web/autoload_runtime.php
```

Find:

```php
use Drupal\Core\Runtime\DrupalRuntime;
```

Immediately after it, add:

```php
$webroot = '/drupal/web';

if (
  isset($_SERVER['SCRIPT_NAME']) &&
  str_starts_with($_SERVER['SCRIPT_NAME'], $webroot)
) {
  $_SERVER['SCRIPT_NAME'] = substr(
    $_SERVER['SCRIPT_NAME'],
    strlen($webroot)
  );
}
```

The relevant portion of the file should look approximately like this:

```php
<?php

use Drupal\Core\Runtime\DrupalRuntime;

$webroot = '/drupal/web';

if (
  isset($_SERVER['SCRIPT_NAME']) &&
  str_starts_with($_SERVER['SCRIPT_NAME'], $webroot)
) {
  $_SERVER['SCRIPT_NAME'] = substr(
    $_SERVER['SCRIPT_NAME'],
    strlen($webroot)
  );
}

// By default, the symfony/runtime component would load SymfonyRuntime
// as its runtime. Drupal uses DrupalRuntime instead.
$_ENV['APP_RUNTIME'] ??=
  $_SERVER['APP_RUNTIME'] ??
  DrupalRuntime::class;

return require __DIR__ . '/../vendor/autoload_runtime.php';
```

This converts Drupal's internal view of:

```text
/drupal/web/index.php
```

into:

```text
/index.php
```

before Drupal/Symfony calculates the application's public base path.

This allows Drupal to correctly recognize URLs such as:

```text
https://www.yoursite.com/admin/content
```

as local URLs rather than incorrectly treating them as external
redirects.

---

# 4. Important Warning About `autoload_runtime.php`

The file:

```text
/drupal/web/autoload_runtime.php
```

may be created, replaced, or regenerated during Drupal core or Composer
updates.

That means the custom `SCRIPT_NAME` correction can be overwritten.

After every Drupal core update, check this file and verify that the
following block is still present:

```php
$webroot = '/drupal/web';

if (
  isset($_SERVER['SCRIPT_NAME']) &&
  str_starts_with($_SERVER['SCRIPT_NAME'], $webroot)
) {
  $_SERVER['SCRIPT_NAME'] = substr(
    $_SERVER['SCRIPT_NAME'],
    strlen($webroot)
  );
}
```

If it has been removed, restore it and clear Drupal's cache.

### Recommended post-update checklist

After every Drupal core update:

1. Check:

   ```text
   /drupal/web/.htaccess
   ```

2. Confirm:

   ```apache
   RewriteBase /drupal/web
   ```

3. Check:

   ```text
   /drupal/web/autoload_runtime.php
   ```

4. Confirm the `SCRIPT_NAME` correction is still present.

5. Clear Drupal's cache.

6. Test saving a Basic Page or other content.

7. Test login/logout redirects.

This should be treated as part of the normal Drupal upgrade procedure
for this shared-hosting configuration.

---

# 5. Edit `settings.php`

Edit:

```text
/drupal/web/sites/default/settings.php
```

Add or confirm the following trusted-host configuration:

```php
$settings['trusted_host_patterns'] = [
  '^yoursite\.com$',
  '^www\.yoursite\.com$',
];
```

This tells Drupal which hostnames are valid for the site.

The Apache redirect in the root `.htaccess` forces users onto the
canonical hostname:

```text
https://www.yoursite.com
```

while still allowing Drupal to recognize both forms as trusted.

---

## About `$base_url`

Older versions of this configuration sometimes used:

```php
$base_url = 'https://www.yoursite.com';
```

This may still exist in older installations, but it is not the primary
fix for the Drupal 11.4 redirect problem.

The Drupal 11.4 issue occurs because Drupal/Symfony sees the internally
rewritten script path:

```text
/drupal/web/index.php
```

and calculates the wrong public base path.

The `SCRIPT_NAME` correction in:

```text
/drupal/web/autoload_runtime.php
```

fixes that problem earlier in the request bootstrap process.

If your installation is already working correctly without `$base_url`,
it is preferable not to rely on it for this workaround.

---

# 6. Clear Drupal's Cache

After making these changes, clear Drupal's cache.

From the Drupal Composer project root:

```bash
cd /path/to/public_html/drupal
```

run:

```bash
./vendor/bin/drush --uri=https://www.yoursite.com cr
```

You can also clear caches through the Drupal administrative interface:

**Configuration > Development > Performance > Clear all caches**

---

# 7. Test the Configuration

After clearing caches, test the following.

## Public homepage

Visit:

```text
https://www.yoursite.com/
```

The URL should remain clean.

You should not see:

```text
/drupal
```

or:

```text
/drupal/web
```

in the browser.

---

## Public internal page

Visit something such as:

```text
https://www.yoursite.com/about
```

It should load normally while continuing to show the clean public URL.

---

## Canonical-host redirect

Visit:

```text
http://yoursite.com/about
```

It should redirect to:

```text
https://www.yoursite.com/about
```

---

## Administrative content save

Edit a Basic Page and click **Save**.

The content should save and Drupal should redirect normally.

You should not receive:

```text
Redirects to external URLs are not allowed by default
```

---

## Login and logout

Test:

```text
https://www.yoursite.com/user/login
```

Log in and then log out.

Both operations should complete without redirect errors.

---

## Composer-root protection

Attempt to access:

```text
https://www.yoursite.com/drupal/composer.json
```

or:

```text
https://www.yoursite.com/drupal/vendor/
```

These should not be publicly accessible.

---

# 8. Composer Scaffold Warning

Drupal's Composer-based installation uses Drupal Scaffold to manage
several files in the webroot.

This means Composer may overwrite customized Drupal-provided files
during upgrades.

The two files that require special attention in this configuration are:

```text
/drupal/web/.htaccess
```

and:

```text
/drupal/web/autoload_runtime.php
```

The `.htaccess` file can be excluded from Drupal Scaffold if desired,
but doing so means you become responsible for manually reviewing future
Drupal security or configuration changes to that file.

For example, in `composer.json`, an existing `drupal-scaffold`
configuration can include:

```json
"extra": {
  "drupal-scaffold": {
    "file-mapping": {
      "[web-root]/.htaccess": false
    }
  }
}
```

Do not create duplicate `"extra"` or `"drupal-scaffold"` sections.
Merge this into the existing configuration.

### Caution

Preventing Drupal Scaffold from replacing `.htaccess` also prevents
future upstream Drupal `.htaccess` fixes from being automatically
installed.

A safer approach may be to allow Drupal to update the file normally and
then reapply:

```apache
RewriteBase /drupal/web
```

after each core upgrade.

---

# 9. Do Not Assume `autoload_runtime.php` Will Remain Customized

Unlike `.htaccess`, the safest approach for:

```text
/drupal/web/autoload_runtime.php
```

is currently to assume that Composer or Drupal may replace it.

Do not depend on an old customized copy remaining untouched forever.

Instead, maintain the following snippet in your upgrade documentation:

```php
$webroot = '/drupal/web';

if (
  isset($_SERVER['SCRIPT_NAME']) &&
  str_starts_with($_SERVER['SCRIPT_NAME'], $webroot)
) {
  $_SERVER['SCRIPT_NAME'] = substr(
    $_SERVER['SCRIPT_NAME'],
    strlen($webroot)
  );
}
```

After a Drupal upgrade, compare the new upstream file with your previous
version and restore this correction if necessary.

This is preferable to permanently freezing a Drupal bootstrap file and
potentially missing future core changes.

---

# For Nginx

If you control the Nginx server configuration, the preferred solution
is to make Drupal's actual web directory the server root directly.

For example:

```nginx
server {
    listen 80;
    server_name yoursite.com www.yoursite.com;
    return 301 https://www.yoursite.com$request_uri;
}

server {
    listen 443 ssl;
    server_name yoursite.com;
    return 301 https://www.yoursite.com$request_uri;
}

server {
    listen 443 ssl;
    server_name www.yoursite.com;

    root /path/to/your/website/drupal/web;
    index index.php;

    location / {
        try_files $uri /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME
          $document_root$fastcgi_script_name;

        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }
}
```

When the Nginx `root` points directly at:

```text
/drupal/web
```

the internal Apache-style rewrite workaround is unnecessary.

Drupal naturally sees itself as running from the public root.

---

# Preferred Long-Term Configuration

If your hosting provider allows you to change the domain's actual
Apache document root, the cleaner solution is to point it directly to:

```text
/path/to/public_html/drupal/web
```

instead of:

```text
/path/to/public_html
```

Then:

- Drupal's `/web` directory becomes the real public document root.
- `/drupal` no longer needs to be hidden with an outer rewrite.
- Composer files and `vendor/` remain outside the public webroot.
- Drupal and Symfony naturally detect the correct base path.
- The custom `SCRIPT_NAME` workaround should no longer be necessary.

On shared hosting where the primary domain's document root cannot be
changed, the `.htaccess` plus `autoload_runtime.php` solution above
provides the same clean public URLs.

---

# Summary

For a Composer-based Drupal installation located at:

```text
/drupal
```

with the real Drupal webroot at:

```text
/drupal/web
```

and a public site at:

```text
https://www.yoursite.com
```

the configuration consists of:

1. A root `.htaccess` that internally routes requests into:

   ```text
   /drupal/web
   ```

2. Drupal's own `/drupal/web/.htaccess` containing:

   ```apache
   RewriteBase /drupal/web
   ```

3. A Drupal 11.4 `SCRIPT_NAME` correction in:

   ```text
   /drupal/web/autoload_runtime.php
   ```

   using:

   ```php
   $webroot = '/drupal/web';

   if (
     isset($_SERVER['SCRIPT_NAME']) &&
     str_starts_with($_SERVER['SCRIPT_NAME'], $webroot)
   ) {
     $_SERVER['SCRIPT_NAME'] = substr(
       $_SERVER['SCRIPT_NAME'],
       strlen($webroot)
     );
   }
   ```

4. Trusted hosts configured in:

   ```text
   /drupal/web/sites/default/settings.php
   ```

5. Cache clearing after changes.

6. A post-upgrade check of both:

   ```text
   /drupal/web/.htaccess
   ```

   and:

   ```text
   /drupal/web/autoload_runtime.php
   ```

The important Drupal 11.4 addition is the early `SCRIPT_NAME`
correction. Without it, Drupal may interpret the internally rewritten
`/drupal/web` path as part of the public site URL and reject legitimate
same-site redirects as external.
