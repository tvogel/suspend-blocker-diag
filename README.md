# suspend-blocker-diag

Shows which program prevents your system from suspending when the kernel reports:

> Freezing user space processes failed after 20.003 seconds (1 tasks refusing to freeze, wq_busy=0)

A systemd user service follows the kernel log and reports each failure as a desktop
notification and in the journal: the process, its systemd unit, its command line and what
it is waiting for (FUSE, NFS, SMB, autofs, NVIDIA driver, disk I/O).

For FUSE, the kernel only names the program that is waiting. The script therefore also
looks up the mount and the service behind it, e.g. `rclone@example.service`.

## Requirements

- Linux with systemd, Python 3 and `notify-send` (libnotify)
- Read access to the kernel log through the `systemd-journal` group.
  Members can read the entire system journal.

## Installation

```bash
sudo usermod -aG systemd-journal "$USER"

mkdir -p ~/.local/bin ~/.config/systemd/user
ln -s ~/git/suspend-blocker-diag/suspend-blocker ~/.local/bin/
ln -s ~/git/suspend-blocker-diag/suspend-blocker.service ~/.config/systemd/user/

systemctl --user daemon-reload
systemctl --user enable suspend-blocker.service
```

Then reboot so that the new group also applies to the user service.

## Usage

```bash
# Show what the service has reported
journalctl --user -u suspend-blocker.service

# Analyse past failures (no sudo needed once you are in the systemd-journal group)
sudo ~/.local/bin/suspend-blocker --history --since "-60 days"

# Analyse a saved kernel log
suspend-blocker --stdin --no-notify < kernel.log
```

`--stdin` matches PIDs against the processes running right now. For logs from another
machine or an earlier boot, the unit and mount details are therefore not meaningful.

### Example

```
Suspend blocked by: stat (user space processes, 20.003 s)
  stat (PID 31538, state D)
    Unit: --user app-example.scope
    Command: stat /home/user/mnt/example/a
    Waiting for: FUSE
  FUSE mounts with pending requests:
    • /home/user/mnt/example (fuse.rclone) ← --user rclone@example.service: 1
```

## Finding the program behind a thread name

`--history` only shows what is in the kernel log, which is often a thread name such as
`Thread (pooled)`. If the program itself has written to the journal, its PID helps:

```bash
journalctl _PID=755215 -o json --output-fields=_COMM,_CMDLINE | tail -1
```

PIDs are reused, so narrow down longer time ranges with `--since` and `--until`.

## Why FUSE blocks suspend

The kernel freezes all processes in no particular order. If the FUSE daemon (e.g. rclone)
is frozen first, a program that is currently accessing the mount waits for a reply that
never comes. That program then cannot be frozen itself, and after 20 seconds the kernel
aborts the suspend.

To avoid this, keep files that a program holds open or watches permanently on a local
disk and sync them separately.

## Limitations

- The report only appears after the system has thawed, i.e. after the timeout.
- If the FUSE request has already completed by then, all FUSE mounts are listed as
  candidates.
- Tested with a stopped rclone mount and simulated kernel messages; `--history` has also
  been tested with real failures.

## License

[MIT](LICENSE)
