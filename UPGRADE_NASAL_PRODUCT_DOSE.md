# Peplog update: infer nasal spray amount from product label

This update removes the need to enter nasal bottle strength and volume for each application. Peplog reads the concentration from the selected product's catalogue label and estimates the amount per spray using 85 sprays per 10 mL bottle.

## Install in cPanel

1. Download and unzip the update. Back up the files listed below before replacing them.
2. In cPanel File Manager, upload and overwrite:
   - `peplog-private/src/journal.php` in `/home/CPANELUSER/peplog-private/src/`
   - `peplog-private/locales.json` in `/home/CPANELUSER/peplog-private/`
   - `peplog-private/views/app.php` in `/home/CPANELUSER/peplog-private/views/`
3. In the public domain document root, upload and overwrite `peplog/assets/app.js` in the `peplog/assets/` folder.
4. Reload Peplog with Ctrl+F5 (Windows) or Cmd+Shift+R (Mac).

Keep private files outside the public document root. Do not change `config.php`, the database, or the cron job.

## Result

For nasal products whose labels use a format such as `20 mg / 10 mL`, Peplog estimates one spray as total mg divided by 85. For example, Semax at 20 mg / 10 mL is approximately 0.235294 mg per spray; two sprays are approximately 0.470588 mg. The application form shows the estimated mg per spray and asks only for the number of sprays.

The server stores the spray count and product label snapshot, then calculates the total estimated mg for the journal and monthly AI analysis. Existing entries that stored concentration manually continue to calculate as before. The estimate assumes 85 sprays from a 10 mL bottle. No database migration or reset is required.
