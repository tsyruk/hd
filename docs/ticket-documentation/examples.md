# Worked Examples

Fictional examples to model your own notes on.

## Example 1: Printer offline

```
SUMMARY
User cannot print to shared printer HP-2F (shows Offline).

USER / CONTACT
Jordan Lee, Accounting, 2nd floor.

DESCRIPTION
Printer has shown "Offline" since this morning. Other users on the floor can print.

TROUBLESHOOTING STEPS
1. Verified printer powered on, no errors on its display - OK
2. Pinged printer IP - replies, 3 ms
3. Checked user's print queue - 4 stuck jobs, status "Error"
4. Cleared queue, restarted Print Spooler - queue cleared
5. "Use Printer Offline" - already unchecked
6. Removed and re-added printer via print server path - added
7. Printed test page - successful

ROOT CAUSE
Corrupted job in the local spooler blocked the queue.

RESOLUTION
Cleared spooler and re-added the printer.

VERIFICATION
Test page and a real document printed. User confirmed.
```

## Example 2: Repeating account lockout

```
SUMMARY
Sam Rivera's account locks repeatedly.

DESCRIPTION
Locked out three times today. Password changed yesterday.

TROUBLESHOOTING STEPS
1. Verified identity per policy
2. Unlocked account in AD - user signed in
3. Account locked again after 10 minutes
4. Checked 4740 events on the PDC emulator - caller computer was the mail front-end server, consistent with a mobile mail client
5. User confirmed phone mail app still used the old password
6. User removed and re-added the work account on the phone
7. Monitored 30 minutes - no further lockouts

ROOT CAUSE
Phone mail client retrying with the old password.

RESOLUTION
Updated saved credentials on the mobile device.

VERIFICATION
No lockouts after 30 minutes. User confirmed.

FOLLOW-UP
Reminded user to update saved passwords on all devices after a change.
```

## Example 3: Slow laptop (Tier 1 to Tier 2)

```
SUMMARY
Dana Wu's laptop very slow for two weeks. Uptime 38 days.

TROUBLESHOOTING STEPS
1. Restarted - boot time still 6 minutes
2. Task Manager: disk at 100 percent, "Antimalware Service Executable" high
3. Free space: 4 GB of 256 GB
4. Cleared temp files and Recycle Bin - 18 GB freed
5. Disabled 6 non-essential startup apps
6. Ran DISM and sfc - no integrity violations
7. Get-PhysicalDisk - HealthStatus Healthy

ROOT CAUSE
Almost full disk plus many startup apps.

RESOLUTION
Freed space, trimmed startup. Recommended a larger drive on next refresh.

VERIFICATION
Boot time 1 minute 40 seconds. User confirmed normal speed.
```

## Example 4: Escalation (multiple users, no network)

```
ESCALATION: Floor 3 users cannot reach internet
Priority: High   Escalating to: Network team

Scope: 8 users on floor 3, floors 1 and 2 unaffected
Started: approx 09:10
Symptoms: Wired and Wi-Fi clients show 169.254.x.x

Steps taken:
1. Confirmed APIPA address on two affected PCs
2. Cable and link light OK
3. Laptop on floor 2 works
4. ipconfig /release and /renew on affected PCs - no DHCP response

Result: Suspect DHCP relay or floor 3 switch
Business impact: 8 users unable to work online
User informed: Network team engaged, update within 30 minutes
```

## Example 5: Access request

```
ACCESS REQUEST
User: Priya Shah   Resource: \\fs01\hr-share   Level: read and write
Reason: Moved to HR coordinator role
Approver: T. Alvarez (HR Manager), approval in ticket comment dated 04/05
Action taken: Added to AD group HR-Share-RW
Tested with user: Signed out and in, opened share, saved a test file - OK
Expires: n/a
```

## Example 6: Suspected phishing

```
SECURITY INCIDENT
Reported by: Chris Doyle   Time: 10:42   Event: approx 10:30
What happened: Clicked a link in an email that looked like a shared document, entered Microsoft password on the page.
Immediate actions: Disconnected from network, password reset by Tier 2, sessions revoked, MFA methods reviewed - no unknown methods.
Evidence kept: Original email (header and body), screenshot of the page.
Security team notified: Yes, 10:55.
Follow-up: Mailbox rules reviewed - none added. Security checking sign-in logs.
```
