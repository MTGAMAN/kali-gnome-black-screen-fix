# Troubleshooting report: Kali Linux black screen after upgrade

Dec 29, 2026 · Asperax

## Summary

I restored a Kali Linux VM that booted to a black screen after a system upgrade. The fix was completing a partial GNOME upgrade, then working around display and cursor faults.

| Item | Detail |
| --- | --- |
| Host software | Oracle VirtualBox |
| Guest OS | Kali Linux Rolling, kernel 7.3.7+kali.3-amd64 |
| Desktop | GNOME with gdm3 |
| VM resources | 8192 MB RAM, 4 CPUs, 35.21 GB disk |
| Outcome | Login, keyboard, mouse and updates working |

## Symptoms

1. After `sudo apt update` and an upgrade, the VM booted to a black screen.
2. The text console (TTY) still accepted logins, so the system itself was running.
3. Restarting `lightdm` showed a desktop, but the black screen returned after a reboot.
4. After the GNOME upgrade, the login screen appeared, but the cursor vanished and login did not respond.

## Investigation and logs

The logs narrowed the fault from the whole system to the GNOME graphical session.

| Check | Finding |
| --- | --- |
| `df -h /` | 65% used, 11 GB free, so disk space was not the cause |
| `systemctl status lightdm` | Disabled and inactive at boot |
| `systemctl status gdm` | Running, but its sessions kept failing |
| `journalctl -b -u gdm` | “Session never registered”, then “maximum number of display failures reached” |
| `apt full-upgrade` | 10 packages not upgrading, including `gnome-shell` |
| `apt -s install gnome-shell gnome-shell-common` | Simulation: 9 upgrades, 5 new packages, 0 removals |
| `journalctl` after the upgrade | Repeated `drmModeAtomicCommit: Invalid argument` page flip and cursor errors |

Changes that did not fix the black screen: reinstalling kernel headers, raising video memory from 16 MB to 128 MB, and toggling 3D acceleration.

## Root cause

Two separate problems appeared one after the other.

1. **Partial GNOME upgrade (probable).** `gnome-shell` stayed at 50.4 while version 51.0 and `libmutter-51` were available. A version mismatch with other GNOME components likely stopped the session. The login screen appeared after upgrading.
2. **Display update failure.** GNOME 51 could not commit screen and cursor updates to the virtual graphics device. The two workarounds below restored login and the cursor.

Why the packages were held back was not confirmed.

## Solution

1. Took a VirtualBox snapshot (`sebelum-upgrade-gnome51`) as a rollback point.
2. Upgraded GNOME Shell:

```bash
sudo apt install gnome-shell gnome-shell-common
```

3. Added two temporary workarounds, each followed by a reboot:

```bash
echo 'MUTTER_DEBUG_FORCE_KMS_MODE=simple' | sudo tee -a /etc/environment
echo 'MUTTER_DEBUG_DISABLE_HW_CURSORS=1' | sudo tee -a /etc/environment
```

4. Ran `sudo apt update && sudo apt full-upgrade` to finish the last package, `xdg-desktop-portal-gnome`.

To remove the workarounds after a future update, take a snapshot first, then run `sudo sed -i '/^MUTTER_DEBUG_/d' /etc/environment` and reboot.

## Lessons learned

- Take a snapshot before upgrading a rolling-release system.
- Use `apt full-upgrade` on Kali, and read the Removing and Not upgrading lists.
- A black screen does not mean a dead system. Check the TTY and logs first.
- Simulate risky package changes with `apt -s`.
- Change one thing at a time and record the result.

## Screenshots

**Figure 1.** Check the PDF file.


**Figure 16.** System fully up to date, with 0 upgrading and 0 not upgrading.

![Final full-upgrade](images/image-775452776c2f658e.png)

## That’s all for today’s fixes, I hope you guys managed to overcome your problems too.
