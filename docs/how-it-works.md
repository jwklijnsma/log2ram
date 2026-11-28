# What a pass does

Only acts when usage is above the threshold, and stops as soon as it is back under:

1. `journalctl --vacuum-size`
2. delete rotated logs (`*.gz`, `*.1`, `*.old`, `*-YYYYMMDD`, …)
3. release space held by deleted-but-still-open log files
4. shrink the largest logs to their last 2 MB (inode kept, writers keep working)
5. last resort: empty the largest logs

Afterwards it runs `log2ram write` so the disk copy is clean too.
