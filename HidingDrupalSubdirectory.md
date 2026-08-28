# Concealing the Drupal Subdirectory (Composer-based install)

To make Drupal appear as if it's running from the root of your website,
even though it's installed in a `/drupal` subdirectory, you can use URL
rewrites. This assumes a Composer-based Drupal install, where the real
document root is `/drupal/web`.

## For Apache

### 1. Edit the `.htaccess` file in your website's root directory

Create or open the `.htaccess` file in the root directory of your
website, at least one level above your `/drupal` subdirectory.

Add the following rewrite rules:

```apache
RewriteEngine on

# Force the canonical host (adjust to your actual domain and
# preferred www / non-www variant). This must run before anything
# else, so every request reaching Drupal already matches $base_url.
RewriteCond %{HTTP_HOST} ^yoursite\.com$ [NC]
RewriteRule ^(.*)$ https://www.yoursite.com/$1 [R=301,L]

# Block direct access to the Composer root outside of web/,
# since composer.json, composer.lock, and vendor/ live there
# and must never be served directly.
RewriteRule ^drupal/(?!web/) - [F,L]

RewriteCond %{REQUEST_URI} !^/drupal/web/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /drupal/web/$1 [L]

RewriteCond %{REQUEST_URI} ^/$
RewriteRule ^(.*)$ /drupal/web/index.php [L]
```

### 2. Edit the `.htaccess` file in the `/drupal/web` directory

Locate the `RewriteBase` directive and update it to:

```apache
RewriteBase /drupal/web
```

> **⚠️ Note:** Upgrading Drupal core (via Composer) can overwrite
> `/drupal/web/.htaccess` with the stock default, which resets
> `RewriteBase` back to its commented-out state. This is a known cause
> of the `RewriteBase` reverting after a version upgrade (for example,
> v10.x → v11.x), and can trigger errors such as *"Redirects to
> external URLs are not allowed by default, use
> `\Drupal\Core\Routing\TrustedRedirectResponse` for it."* if left
> unset or set incorrectly.
>
> Always re-check this file after a core upgrade. You can also
> configure Composer's `drupal-scaffold` settings in `composer.json` to
> skip overwriting this specific file on future updates.

### 3. Edit the `settings.php` file in `/drupal/web/sites/default`

Locate that file and add the following to it:

```php
$base_url = 'https://www.yoursite.com';
$settings['trusted_host_patterns'] = [
  '^yoursite\.com$',
  '^www\.yoursite\.com$',
];
```

Use the **same canonical host** (including `www` or not) in both
`$base_url` and the Apache redirect rule above. A mismatch between
which host variant is enforced at the `.htaccess` level and which one
is configured in `$base_url` is a common, hard-to-spot cause of
"Redirects to external URLs are not allowed" errors and intermittent
session/login issues, since a request arriving on the non-canonical
host won't carry a valid session cookie for the canonical one.

### 4. Clear Drupal's cache

Log in to your Drupal admin panel, navigate to **Configuration >
Development > Performance**, and click **Clear all caches**.

Also flush via Drush:

```bash
drush cr
```

## For Nginx

Open your Nginx configuration file (usually located at
`/etc/nginx/sites-available/your-site`) and add the following:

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
    root /path/to/your/website/root;

    location / {
        try_files $uri /drupal/web/index.php?$query_string;
    }

    location /drupal/web {
        internal;
        alias /path/to/your/website/root/drupal/web;
        try_files $uri /drupal/web/index.php?$query_string;
    }

    # Block direct access to the Composer root outside web/.
    location ~ ^/drupal/(?!web/) {
        deny all;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

Restart Nginx for the changes to take effect:

```bash
sudo systemctl restart nginx
```

Clear Drupal's cache as described in the Apache steps above.

---

After these changes, visitors to `http://yourdomain.com` (with or
without `www`, over HTTP or HTTPS) will always land on the canonical
`https://www.yourdomain.com` and see Drupal as if it's running from the
root directory, even though it's actually in `/drupal/web`. This setup
maintains clean URLs and SEO consistency, and avoids host-mismatch
errors caused by requests arriving on a non-canonical domain variant.
