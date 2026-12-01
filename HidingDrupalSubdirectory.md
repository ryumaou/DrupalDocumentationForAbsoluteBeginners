# Serve Drupal at the root of a domain

Use this guide when visitors should see `https://example.com/about` and Drupal’s files live in a Composer project such as `/home/account/drupal/web`. To keep another website at the domain root and serve Drupal under `/drupal/`, see [Add Drupal under a URL path](SetupDrupalOnWebInSeparateDirectory.md).

If your host does not provide Composer, follow the [shared-hosting Composer installation steps](SetupDrupalOnWebInSeparateDirectory.md#2-install-composer-if-your-host-does-not-provide-it).

## Set the document root

The **document root** is the directory the web server exposes for a domain. In the hosting panel, set it to the Drupal project’s `web/` directory. On Apache this is the virtual host’s `DocumentRoot`. On Nginx it is the server block’s `root`, with Drupal-specific routing, PHP handling, and access controls configured by the server administrator.

Keep `composer.json`, `composer.lock`, and `vendor/` one level above the document root. If the domain already serves another site, test the Drupal setup on a staging hostname before switching the live domain. [Drupal web server requirements](https://www.drupal.org/docs/getting-started/system-requirements/web-server-requirements)

## If you cannot change the document root

Ask hosting support whether they can change the primary domain’s document root. If the primary domain is fixed, a subdomain pointing directly to `web/` is another option.

Some existing Apache installations use an outer `.htaccess` file to rewrite requests into `web/`. Drupal’s shared-hosting documentation describes a version-specific workaround for Drupal 11.4 when redirects fail. Its installer and maintenance limitations make a staging test important. Ask your host to confirm that the project files outside `web/` are protected. [Drupal’s shared-hosting guide](https://www.drupal.org/docs/getting-started/system-requirements/relocated-web-root-on-shared-hosting) · [Drupal issue #2612160](https://www.drupal.org/project/drupal/issues/2612160)

If you already depend on a custom `RewriteBase` or a `SCRIPT_NAME` adjustment in `web/autoload_runtime.php`, record the changes in your deployment notes. Composer updates can replace web directory files. After each update, compare your changes with the new files and run the checks below. [Drupal Composer Scaffold](https://www.drupal.org/docs/develop/using-composer/using-drupals-composer-scaffold)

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
