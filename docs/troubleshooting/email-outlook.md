# Email and Outlook

## Symptoms

- Outlook will not open, keeps asking for a password, shows Disconnected, will not send or receive, search broken, mailbox full

## Ask first

- Desktop app, web (OWA), or phone? Does the web version work?
- Exact error text?
- One mailbox or shared mailbox too?
- Any recent password change, Office update, or new device?

## Tier 1 steps

1. **Test Outlook on the web.** If the web works, the mailbox is fine. The problem is the local app or profile.
2. **Check internet** and that "Work Offline" is off (Send/Receive tab).
3. **Restart Outlook**, then the computer.
4. **Check the mailbox size.** A full mailbox blocks sending. Empty Deleted Items and archive.
5. **Check the Outbox** for a stuck message. Delete or move it, then resend.
6. **Update credentials.** Control Panel > Credential Manager > Windows Credentials > remove saved Microsoft Office and Outlook entries. Reopen Outlook and sign in again.
7. **Open in safe mode** to rule out add-ins:
    ```
    outlook.exe /safe
    ```

## Tier 2 steps

1. **Repair or recreate the profile.** Control Panel > Mail > Show Profiles > Add a new profile, set it as default. Or File > Account Settings > Repair.
2. **Check cached mode and OST.** Close Outlook, rename the `.ost` file in `%localappdata%\Microsoft\Outlook`, reopen so it rebuilds.
3. **Repair a PST** with the Inbox Repair Tool (`SCANPST.EXE`, in the Office install folder).
4. **Rebuild search.** File > Options > Search > Indexing Options > Advanced > Rebuild.
5. **Run Office repair.** Settings > Apps > Microsoft 365 > Modify > Quick Repair, then Online Repair.
6. **Check Autodiscover** (hosted mail) by holding `Ctrl` and right-clicking the Outlook tray icon > Test E-mail AutoConfiguration.
7. **Check licensing and mailbox status** in the Microsoft 365 admin center: license assigned, mailbox exists, not blocked for sending.
8. **Check the sign-in logs** in Entra ID for failed or blocked sign-ins (MFA, conditional access).
9. **Message trace** in the Exchange admin center for missing or delayed mail (needs the right role).
10. **Shared mailbox or delegate issues:** confirm Full Access and Send As permissions, and allow time for them to apply.

## Verify

Send and receive a test email, confirm folders sync, search works, and the problem does not return after a restart.

## Escalate if

- Web access also fails (licensing, mailbox, service health)
- Mail flow, quarantine, or transport rule changes are needed
- Many users are affected
- Possible account compromise (unknown forwarding rules, spam sent from the account)
