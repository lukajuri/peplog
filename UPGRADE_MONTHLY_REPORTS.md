# Peplog: English monthly reports with individualized advice

This update is for installations that already have the observation-time, previous-report history, admin journal and advanced-weight updates. No SQL changes. It preserves accounts, journal entries, measurements and previously generated/sent reports.

## Install on cPanel

1. Download and unzip the update ZIP on your computer. Back up the six files listed below before replacing them.
2. In cPanel **File Manager**, open `/home/CPANELUSER/peplog-private/src/`. Upload and overwrite `services.php` and `reporting.php` from the ZIP's corresponding folder.
3. In `/home/CPANELUSER/peplog-private/`, upload and overwrite `locales.json`.
4. In `/home/CPANELUSER/peplog-private/bin/`, upload and overwrite `reports.php`.
5. Open your domain document root, then its `peplog/assets/` folder. Upload and overwrite `app.js`.
6. Finally, in `/home/CPANELUSER/peplog-private/views/`, upload and overwrite `app.php`. This file has a new version identifier so the browser loads the updated JavaScript rather than the old cached version.
7. Reload Peplog (Ctrl+F5 or Cmd+Shift+R). The calendar and navigation should show only **Monthly summary**. The language selector, weight monitoring and weekly weigh-in reminder are unchanged.

Do not upload the private files into the public website directory. Do not overwrite or edit your existing private `config.php`, database, or credentials. Do not change your working cron job. It should still run once a minute (all five schedule fields are `*`); the script itself now determines when monthly reports are due.

Optional: in cPanel Terminal, run the following command to verify the database connection and required PHP extensions without generating or emailing reports:

~~~sh
/usr/local/bin/php /home/CPANELUSER/peplog-private/bin/reports.php --check
~~~

## What changes

- All new generated analyses and report emails use English and DD/MM/YYYY, regardless of the account language. Original journal notes remain in the language they were entered in. The website interface continues to use each user's selected language.
- One report for each active user, due on the last day of the month at 23:59 in the user's configured time zone. Processing and email delivery may occur later if the API or SMTP needs retries.
- Each AI analysis contains Progress, Possible explanations, and Advice for the user. It considers the complete month's recorded applications and observations, known milligram amounts (nasal estimates marked approximate), weight and advanced measurements where available, and the previous two available monthly analyses for the same user. The advice focuses on evidence-supported monitoring and questions for the user's existing advisor when a dose review is warranted; it does not prescribe a dose or change. No-data reports explicitly explain that individualized advice cannot be drawn.
- The email preview now uses the server's report email content. The recipient remains the existing fixed inbox in the server configuration.
- Weekly report generation, AI retries and email sending stop. Historical weekly records remain in the database, but the weekly page and calendar shortcut are hidden. Delivered monthly reports retain their original analysis language and wording. Previously analysed monthly reports still pending delivery are refreshed in the new format before being mailed (this can use additional OpenAI credits). No already-sent reports are resent merely because of this update.

No database migration, new API key or SMTP setup is required.
