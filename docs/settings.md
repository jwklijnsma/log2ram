# Settings

Environment variables (pass at `--install` time, they end up in the service unit):

| Variable      | Default    | Meaning                                  |
|---------------|------------|------------------------------------------|
| `THRESHOLD`   | `65`       | max % usage of `/var/log`                |
| `KEEP_TAIL`   | `2M`       | bytes kept per file in step 4            |
| `JOURNAL_PCT` | `25`       | journald cap as % of log2ram size        |
| `INTERVAL`    | `5min`     | timer interval                           |
| `MOUNT`       | `/var/log` | mountpoint to guard                      |

```bash
sudo THRESHOLD=60 KEEP_TAIL=1M INTERVAL=2min ./log2ram-guard.sh --install
```
