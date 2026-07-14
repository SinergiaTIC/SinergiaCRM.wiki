# Upgrade Guide

Upgrading SinergiaCRM consists of two steps.

1. Update the application files.
2. Execute the upgrade scripts.

Both are required.

---

## Update the application files

If your installation was cloned from Git:

```bash
git pull
```

Otherwise, download the desired release and replace the application files manually.

If you have modified core files, merge conflicts must be resolved manually.

---

## Execute the upgrade scripts

Some releases include PHP or SQL migrations.

Execute them using:

```
https://<SITE_URL>/SticUpdate.php?scripts_version=<VERSION>
```

Every intermediate version must be executed.

Do **not** skip releases.

---

## Example

Current version:

```
2.8.2
```

Target version:

```
2.10.1
```

Update the files:

```bash
git pull
```

Execute:

```
https://<SITE_URL>/SticUpdate.php?scripts_version=2.9.0
```

```
https://<SITE_URL>/SticUpdate.php?scripts_version=2.10.0
```

```
https://<SITE_URL>/SticUpdate.php?scripts_version=2.10.1
```

After the final script completes successfully, the upgrade is finished.

---

## Before upgrading

Always:

- Backup the database.
- Backup the application files.
- Test the upgrade on a staging environment whenever possible.
- Verify that cron jobs continue working correctly after the upgrade.