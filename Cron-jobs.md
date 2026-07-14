# Cron jobs

After completing the installation, configure a cron job to execute the scheduled background tasks. 

## Option 1 (recommended): PHP CLI

Run `cron.php` using PHP CLI.

Example:

```cron
* * * * * /usr/bin/php /var/www/html/sinergiacrm/cron.php > /dev/null 2>&1
```

This is the recommended configuration.

---

## Option 2: HTTP request

If your hosting provider only supports HTTP requests, configure the cron service to periodically call:

```
https://<SITE_URL>/SticCron.php
```

---

## Important

Configure **only one** of the two methods.

Without a working cron job, scheduled tasks such as:

- Scheduler jobs
- Email processing
- Workflow execution
- Reminders
- Campaigns
- Background maintenance tasks

will not run.

Once an hour cron would be sufficient for the system to work as required.