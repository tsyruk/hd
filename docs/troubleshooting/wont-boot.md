# Computer Will Not Boot

## Symptoms

- No power, no display, stuck on logo, "Operating system not found", boot loop, BitLocker recovery screen

## Ask first

- Any lights, fans, or beeps at all?
- What exactly is on the screen, if anything?
- Laptop or desktop? On battery or plugged in?
- What happened right before (update, power loss, drop, spill)?

## Tier 1 steps

1. **Check power.** Different outlet, power cable, and charger. Laptop: remove the battery if removable, hold power for 15 to 30 seconds, plug in the charger only, and try again.
2. **Check the display.** External monitor on, right input, cable seated. Try a different cable or monitor.
3. **Remove peripherals.** Unplug USB drives, docks, and printers, then try again.
4. **Hard restart.** Hold power for 10 seconds, wait, then power on.
5. **Listen and look for codes.** Beep or LED patterns are model specific, so check the manufacturer's chart.
6. **If it reaches a screen with an error,** photograph it and escalate.

## Tier 2 steps

1. **Enter the BIOS or UEFI.** Usually `F2`, `F10`, `Del`, or `Esc`. Confirm the drive is detected and the boot order is right.
2. **Boot into the Windows Recovery Environment.** Interrupt boot three times, or use install media. Options: Startup Repair, System Restore, Command Prompt.
3. **Rebuild the boot files** from the WinRE Command Prompt:
    ```
    bootrec /scanos
    bootrec /fixmbr
    bootrec /fixboot
    bootrec /rebuildbcd
    ```
    If `bootrec /fixboot` returns access denied on a UEFI system, escalate or use `bcdboot C:\Windows`.
4. **Check the disk:**
    ```
    chkdsk C: /f
    ```
    and `diskpart` > `list disk` > `list volume` to confirm the volumes.
5. **Check BitLocker.** If asked for a recovery key, find it in Entra ID, Active Directory, or your key vault. Never guess keys.
6. **Boot to Safe Mode** if Windows loads partly.
7. **Test the drive in another machine** or with a bootable tool to recover files.
8. **Reseat RAM and the drive** (desktop or serviceable laptop) after approval.
9. **Reimage** once data is recovered or confirmed backed up.

## Verify

Boots cleanly three times, user signs in, and data is intact.

## Escalate if

- Drive is not detected in BIOS
- Data recovery is needed
- Motherboard, power, or other hardware failure is likely
- Warranty or vendor repair applies
