# Cron cheat sheet

```text
* * * * *  command
│ │ │ │ └─ day of week   0-7 (0 and 7 are Sunday)
│ │ │ └─── month         1-12
│ │ └───── day of month  1-31
│ └─────── hour          0-23
└───────── minute        0-59
```

| Symbol | Meaning | Example |
| --- | --- | --- |
| `*` | Every value | `* * * * *` every minute |
| `,` | A list | `0 8,17 * * *` 08:00 and 17:00 |
| `-` | A range | `0 9 * * 1-5` Monday to Friday |
| `/` | A step | `*/15 * * * *` every 15 minutes |

## Common schedules

| When | Expression |
| --- | --- |
| Every 5 minutes | `*/5 * * * *` |
| Every hour, on the hour | `0 * * * *` |
| Every 6 hours | `0 */6 * * *` |
| Every day at midnight | `0 0 * * *` |
| Weekdays at 09:00 | `0 9 * * 1-5` |
| Every 15 minutes, 09:00 to 17:45, weekdays | `*/15 9-17 * * 1-5` |
| Sundays at 03:30 | `30 3 * * 0` |
| First day of the month | `0 0 1 * *` |
| First day of each quarter | `0 0 1 1,4,7,10 *` |
| Once a year, on January 1 | `0 0 1 1 *` |

## Mistakes that catch people out

**Setting both day fields means "or".** `0 0 13 * 5` runs on every 13th *and* on every Friday, not only on Friday the 13th.

**Steps restart every hour.** `*/7 * * * *` runs at :00, :07 ... :56, then :00 again, which is 4 minutes later. Only steps that divide evenly into 60 are regular.

**`%` is special in a crontab.** An unescaped `%` becomes a new line, so write `date +\%F`.

**Cron has a very short `PATH`.** Use full paths to programs and files. `command -v node` prints the one you need.

**Output disappears.** Save it to a log so you can see errors:

```text
0 2 * * * /usr/local/bin/backup.sh >> /home/me/backup.log 2>&1
```

**Slow jobs can overlap.** On Linux, `flock` skips a run if the last one is still going:

```text
*/5 * * * * flock -n /tmp/sync.lock /usr/local/bin/sync.sh
```

**Time zones differ.** Regular cron uses the server's time zone. GitHub Actions uses UTC unless you set one, and its shortest interval is 5 minutes.

## Handy commands

| Goal | Command |
| --- | --- |
| Edit your jobs | `crontab -e` |
| List your jobs | `crontab -l` |
| Back them up | `crontab -l > crontab.bak` |

Be careful with `crontab -r`. It deletes all your jobs, usually without asking, and `r` sits right next to `e` on the keyboard.

## Read more

- [Cron explainer: see the next run times](https://devarmory.org/cron-explainer/)
- [Cron job not running?](https://devarmory.org/errors/cron-job-not-running/)
