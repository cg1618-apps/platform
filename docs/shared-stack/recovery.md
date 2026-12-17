# How the box recovers itself

## The box recovers itself

`media/docs/deployment-selfhost.md`, "How it recovers", covers what brings the
box back after a power cut. `deploy/host/` covers what that does not: a kernel
that panics or locks up, and an Ethernet link that goes down and stays down
while the host is fine. Installed, and re-installed after any change under `deploy/host/`, with

```bash
sudo ~/cg1618/deploy/host/install.sh
```

which restarts no container and does not reboot. A deploy brings `~/cg1618` to
`origin/main` but touches nothing under `/etc` or `/usr/local`, so a change
here reaches the box only by re-running it.

| If this happens | What brings it back |
| --- | --- |
| The kernel panics | kdump, which Ubuntu installs, boots a capture kernel, saves a dump under `/var/crash` and reboots. `kernel.panic = 10` reboots instead if kdump is not loaded. |
| A CPU locks up in the kernel | `kernel.softlockup_panic` and `kernel.hardlockup_panic` turn the kernel's lockup detector into a panic, and the row above takes over. |
| The kernel hangs without the lockup detector seeing it | Nothing on the box. The hardware watchdog is configured but does not reset this board — see below. The plug. |
| `eno1` loses its link for a few seconds | Nothing needs to. A three-second drop on 2026-10-03 came back on its own. |
| `eno1` stays down for minutes | `cg1618-netwatch`: at 3 min it saves diagnostics and bounces the interface, at 6 min it rebinds the driver, at 10 min it removes the device and rescans the PCI bus. |
| `eno1` has its link but no address | `cg1618-netwatch` again: at 1 min it saves diagnostics and asks networkd for a fresh DHCP lease, at 3 min it reconfigures the interface, and after that it asks for a fresh lease every 5 min for as long as the address stays missing. See "The link that came back without an address". |
| None of that works | Cutting mains power, with the smart plug — see below. |

### The link that stayed down

On 2026-10-05 at 18:35:22 `eno1` lost carrier with nothing logged before it —
no driver error, no warning. The host stayed healthy and kept logging, but the
link never came back. A power-button restart at 19:03 booted a kernel that
brought `eno1` up and never saw carrier; only pulling the power cable did, and
the next boot had link four seconds in.

The reason a restart is not enough is standby power. The I219-LM is the port
Intel AMT uses, and it stays powered whenever the box is plugged in — which the
BIOS keeps deliberately, since `S5 Maximum Power Savings` would break power-on
after a power cut. Whatever state the NIC was in survived both the shutdown and
the boot. The trigger itself is unknown: the box's log cannot say what happened
on the wire, and the router's log for that minute would be the next place to
look.

So **a scheduled reboot would not help, and the watcher's resets probably will
not either** — a boot re-initialises the device more thoroughly than all three.
They are cheap and run against a link that is already dead. What the watcher
reliably adds is the diagnostics, which nobody had the first time:

```bash
journalctl -u cg1618-netwatch          # when it went down, which step ran, when it came back
ls /var/log/cg1618-netwatch/           # the NIC's state while it was down
```

### The link that came back without an address

On 2026-11-16 at 19:21:59 `eno1` lost carrier and had it back 85 seconds later,
so the link watcher saw nothing worth acting on. But the DHCP lease went with
the link, and the router at `192.168.100.1` did not hand out another until
20:04. For those forty-one minutes the box had a link and no address, so no
route out, and the tunnel was down. Two plug cycles that evening booted into
the same wait — eleven minutes on the boot that finally got one — which is why
a plug cycle did not help: the box was fine, and the lease was not coming.

So the watcher also wants a global IPv4 address whenever the link is up. At
1 min without one it saves diagnostics (`*-no-address.txt` in the same
directory) and runs `networkctl renew`; at 3 min `networkctl reconfigure`; and
after that a renew every 5 min, with no limit. Those restart networkd's DHCP
client rather than wait out its backoff. They cannot make a router answer that
is not answering, so as with the link, what they reliably add is the record.

### The smart plug, and why the box never powers itself off

The alternatives to a plug that were considered and not taken are in
[2026-10-05-dead-link-recovered-by-a-smart-plug.md](../notes/decisions/2026-10-05-dead-link-recovered-by-a-smart-plug.md).

What did work was removing power. The box is fed through a Tapo P105 smart
plug (智慧插座), switched from the Tapo app over its cloud, so it works from
anywhere with no route to the box. **A dead link is recovered by turning the
plug off for a minute and back on**, with the box still running.

That only works because the box is running when the power goes. The BIOS
restores the **previous** state when power returns: a box cut while running
boots by itself, a box that was shut down stays off however often the plug is
cycled. Both were tested from the app: the running cut came back in about a
minute, and the clean `poweroff` followed by a plug cycle did not. Changing the
BIOS to power on unconditionally would allow the second; it is left as it is.

So **`NETWATCH_POWEROFF_AFTER` stays at its default, 0.** It exists to shut the
box down cleanly before the plug is cycled, and with this BIOS that turns a dead
link into one no plug can recover. The cost of leaving it off is that a plug
cycle is an unclean stop for PostgreSQL. It recovers from that by replaying its
log on the next start ("database system was not properly shut down; automatic
recovery in progress") and loses nothing committed.

**A plug cycle can move the box's address.** DHCP on the network above the H3C
has no reservation for it, so after a cold boot `homelab`'s address may be
stale while every hostname still answers through the tunnel. Find it as the
machine's `CLAUDE.local.md` describes, by the host key.

### The hardware watchdog does not fire

The chipset's TCO watchdog (`iTCO_wdt`) is loaded and fed by systemd
(`RuntimeWatchdogSec=30s`), and it does not reset the board. Tested with
someone beside the box: kdump unloaded, `kernel.panic` at 0, kernel crashed —
nothing but the watchdog could restart it, and it stayed frozen for nine
minutes until the plug was cycled. The driver loads with no complaint, so what
blocks the reset is the firmware. Finding out what in the BIOS does it is
deferred until a hang the lockup settings above do not catch makes it worth
the trip; the watchdog stays configured meanwhile, since it costs nothing and
would start working with no other change.

The test, for whoever revisits it — beside the box, with the plug at hand:

```bash
sudo kdump-config unload               # or kdump catches the crash and reboots
sudo sysctl kernel.panic=0             # only the watchdog may bring it back
echo 1 | sudo tee /proc/sys/kernel/sysrq
echo c | sudo tee /proc/sysrq-trigger  # crash the kernel; the shell never returns
```

A working watchdog reboots the box within a minute or two, with no new entry
under `/var/crash`. Both settings return on the next boot. Without the first
line the same crash is a test of kdump, which does work: it saves a dump of
about 100 MB and reboots in under a minute.

**Check the driver after a boot, not after the install.** Ubuntu's kernel
package blacklists `iTCO_wdt`, and `systemd-modules-load` honours that
blacklist: a `modules-load.d` entry is logged as "deny-listed (by kmod)" and
loads nothing. `install.sh` loads the driver by hand, so the install itself
always looks fine and only the next boot tells. What loads it at boot is
`cg1618-watchdog-module.service`, which runs `modprobe iTCO_wdt` by name — that
ignores the blacklist — before `sysinit.target`, while PID 1 is still looking
for a device. After a boot:

```bash
ls /dev/watchdog0
journalctl -b | grep -i "hardware watchdog"   # "Using hardware watchdog /dev/watchdog0"
```

A boot that logs "Failed to open any watchdog device" is running without one.
