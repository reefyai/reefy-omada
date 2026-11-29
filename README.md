# Reefy Omada Controller

Reefy app-catalog wrapper for the upstream
[`mbentley/omada-controller`](https://github.com/mbentley/docker-omada-controller)
Docker image.

The Reefy manifest lives at `reefy/app.json`. Reefy Service imports a tagged
release with:

```bash
reefy-deploy admin app-publish omada --ref <ref>
```

## Upgrading

Back up the Omada Controller configuration before selecting a new version in
Reefy. The persistent data and log volumes are retained across container
updates, but the controller may migrate its database when it starts a newer
release. Let the old controller stop cleanly before starting the update.

The current Reefy package tracks Omada Controller `6.3.0.45`.


## Memory settings

The `6.3.0.45-reefy.2026-11-29-00` package uses the upstream OpenJ9
image, pinned by digest. It runs the same Omada Controller version; Reefy does
not build an application or JVM fork.

The manifest sets a 512 MiB maximum / 128 MiB initial Java heap and a 256 MiB
MongoDB WiredTiger cache. These are component limits, not a total container RAM
limit. Preserve the upstream Java options, including its shared-class cache.

Qualify the exact manifest/image on dev before publishing it to production.
For migration, keep the original controller stopped with its data and prior
image available for rollback. Start the restored controller only after the
original stops, and verify managed devices reconnect before completing the
cutover. Keep fresh Borg backups and validate restoration using the same Omada
version.
