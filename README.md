# Achim cron ping

Public GitHub Actions pinger for [AchimWebsite](https://github.com/mennyg19-cmyk/AchimWebsite).

Private-repo Actions minutes ran out; public repos get free minutes. This workflow curls `CRON_TICK_URL` every 10 minutes with `CRON_SECRET`.

Secrets required: `CRON_SECRET`, `CRON_TICK_URL`.