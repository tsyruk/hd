# Escalation

Escalating is not failing. Escalating with a bad handoff is.

## The tier model

| Tier | Scope | Examples |
|------|-------|----------|
| **Tier 1** | Log, triage, known fixes | Password resets, basic troubleshooting, approved software, how-to questions |
| **Tier 2** | Deeper technical work | Remote sessions, event logs, AD and M365 tasks, imaging, hardware swaps, recurring issues, scripts |
| **Tier 3** | Engineering and admin | Servers, network infrastructure, security incidents, domain and tenant changes, vendor escalation |

Your company may use different names or levels. Learn the real ones.

## When to escalate

Escalate when any of these is true:

- [ ] The issue is **outside your permissions or scope**
- [ ] You have followed the documented steps and **it is still broken**
- [ ] **Several users or a whole site** are affected
- [ ] There is a **security concern** (phishing, malware, breach, lost device)
- [ ] The **SLA is about to be breached**
- [ ] A **critical business system** is involved (finance, payroll, servers)
- [ ] You have been **stuck longer than your team's time limit**
- [ ] The fix needs a **risky change** you are not approved to make
- [ ] The user is **very upset** and needs a supervisor

!!! danger "Escalate immediately"
    Suspected compromise, ransomware, lost or stolen devices, data exposure, and outages affecting many users. Do not investigate alone, and do not delete evidence.

## Tier 1 to Tier 2 triggers

- Known fixes tried with no result
- Needs admin tools you do not have
- Needs event log or log analysis
- Repeating problem for the same user or device
- Possible hardware failure
- Needs reimaging or data recovery
- Needs remote access beyond your tools

## Tier 2 to Tier 3 triggers

- Server, network infrastructure, or AD issue
- Policy, certificate, or tenant configuration change
- Security investigation
- Widespread outage
- Vendor support case needed
- Root cause is likely a bug or design problem

## Priority

Decide with **impact** (how many are affected, how critical) and **urgency** (how fast it must be fixed).

| | **Low impact** (one user, workaround exists) | **Medium impact** (team, or no easy workaround) | **High impact** (department, site, critical system) |
|---|---|---|---|
| **High urgency** | Medium | High | Critical |
| **Medium urgency** | Low | Medium | High |
| **Low urgency** | Low | Low | Medium |

Use your company's definitions and response times once you learn them. Ask whether the user is a VIP, whether a deadline is involved, and whether safety or money is at risk.

## What to include in a handoff

- **Who:** user, department, contact, urgency
- **What:** exact symptoms, error messages, screenshots
- **Where:** device name, OS, application, location, network
- **When:** start time, frequency, last time it worked
- **Scope:** one user or many
- **What changed** recently
- **What you tried** and the result of each step
- **Current state** and business impact
- **Logs and outputs** attached (`ipconfig /all`, event log export, `gpresult`)
- **Your recommendation**, if you have one

## Handoff template

```
ESCALATION: [short title]
Priority: [level]   Escalating to: [team]   Ticket: [#]

User: [name, dept, contact, location]
Device: [name, model, OS]
Issue: [one-sentence summary]
Started: [when]   Last worked: [when]   Scope: [one / many]
Error: [exact text, code]
Recent changes: [updates, installs, moves]

Steps taken:
1. ...
2. ...

Result: [still failing, and how]
Business impact: [what they cannot do, deadline]
Attachments: [screenshots, logs]
Recommended next step: [if any]
User has been told: [expectation set, next update time]
```

## Warm handoff (live call)

> "I have [Name] on the line with [issue]. So far we have [X, Y, Z]. They cannot [impact]. Can you take it from here?"

Stay on until the next person has the key facts, so the user does not repeat everything.

## After you escalate

- Tell the user what is happening and when they will hear back
- Stay on the ticket and follow up
- Ask what the fix was, and add it to this toolkit
- Do not close the ticket until the user confirms

## SLA basics

| Term | Meaning |
|------|---------|
| **SLA** | Agreement on response and resolution times |
| **Response time** | How fast you first reply |
| **Resolution time** | How fast it is fixed |
| **First contact resolution** | Solved on the first touch |
| **Escalation path** | Who gets it next |

Watch the clock, update tickets, and escalate before a breach, not after.
