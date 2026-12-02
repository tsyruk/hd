# Ticket Templates

Copy, paste, fill in.

## Standard incident ticket

```
SUMMARY
[One line: what is broken, for whom]

USER / CONTACT
Name:   Dept:   Phone/Teams:   Location:

DEVICE / SYSTEM
Computer name:   OS and version:   Application and version:

DESCRIPTION
[What the user reports, in their words. Exact error text.]

SCOPE AND IMPACT
[One user or many. What they cannot do. Deadline?]

STARTED / LAST WORKED
[When it started, when it last worked, what changed]

TROUBLESHOOTING STEPS
1. [Action] - [Result]
2. [Action] - [Result]

ROOT CAUSE
[If known]

RESOLUTION
[What fixed it]

VERIFICATION
[How confirmed, and who confirmed]

FOLLOW-UP
[Pending items, prevention, knowledge base article]
```

## Resolution note (short form)

```
Issue: [what]
Cause: [why]
Fix: [what you did]
Verified: [how]
User confirmed resolved on [date/time].
```

## Service request (software, access, equipment)

```
REQUEST: [type]
For: [name, dept]   Requested by: [name]
Approved by: [name, date]
Details: [what exactly, and for how long]
Completed: [what was done, when]
Notes for the user: [instructions]
```

## Access request

```
ACCESS REQUEST
User: [name]   Resource: [share/app/mailbox]   Level: [read/edit]
Reason: [business need]
Approver: [name, role]   Approval date: [date, where recorded]
Action taken: [group or permission added]
Tested with user: [yes/no, result]
Expires: [date or n/a]
```

## Password or MFA reset

```
Request: [password reset / unlock / MFA reset]
User: [name, username]
Identity verified by: [method used, not the answers]
Action: [what you did]
Delivered via: [approved channel]
User signed in successfully: [yes/no]
Security notes: [anything suspicious]
```

Never record the password or answers to verification questions.

## Hardware ticket

```
Device: [model]   Asset tag: [x]   Serial: [x]   Warranty: [status]
Symptoms: [list]
Diagnostics run: [tests and results]
Actions: [steps]
Parts needed: [list]
Vendor case #: [number]
Loaner provided: [yes/no, asset tag]
Data backed up: [yes/no, where]
```

## Network issue

```
Location: [floor/room/building]   Users affected: [number, names if few]
Symptom: [exact]   Started: [time]
Wired or Wi-Fi: [x]   Port/AP: [x]
ipconfig /all: [key lines: IP, gateway, DNS, DHCP server]
Tests: [ping gateway / 8.8.8.8 / name, results]
tracert: [where it stops]
Actions: [steps taken]
Next: [escalate to Network team / monitor]
```

## Security incident (initial report)

```
Reported by: [name]   Time: [when reported]   Time of event: [when]
What happened: [click, attachment, credential entered, lost device]
Device/account: [x]
Immediate actions: [disconnected, password reset, sessions revoked]
Evidence kept: [email headers, screenshots, logs]
Security team notified: [who, when]
Do not: delete evidence, reuse the compromised device
```

## Escalation note

See [Escalation](escalation.md#handoff-template).

## Follow-up message to a user

```
Hi [Name],

Quick update on ticket [#]: [status in one sentence].
[What happens next and when.]

If anything changes, just reply here.

Thanks,
Margarita
IT Support
```

## Closing message

```
Hi [Name],

Your ticket [#] has been resolved. Summary:
- Problem: [what]
- Fix: [what we did]

If it comes back, reply to this email and we will reopen it.

Thanks,
Margarita
IT Support
```

## Knowledge base article

```
TITLE: [Problem in the user's words]
APPLIES TO: [OS, app, version]
SYMPTOMS: [what the user sees]
CAUSE: [why]
SOLUTION: [numbered steps]
VERIFY: [how to confirm]
IF IT DOES NOT WORK: [escalate to / next step]
RELATED: [links]
LAST UPDATED: [date]
```
