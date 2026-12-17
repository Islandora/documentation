# Removing Fedora

These instructions configure a new ISLE Site Template installation to store files in Drupal instead of Fedora. Run the commands from the root of your site repository before importing its configuration. Paths and service names may differ in customized installations.

!!! warning
    Changing configuration does not move existing files or Fedora metadata. If files have already been uploaded to Fedora, migrate them before removing Fedora or reupload them after the change. Migrating existing content is outside the scope of this guide. Back up Drupal and Fedora, and retain the Fedora data until you have verified that all needed files and metadata are available. Fedora versioning and other Fedora integrations will no longer work.

## Choose file storage

Choose `public`, `private`, or another configured Drupal stream wrapper scheme. Public files can be accessed directly; configure Drupal private storage and its permissions before choosing `private`. Set the scheme once in your shell (without `://`):

```sh
SCHEME=private
CONFIG=drupal/rootfs/var/www/drupal/config/sync
```

Check the path to your exported configuration and adjust `CONFIG` if necessary. Replace Fedora file URIs in actions and other configuration, and set file field storage schemes:

```sh
sed -i "s|fedora://|${SCHEME}://|g" "$CONFIG"/*.yml
sed -i "s|uri_scheme: fedora|uri_scheme: ${SCHEME}|g" "$CONFIG"/field.storage.media.*.yml
```

Review the changes and any remaining Fedora references. Custom actions, fields, and contexts may need additional edits:

```sh
grep -in fedora "$CONFIG"/*.yml
git diff -- "$CONFIG"
```

## Remove Fedora indexing configuration

Remove Fedora action entries from the standard contexts, retaining their other reactions:

```sh
sed -i '/^[[:space:]]*index_media_in_fedora:/d' "$CONFIG/context.context.all_media.yml"

sed -i \
  -e '/^[[:space:]]*index_node_in_fedora:/d' \
  -e '/^[[:space:]]*delete_node_from_fedora:/d' \
  "$CONFIG/context.context.repository_content.yml"

sed -i \
  -e '/^[[:space:]]*index_taxonomy_term_in_fedora:/d' \
  -e '/^[[:space:]]*delete_taxonomy_term_in_fedora:/d' \
  "$CONFIG/context.context.taxonomy_terms.yml"
```

If these standard files have not been customized for other purposes, remove them:

```sh
rm -f "$CONFIG/context.context.external_files.yml"
rm -f "$CONFIG/system.action.delete_file_as_fedora_external_content.yml"
rm -f "$CONFIG/system.action.delete_node_from_fedora.yml"
rm -f "$CONFIG/system.action.delete_taxonomy_term_in_fedora.yml"
rm -f "$CONFIG/system.action.index_file_as_fedora_external_content.yml"
rm -f "$CONFIG/system.action.index_media_in_fedora.yml"
rm -f "$CONFIG/system.action.index_node_in_fedora.yml"
rm -f "$CONFIG/system.action.index_taxonomy_term_in_fedora.yml"
rm -f "$CONFIG/system.action.user_add_role_action.fedoraadmin.yml"
rm -f "$CONFIG/system.action.user_remove_role_action.fedoraadmin.yml"
rm -f "$CONFIG/user.role.fedoraadmin.yml"
rm -f "$CONFIG/views.view.non_fedora_files.yml"
```

Remove `fedoraadmin` references from other configuration. Review custom configuration before deleting anything, then check for remaining references with the search above.

Import the configuration into the running Drupal site. First rebuild and restart Drupal if your deployment copies configuration into its image, so the container sees your changes:

```sh
docker compose exec drupal drush cim -y
docker compose exec drupal drush cr
```

## Update services

In your Compose file (`docker-compose.yaml`, `docker-compose.yml`, or `compose.yaml`), remove the `fcrepo` and `milliner` services and any Fedora initialization service. Remove the `fcrepo-data` volume declaration and its mounts and dependencies from other services. Remove Fedora connection environment variables from Drupal, and set `ALPACA_FCREPO_INDEXER_ENABLED` to `false` on Alpaca. Remove any Fedora Traefik route and other references to these services. Check the resulting configuration with `docker compose config`.

Rebuild and start the site using the Site Template instructions.

Verify file uploads, access, derivatives, and any remaining indexing integrations. Once the migration and backups are verified, remove the obsolete Fedora Docker volume using your normal volume cleanup procedure. Removing its declaration does not delete the existing volume.

## Remove the Fedora database

After confirming Fedora data is no longer needed, connect to the MariaDB container with an administrative account and drop **only** the Fedora database. Check the actual database name first; it may not be `fcrepo`:

```sql
SHOW DATABASES;
DROP DATABASE `fcrepo`;
```

Remove any dedicated Fedora database credentials when they are no longer used. Do not remove the MariaDB service or its volume, which may also contain Drupal's database.
