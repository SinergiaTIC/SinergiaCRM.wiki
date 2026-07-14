# Installation Guide

## 1. Download SinergiaCRM

Download the latest release from GitHub:

https://github.com/SinergiaTIC/SinergiaCRM/releases

or clone the repository:

```bash
git clone --depth 1 --branch master git@github.com:SinergiaTIC/SinergiaCRM.git
```

---

## 2. Deploy the application

Extract or clone the application into your web server's document root.

Example:

```text
/var/www/html/sinergiacrm
```

---

## 3. Configure file permissions

```bash
chmod -R 775 .
```

---

## 4. Configure ownership

Assign the application files to the web server user and group.

```bash
chown -R <WEB_SYSTEM_USER>:<WEB_SYSTEM_GROUP> .
```

Typical values are:

- User: `www-data`
- Group: `www-data`

It is also recommended to add your operating system user to the web server group.

```bash
sudo usermod -a -G <WEB_SYSTEM_GROUP> <OS_USER>
```

---

## 5. Create database

Before starting the configuration, make sure that a database has been created for SinergiaCRM.

The database server must be running and the database user must have the required permissions to create and modify tables, indexes and data.

Create an empty database and a dedicated database user before continuing with the installation.

Example (MariaDB):

```sql
CREATE DATABASE sinergiacrm CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

CREATE USER 'sinergiacrm'@'localhost' IDENTIFIED BY 'your_secure_password';

GRANT ALL PRIVILEGES ON sinergiacrm.* TO 'sinergiacrm'@'localhost';

FLUSH PRIVILEGES;
```

## 6. Configure SinergiaCRM

Copy the installation template to the application root.

```bash
cp SticInstall/config_override.php config_override.php
```

Edit `config_override.php` and replace every placeholder (`@@...@@`) with the appropriate values.

```php
$sugar_config['DHA_templates_default_lang'] = '@@SHORT_LANGUAGE_CODE@@';

$sugar_config['dbconfig']['db_host_name'] = '@@DB_HOST_NAME@@';
$sugar_config['dbconfig']['db_user_name'] = '@@DB_USER_NAME@@';
$sugar_config['dbconfig']['db_password'] = '@@DB_PASSWORD@@';
$sugar_config['dbconfig']['db_name'] = '@@DB_NAME@@';
$sugar_config['dbconfig']['db_port'] = '@@DB_PORT@@';

$sugar_config['default_language'] = '@@DEFAULT_LANGUAGE@@';

$sugar_config['default_permissions']['user'] = '@@WEB_SYSTEM_USER@@';
$sugar_config['default_permissions']['group'] = '@@WEB_SYSTEM_GROUP@@';

$sugar_config['host_name'] = '@@HOST_NAME@@';
$sugar_config['site_url'] = '@@SITE_URL@@';

$sugar_config['unique_key'] = '@@UNIQUE_KEY@@';

$sugar_config['cron']['allowed_cron_users'][] = '@@WEB_SYSTEM_USER@@';
```

Enable the installer by changing

```php
$sugar_config['stic_install_locked'] = true;
```

to

```php
$sugar_config['stic_install_locked'] = false;
```

---

## 7. Run the installer

Open:

```
https://<SITE_URL>/SticInstall.php
```

Wait until the installer displays:

```
Installation completed successfully
```

> Some browsers may require refreshing the page before the installation completes successfully.

---

## 8. Log in

Open:

```
https://<SITE_URL>/
```

Default credentials:

| Username | Password |
|----------|----------|
| admin | admin |
| sinergiacrm | sinergiacrm |

> Change both passwords immediately after the first login.