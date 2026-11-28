# log2ram-guard

**Keeps the [log2ram](https://github.com/azlux/log2ram) tmpfs (`/var/log`) below a maximum
usage** (default **65 %**), so it never reaches 100 % and services keep logging.

<div class="grid cards" markdown>

-   :simple-debian: **[Install](install.md)**

    `sudo apt install ./log2ram-guard_*_all.deb` — timer enabled for you.

-   :material-broom: **[What a pass does](how-it-works.md)**

    From journal vacuum to emptying the largest logs, stopping as soon as it's under.

-   :material-tune: **[Settings](settings.md)**

    `THRESHOLD`, `JOURNAL_PCT` and more in `/etc/default/log2ram-guard`.

-   :material-text-box-search: **[Logs](logs.md)**

    See what each run freed.

</div>

## A pass, in order

Only when usage is above the threshold, and it stops as soon as it is back under:

1. `journalctl --vacuum-size`
2. delete rotated logs (`*.gz`, `*.1`, `*.old`, `*-YYYYMMDD`, …)
3. release space held by deleted-but-still-open log files
4. shrink the largest logs to their last 2 MB (writers keep working)
5. last resort: empty the largest logs

Then `log2ram write` keeps the disk copy clean too.
