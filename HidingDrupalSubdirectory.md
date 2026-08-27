To make Drupal appear as if it’s running from the root of your website, even though it’s installed in the /drupal subdirectory, you can use URL rewrites. Here’s how to set it up depending on your web server:

## For Apache
#### Edit the .htaccess file in your website’s root directory to rewrite requests to the /drupal folder:

Create or open the .htaccess file in the root directory of your website, which should be at least one level above your "/drupal" subdirectory.
Add the following rewrite rules:
```
RewriteEngine on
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
#### Edit the .htaccess file in the /drupal/web directory:
NOTE: These may vary depending on settings, but they should be in sync.  Also, upgrading versions may overwrite this file and require updating!  In particular, upgrading from v10.x to v11.x had this happen and caused seemingly unrelated errors about "Redirects to external URLs are not allowed by default, use \Drupal\Core\Routing\TrustedRedirectResponse for it."

Locate the RewriteBase directive and update it to:
```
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

#### Edit the settings.php file in the /drupal/web/sites/default:
Locate that file and add the following to it:
```
$base_url = 'https://yoursite.com';
$settings['trusted_host_patterns'] = [
  '^yoursite\.com$',
  '^www\.yoursite\.com$',
];
```
#### Clear Drupal’s Cache:

Log in to your Drupal admin panel, navigate to Configuration > Development > Performance, and click Clear All Caches.
Also, I reccomend that you flush them via drush with the command:
```
drush cr
```

## For Nginx
#### Open your Nginx configuration file (usually located in /etc/nginx/sites-available/your-site).

Add the following location blocks to direct traffic from the root to the /drupal folder:
```
server {
    listen 80;
    server_name yoursite.com www.yoursite.com;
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
#### Restart Nginx for the changes to take effect:
```
sudo systemctl restart nginx
```
#### Clear Drupal’s cache as described in the Apache steps.

After these changes, visitors to http://yourdomain.com will see Drupal as if it’s in the root directory, even though it’s actually in /drupal. This setup maintains your clean URLs and SEO consistency.
