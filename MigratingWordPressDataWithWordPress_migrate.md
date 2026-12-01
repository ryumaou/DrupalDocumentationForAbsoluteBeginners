# Rehearse a WordPress migration to Drupal

WordPress Migrate reads WordPress eXtended RSS (WXR), the XML file created by WordPress’s export tool. Use a disposable [Drupal 11 DDEV site](SettingUpDDEVTestEnvironment.md) for your first run. The module’s Drupal 11 release was 8.x-3.0-alpha9 as of December 1, 2026. The project had no supported stable release and documented Drush 13 support. [WordPress Migrate releases](https://www.drupal.org/project/wordpress_migrate)

## 1. Export from WordPress

1. In the WordPress dashboard, open **Tools > Export** and choose **All content**.
2. Download the XML file and keep it somewhere private. Take a separate backup of the WordPress site.
3. Keep the source uploads reachable from Drupal during the import. The XML contains attachment references, and Drupal needs to fetch the actual files.

## 2. Install the import tools

Run these commands from the Drupal project directory in Ubuntu. Composer installs the migration module, its tools, and their dependencies. The `@alpha` flag applies to this package only.

```bash
ddev composer require 'drupal/wordpress_migrate:^3.0@alpha' drupal/migrate_tools drupal/pathauto
ddev drush pm:install wordpress_migrate wordpress_migrate_ui
```

Take a backup of the Drupal test site before importing. It gives you a clean starting point for another attempt. [Backup steps](DrupalDatabaseAndFileCleanupAndMaintenance.md#1-back-up-and-test-the-restore)

## 3. Map WordPress content to Drupal

1. In Drupal, open **Structure > Migrations** (`/admin/structure/migrate`) and select **Add import from WordPress**.
2. Upload the XML export and enter the source WordPress site’s base URL.
3. Choose which Drupal content types and fields should receive the data. A **content type** defines the fields for a piece of content. On a Standard installation, **Article** is a starting point for posts and **Basic page** for pages. Select the destination vocabularies, which are sets of terms, for categories and tags where available.
4. Review the generated migrations and note their names and IDs. [WordPress Migrate walkthrough](https://www.drupal.org/docs/extending-drupal/contributed-modules/contributed-module-documentation/wordpress-migrate/how-to-generate-wordpress-content-and-import-into-drupal)

## 4. Import and review

Use the **Execute** action for the generated migrations, following their dependency order. You can also list migrations and run a specific one with Drush. Replace `YOUR_MIGRATION_ID` with an ID from the list. The dependency option can also run migrations that the selected migration requires.

```bash
ddev drush migrate:status
ddev drush migrate:import YOUR_MIGRATION_ID --execute-dependencies
ddev drush migrate:messages YOUR_MIGRATION_ID
```

- In **Content**, compare sample posts and pages with WordPress. Open images and attachments, and check internal links and formatting.
- In **People** and **Structure > Taxonomy**, review imported authors and terms. Check publication status, dates, and comments if you imported them.
- Review custom fields, plugin-generated content, and shortcodes individually. Plan how to handle missing fields and old URLs before launch.

If you need to retry with different mappings, restore your backup or start from a fresh test site. Keep notes on the mappings and fixes that worked so you can repeat them for the final import. [Drush migration command reference](https://www.drush.org/13.x/commands/migrate_import/)
