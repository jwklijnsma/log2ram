# What a pass does

Only acts when usage is above the threshold, and stops as soon as it is back under:

1. `journalctl --vacuum-size`
2. delete rotated logs (`*.gz`, `*.1`, `*.old`, `*-YYYYMMDD`, …)
3. release space held by deleted-but-still-open log files
4. shrink the largest logs to their last 2 MB (inode kept, writers keep working)
5. last resort: empty the largest logs

Afterwards it runs `log2ram write` so the disk copy is clean too.

```mermaid
flowchart TD
  timer([systemd timer]) --> check{"/var/log usage<br>above the threshold?"}
  check -- no --> idle([Nothing to do])
  check -- yes --> s1["1. journalctl --vacuum-size"]
  s1 --> s2[2. Delete rotated logs]
  s2 --> s3[3. Release space held by<br>deleted-but-open log files]
  s3 --> s4[4. Shrink the largest logs<br>to their last 2 MB]
  s4 --> s5[5. Last resort:<br>empty the largest logs]
  s5 --> write["log2ram write<br>(clean disk copy)"]
  s1 -. "back under: stop" .-> write
  s2 -. "back under: stop" .-> write
  s3 -. "back under: stop" .-> write
  s4 -. "back under: stop" .-> write
```
