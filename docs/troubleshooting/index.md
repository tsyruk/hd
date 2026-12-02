# Troubleshooting

Step-by-step solutions for the problems you will see most. Each guide is split by tier so you know where to stop.

## Who does what

| Tier | Role | Typical work |
|------|------|--------------|
| **Tier 1** | First contact | Log the ticket, gather facts, follow known fixes, password resets, basic checks, approved software installs |
| **Tier 2** | Deeper technical | Remote sessions, event log analysis, AD and M365 admin, reimaging, hardware swaps, recurring problems |
| **Tier 3** | Engineers and admins | Servers, network infrastructure, security incidents, vendor cases, root-cause fixes |

If you finish the Tier 1 steps and it is still broken, either continue into the Tier 2 steps (if your role allows it) or escalate with notes. See [Escalation](../ticket-documentation/escalation.md).

## The method (use it every time)

1. **Identify** the problem. Exact error, exact behavior, screenshot.
2. **Scope** it. One user, one device, one app, or everyone?
3. **Ask what changed.** Updates, new software, password change, move, new hardware.
4. **Theorize** the likely causes, simplest first.
5. **Test** one theory at a time.
6. **Plan** the fix and think about impact before changing anything.
7. **Fix**, or escalate.
8. **Verify** with the user, not just on your screen.
9. **Document** it.

!!! tip "Rule of one"
    Change one thing at a time and test after each change. Otherwise you will fix it and never know why.

## Guide layout

Every guide has: **Symptoms**, **Ask first**, **Tier 1 steps**, **Tier 2 steps**, **Verify**, **Escalate if**.

## Guides

| Guide | For |
|-------|-----|
| [No Internet](no-internet.md) | Cannot connect, limited connectivity |
| [Slow Computer](slow-computer.md) | Lag, long boots, high CPU or disk |
| [Frozen Apps and Crashes](app-crashes.md) | Not responding, crashes, will not open |
| [Blue Screen (BSOD)](blue-screen.md) | Stop codes and crash loops |
| [Will Not Boot](wont-boot.md) | No power, black screen, boot loops |
| [Printer Problems](printer.md) | Offline, stuck queue, cannot add |
| [Email and Outlook](email-outlook.md) | Sync, password prompts, send/receive |
| [Teams, Zoom, Audio and Video](teams-audio-video.md) | Mic, camera, speakers, meetings |
| [VPN and Remote Access](vpn-remote-access.md) | Cannot connect, connected but no access |
| [Windows Update Failures](windows-update.md) | Stuck, failing, error codes |
| [Shared Drives and Folders](shared-drives.md) | Mapped drive missing, access denied |
| [Software Install Problems](software-install.md) | Installs failing, uninstall, repair |
| [Malware and Phishing](malware-phishing.md) | Suspicious email, pop-ups, infection signs |
