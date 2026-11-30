# Peplog update for adding entries as an administrator

This package is for an installation that already has **Admin → Users → View journal** from the Peplog Admin Update. It requires no database changes.

## Install in cPanel

1. Unzip **Peplog_Admin_Journal_Update.zip** on your computer.
2. In **File Manager**, upload these files from the ZIP and confirm replacements.

| File in the ZIP | Destination in File Manager |
| --- | --- |
| `peplog-private/locales.json` | `/home/CPANELUSER/peplog-private/` |
| `peplog-private/src/journal.php`, then `peplog-private/src/api.php` | `/home/CPANELUSER/peplog-private/src/` |
| `peplog/assets/app.js` | `peplog/assets/` inside your domain’s document root |

3. Reload Peplog with **Ctrl+F5** on Windows or **Cmd+Shift+R** on Mac.

## Add an entry for a user

1. Open **Admin → Users**, select the user, and choose **View journal**.
2. Select the date on the calendar. Choose **New entry** for an intake, **Add observation** for a note, or **Log weight** or **Adv. log weight** for measurements when enabled.
3. Check the two usernames in the confirmation dialog. **Signed in as** shows your account. **Save entry to** shows whose journal you are about to write to. Click **Continue** to open the form.
4. Enter the data and save. The form uses the selected user’s products, enabled measurements and time zone. If a weigh-in already exists for that date, the form loads its saved values and shows that saving will update that record.

Entries appear on the dates you select. Reports already generated for those dates keep their original contents.
