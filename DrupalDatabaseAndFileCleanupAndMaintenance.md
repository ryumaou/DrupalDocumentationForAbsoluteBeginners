# Maintain a Drupal site

Start with a backup and the Drupal status report. Test updates and cleanup on a staging copy before applying them to the live site.

## 1. Back up and test the restore

Back up the database, public and private uploaded files, and the project files needed to rebuild the site, including `composer.lock`, any custom code, and settings. Store backups outside the public web directory and protect them because they can contain credentials and personal data.

Use your host’s backup tools, or save a database dump with Drush. The DDEV command is for a local project. The shell command is for a host where Drush is installed in the project. Run one from the Composer project root and choose a new filename for each backup.

```bash
# Local DDEV project
ddev export-db --file=../drupal-backup.sql.gz

# Hosted project with Drush
./vendor/bin/drush sql:dump --result-file="$HOME/drupal-backup.sql"
```

These commands back up the database. Copy uploaded files and project files separately. Test a restore on a separate site before relying on the backup. [Drupal backup guidance](https://www.drupal.org/docs/updating-drupal/how-to-back-up-your-drupal-site) · [Drush database dump](https://www.drush.org/13.x/commands/sql_dump/)

## 2. Check status and apply updates

Open **Reports > Status report** (`/admin/reports/status`) and check for failed cron runs and configuration issues. Check **Reports > Available updates** if the Update Manager module is enabled.

For a site created with `drupal/recommended-project`, use the following sequence on staging for patch or minor core updates within the installed major version. Run the commands from the Composer project root. In DDEV, replace `composer` with `ddev composer` and `./vendor/bin/drush` with `ddev drush`.

```bash
composer update 'drupal/core-*' --with-all-dependencies
composer audit
./vendor/bin/drush updatedb
./vendor/bin/drush cache:rebuild
```

Review the updated packages and any audit findings. Check the status report, login, content editing, and a representative public page. When deploying, use the tested `composer.lock` so production installs the same package versions. Read the release notes and follow Drupal’s update guide for production deployment or a major-version upgrade. [Update Drupal core with Composer](https://www.drupal.org/docs/updating-drupal/updating-drupal-core-via-composer)

## 3. Keep cron running and review logs

**Cron** is Drupal’s recurring maintenance process. Check when it last ran under **Configuration > System > Cron** (`/admin/config/system/cron`). Use the host’s scheduler or Drupal’s Automated Cron module as appropriate for your site. [Drupal cron guide](https://www.drupal.org/docs/administering-a-drupal-site/cron-automated-tasks/cron-automated-tasks-overview)

If Database Logging is enabled, review **Reports > Recent log messages**. Set **Database log messages to keep** under **Configuration > Development > Logging and errors**. Drupal applies the retention setting during cron. Fix repeated errors at the source so they stop generating new entries. [Database Logging guide](https://www.drupal.org/docs/8/core/modules/dblog/overview)

## 4. Review storage before deleting anything

- **Content revisions** preserve earlier versions of content. Check editorial and retention needs before removing them. If you need bulk cleanup, test a compatible release of [Node Revision Delete](https://www.drupal.org/project/node_revision_delete) on a copy.
- **Uploaded files** may be referenced by media, formatted text, or custom code. Review references in **Content > Files** and **Content > Media** where available. Use Drupal’s interface or a site-specific workflow to remove confirmed unused items.
- **Unused modules** can be uninstalled under **Extend > Uninstall**. Read the confirmation screen for data that Drupal will remove. Once the module is uninstalled, remove its Composer package if no other installed module needs it.
- **Database growth** calls for diagnosis first. If a table keeps growing or disk use stays high after cleanup, ask your host to identify the cause and confirm whether database-level maintenance is appropriate.

## 5. Rebuild caches when troubleshooting

If a configuration or code change fails to appear, use **Configuration > Development > Performance > Clear all caches** or run `./vendor/bin/drush cache:rebuild` from the Composer project root. Drupal regenerates caches as visitors use the site, so treat a rebuild as a troubleshooting or deployment step.
