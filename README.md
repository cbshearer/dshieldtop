# dshieldtop

`dshieldtop` is a terminal dashboard for DShield firewall events and Cowrie login attempts. It opens with the past 60 minutes, showing event counts by five-minute bucket and ranking destination ports, source IPs, usernames, and passwords. Switch to the 24-hour view for hourly counts. The dashboard resizes with the terminal.

## Run

Use Python 3.9 or newer in an interactive terminal. The default log paths are `/var/log/dshield.log` and `/srv/cowrie/var/log/cowrie/cowrie.json`. Your account needs permission to read the logs and any relevant rotations.

```sh
./dshieldtop
```

Use `--firewall-log` and `--log` to choose other log paths. `--interval` sets the refresh interval in seconds, and `--rows` limits the number of recent login attempts shown.

## Controls

| Key | Action |
| --- | --- |
| `t` | Switch between 60 minutes and 24 hours |
| `Space` | Pause or resume updates |
| `r` | Refresh once |
| `←` and `→` | Inspect a different chart bar |
| `c` and `Shift+C` | Cycle the accent color forward or backward |
| `k` | Open or close the accent color menu |
| `q` | Quit |
