# Removing Blazegraph

These instructions configure an ISLE Site Template installation without Blazegraph. Fedora can remain enabled. Run commands from the root of your site repository; paths and service names may differ in customized installations.

!!! warning
    Blazegraph stores RDF triples used by SPARQL queries and any integrations built on them. Back up and export any data you need before removing the service or its volume, and check whether your site or external clients depend on it.

## Update Drupal configuration

Remove triplestore action entries from the standard contexts, retaining their other reactions:

```sh
CONFIG=drupal/rootfs/var/www/drupal/config/sync
sed -i '/^[[:space:]]*\(index_.*_in_\(the_\)\?triplestore\|delete_.*_from_triplestore\):/d' "$CONFIG"/context.context.{all_media,repository_content,taxonomy_terms}.yml
```

Adjust `CONFIG` if your exported configuration is elsewhere. If the standard triplestore actions are not used elsewhere, remove them:

```sh
rm -f "$CONFIG"/system.action.{delete_media_from_triplestore,delete_node_from_triplestore,delete_taxonomy_term_in_triplestore,index_media_in_triplestore,index_node_in_triplestore,index_taxonomy_term_in_the_triplestore}.yml
```

Review custom contexts and actions for additional triplestore references, and review the changes before importing them.

## Update services

In your Compose file (`docker-compose.yaml`, `docker-compose.yml`, or `compose.yaml`), remove the `blazegraph` service and the `blazegraph-data` volume declaration, along with any mounts and dependencies referring to them. Set `ALPACA_TRIPLESTORE_INDEXER_ENABLED` to `false` on Alpaca and clear `DRUPAL_DEFAULT_TRIPLESTORE_NAMESPACE` on Drupal. Remove any Blazegraph route and other service references, then check the result with `docker compose config`.

Rebuild and start the site using the Site Template instructions, import the changed configuration, and clear Drupal's cache:

```sh
docker compose exec drupal drush cim -y
docker compose exec drupal drush cr
```

Verify that content and any remaining Fedora indexing work. Once you have confirmed the Blazegraph data is no longer needed, remove the obsolete Docker volume using your normal volume cleanup procedure. Removing its declaration does not delete the existing volume.
