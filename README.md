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

**Figure 1.** Black screen after the upgrade.

![Black screen after upgrade](images/image-6cc78de14721c4ed.png)

**Figure 2.** Reinstalling the kernel headers.

![Kernel headers reinstall](images/image-f0f3aeb9b964bc36.png)

**Figure 3.** The screen is still black after the reinstall.

![Screen still black](images/image-f1e3cce8382460cd.png)

**Figure 4.** Video memory raised to 128 MB.

![Video memory setting](images/image-1d629c069c8c3d78.png)

**Figure 5.** TTY diagnostics showing disk space and the disabled lightdm service.

![TTY diagnostics](images/image-a50e51fafb3762f0.png)

**Figure 6.** gdm journal with repeated session failures.

![gdm journal](images/image-1106ee65a0c4fb7b.png)

**Figure 7.** gdm service status.

![gdm service status](images/image-340716c9e9791851.png)

**Figure 8.** GNOME Shell packages not upgrading.

![Packages not upgrading](images/image-d253905839775e02.png)

**Figure 9.** Simulated GNOME Shell upgrade with no removals.

![Simulated upgrade](images/image-20203787ebc3cad3.png)

**Figure 10.** VM settings before taking the snapshot.

![VM settings](images/image-965c871a5aba6dc2.png)

**Figure 11.** Login screen restored.

![Restored login screen](images/image-17920f5c0dbf12d1.png)

**Figure 12.** GNOME 51 installed, with display commit errors.

![Display commit errors](images/image-2f4ffe835ce216dd.png)

**Figure 13.** Final package upgrade.

![Final package upgrade](images/image-86adbc3b7f69fe14.png)

**Figure 14.** Desktop restored, with the cursor visible.

![Restored desktop](images/image-5ac13caf501563d3.png)

**Figure 15.** Both workaround lines in `/etc/environment`.

![Environment file](images/image-f02f24f888e9de20.png)

**Figure 16.** System fully up to date, with 0 upgrading and 0 not upgrading.

![Final full-upgrade](images/image-775452776c2f658e.png)

## That’s all for today’s fixes, I hope you guys managed to overcome your problems too.
