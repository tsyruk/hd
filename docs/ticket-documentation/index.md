# Ticket Documentation

Write tickets so that someone who has never met the user can understand and continue the work, including you at 4:45 on a Friday.

| Page | Covers |
|------|--------|
| [Templates](templates.md) | Copy-paste templates for common ticket types |
| [Examples](examples.md) | Fictional worked examples |
| [Escalation](escalation.md) | Tier 1 to Tier 2 to Tier 3, priority, handoff |

## Rules of good notes

1. **Be specific.** "Cleared print queue and restarted Print Spooler" beats "fixed printer".
2. **Be factual.** What you saw and did, not guesses or opinions.
3. **Be chronological.** Steps in the order you did them.
4. **Include exact errors** and codes.
5. **Record the root cause** if you found it, plus the fix.
6. **Note the verification.** How you know it works.
7. **Never include passwords,** MFA codes, recovery keys, or other secrets.
8. **Write professionally.** Tickets can be read by users and managers.
9. **Update as you go,** not at the end of the day.

## Weak vs strong

| Weak | Strong |
|------|--------|
| "User cannot print. Fixed." | "User unable to print to HP-2F. Queue had 3 stuck jobs. Cleared queue, restarted Print Spooler. Test page printed. User confirmed." |
| "Password problem" | "Account locked after repeated failures from old phone mail credentials. Unlocked, user updated phone password, no recurrence after 30 minutes." |
| "Network down" | "Floor 3, 8 users, APIPA addresses on wired and Wi-Fi since 09:10. Floor 2 unaffected. Escalated to Network team." |

## Good ticket titles

Format: **[Who/where] - [What is wrong] - [Where]**

- "Jordan Lee (Accounting) - cannot print - HP-2F"
- "Floor 3 - no network access - 8 users"
- "New hire setup - Priya Shah - start 03/10"

## Categories (for filing)

Hardware, Software, Network, Account and Access, Email and Collaboration, Security, Printing, Request (new hire, software, access), Other. Use your system's own list.

## Keeping a personal knowledge base

When you solve something new:

1. Write the symptom, cause, and fix in three lines.
2. Add it to this toolkit (or to the company knowledge base if allowed).
3. Remove names and company-specific details if the repo is public.

That habit is how Tier 1 becomes Tier 2.
