# Add editable times to weight logs

This update is for the latest Peplog version with English monthly AI reports. It adds time recording to standard and advanced weight entries. No SQL changes are needed because the entry table already stores a time column.

## Install in cPanel

1. Download and unzip the update. Back up the existing files listed below before replacing them.
2. In cPanel File Manager, upload and overwrite:
   - `peplog-private/src/journal.php` in `/home/CPANELUSER/peplog-private/src/`
   - `peplog-private/src/reporting.php` in `/home/CPANELUSER/peplog-private/src/`
   - `peplog-private/src/services.php` in `/home/CPANELUSER/peplog-private/src/`
   - `peplog-private/views/app.php` in `/home/CPANELUSER/peplog-private/views/`
3. In the public domain document root, upload and overwrite `peplog/assets/app.js` in the `peplog/assets/` folder.
4. Reload Peplog with Ctrl+F5 (Windows) or Cmd+Shift+R (Mac).

Keep private files outside the public document root. Do not change `config.php`, the database, or the cron job.

## Result

The standard and advanced weight forms show a required editable Time field below Date. It defaults to the current local time for a new entry dated today, and retains the saved time when editing. When entering a past date, choose the actual measurement time. Older weight entries without a recorded time show “Time not recorded” until edited and given a time.

New times are stored with weight entries and included in monthly AI report input, along with observation and application times. Existing entries are preserved. No database migration or reset is required.
