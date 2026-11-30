# Peplog admin update

## 1. Add the account status column

1. Open **cPanel → phpMyAdmin** and select your Peplog database.
2. Select **Export → Quick → Go** to download a database backup. Keep it private.
3. Click the **SQL** tab, paste the line below and click **Go** once.

```sql
ALTER TABLE `pl_users` ADD COLUMN `is_active` TINYINT NOT NULL DEFAULT 1;
```

This sets all existing users to active. If you already added `is_active`, check that its default is `1` under **pl_users → Structure** and continue.

## 2. Upload the files

Unzip **Peplog_Admin_Update.zip** on your computer. In cPanel **File Manager**, upload the following files in the listed order and confirm the replacements.

| Files in the ZIP | Destination |
| --- | --- |
| 1. `peplog-private/locales.json` | `/home/CPANELUSER/peplog-private/` |
| 2. `peplog-private/src/core.php`, `journal.php`, then `api.php` | `/home/CPANELUSER/peplog-private/src/` |
| 3. `peplog-private/bin/reports.php` | `/home/CPANELUSER/peplog-private/bin/` |
| 4. `peplog/assets/app.css`, then `app.js` | `peplog/assets/` inside your domain’s document root |

Keep your private `config.php` and your existing cron command. Reload Peplog with **Ctrl+F5** on Windows or **Cmd+Shift+R** on Mac.

## View a user’s journal

Sign in as an administrator and open **Admin → Users**. Select a user and click **View journal**. You can browse the calendar, observations, applications, recorded measurements and weekly or monthly reports. The top of each page names the account being viewed. Click **Back to Admin** to return to the user list.

For an installation that already has these controls, use the [journal entry update](UPGRADE_ADMIN_JOURNAL.md) to add entries from the same view.

## Deactivate or reactivate a user

Select the user and click **Deactivate user** to block sign-in, end existing sessions, and pause automatic reports. Their entries, measurements, PIN and saved reports are kept. Administrators can still open the journal. Click **Reactivate user** to restore access with the same PIN and resume reporting. Reports that became due during deactivation can be processed after reactivation.

## Remove a user

In **Admin → Users**, select the account, click **Remove user**, and type its username to confirm. Removal permanently deletes the selected account and its Peplog entries, measurements and saved reports. Previously delivered email copies remain in the recipient’s mailbox. The administrator who is signed in is protected from deactivating or removing their own account.
