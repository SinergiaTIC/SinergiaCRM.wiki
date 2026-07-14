# Troubleshooting

## Installation does not complete

Refresh `SticInstall.php` until the message

```
Installation completed successfully
```

appears.

---

## Permission errors

Verify that:

- the web server owns the application files;
- directory permissions are correct;
- `WEB_SYSTEM_USER` and `WEB_SYSTEM_GROUP` match your server configuration.

---

## Upgrade scripts fail

Verify that:

- the application files have already been updated;
- every intermediate release has been executed;
- the upgrade scripts are run in ascending version order.

---

## Scheduled tasks are not running

Verify that:

- a cron job has been configured;
- only one execution method is being used (PHP CLI or HTTP);
- the web server or PHP CLI user has permission to execute the application.