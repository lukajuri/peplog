# Peplog

Private, multilingual journal for recording observations, past applications and weight. PHP 8.5, MySQL or MariaDB, a browser interface, and a CLI report worker for cPanel.

- Username and PIN authentication. Administrators can add, deactivate, reactivate or remove users, reset PINs, grant products and view user journals.
- Calendar, voice transcript review, light and dark themes, optional weight reminders and independent permissions for weight charts and OMRON BF511 tracking.
- English-language monthly snapshots with progress, tentative explanations and a personalized advice section, using the previous two monthly reports for comparison. OpenAI looks up public evidence separately and includes relevant references in the report and its email.
- English, Italian, Slovenian, Russian, Ukrainian, German, Spanish, French, Serbian and Croatian.

Place **peplog/** under the secure domain’s document root and **peplog-private/** in the cPanel account home, outside every web document root. Copy the private configuration template and fill in the deployment values there.

[Detailed cPanel installation and database setup](CPANEL_INSTALL.md)

[Add Advanced Weight Monitoring to an existing installation](UPGRADE_ADVANCED_WEIGHT.md)

[Add online evidence to reports on an existing installation](UPGRADE_AI_REPORTS.md)

[Add journal access and account controls to Admin](UPGRADE_ADMIN.md)

[Switch to English-only monthly reports](UPGRADE_MONTHLY_REPORTS.md)

The public repository carries the generic configuration template. Your deployment configuration, service credentials and journal data belong on the server.

[Infer nasal spray amounts from product labels](UPGRADE_NASAL_PRODUCT_DOSE.md)
