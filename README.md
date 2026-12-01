# Drupal Documentation for Absolute Beginners

I started this collection to keep track of how I set up Drupal and move sites from WordPress or plain HTML. The guides break the work into steps you can try one at a time.

## Where to start

| I want to… | Guide |
| --- | --- |
| Try Drupal on my Windows computer | [Set up a local site with DDEV](SettingUpDDEVTestEnvironment.md) |
| Keep an existing website and add Drupal at `/drupal/` | [Install Drupal under a URL path](SetupDrupalOnWebInSeparateDirectory.md) |
| Serve Drupal at the root of a domain | [Point the domain to Drupal’s web directory](HidingDrupalSubdirectory.md) |
| Rehearse a WordPress import | [Migrate WordPress content](MigratingWordPressDataWithWordPress_migrate.md) |
| Back up, update, or clean up a site | [Maintain a Drupal site](DrupalDatabaseAndFileCleanupAndMaintenance.md) |

## Versions covered

The examples use Drupal 11 and Drush 13, the command-line tool used by the WordPress migration guide. Drupal 11.4.14 was the current stable release when these guides were reviewed on December 1, 2026. The install commands allow newer stable Drupal 11 releases. Check the core project page and release schedule before you install or upgrade. [Drupal core releases](https://www.drupal.org/project/drupal) · [Core release schedule](https://www.drupal.org/about/core/policies/core-release-cycles/schedule)

For a hosted site, check the PHP version used by both the web server and the command line. Drupal 11.4 requires PHP 8.3 or newer, subject to the supported versions listed for that minor release. Drupal 11 requires Composer 2.7 or newer and supports database options such as MariaDB 10.6+ and MySQL 8.0+. Choose versions that still receive security updates. [PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements) · [Composer requirements](https://www.drupal.org/docs/getting-started/system-requirements/composer-requirements) · [Database requirements](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements) · [Drush compatibility](https://www.drush.org/13.x/install/)

## License

The documentation is licensed under [CC BY-NC-SA 4.0](License). You may share and adapt it for noncommercial purposes with attribution and under the same license. Code examples retain their original licenses. Drupal code is GPL version 2 or later.
