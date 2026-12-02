# MFA and Microsoft 365

## MFA basics

Multi-factor authentication needs **two or more** of: something you know (password), something you have (phone, key), something you are (fingerprint).

| Method | Notes |
|--------|-------|
| Authenticator app push or number match | Most common, recommended |
| Authenticator code (TOTP) | Works offline |
| Hardware key (FIDO2) | Strongest, no codes to phish |
| SMS or voice | Weakest, use only if required |

## Common MFA problems

| Problem | Steps |
|---------|-------|
| New phone, old app | Verify identity, then clear or reset MFA methods so the user can register the new device |
| Not getting prompts | Check phone notifications, app version, internet, time, and "number matching" |
| Lost phone | Verify identity, revoke sessions, remove the lost device's registration, require re-registration, and report the device lost |
| Prompts the user did not start | **Do not approve.** Change the password, revoke sessions, and report to security |
| Locked out after too many failures | Wait or unblock through the admin center after verification |
| MFA works on phone but not desktop app | Update the app, clear credentials, sign in again |

## Reset MFA (Entra admin center or Microsoft 365 admin center)

1. Verify the user's identity per policy.
2. Open the user in the admin center, then **Authentication methods**.
3. Remove the old method, or select **Require re-register MFA** where your role allows.
4. Revoke sessions if there is any risk.
5. Have the user register the new method (`https://aka.ms/mysecurityinfo`).
6. Confirm a successful sign-in and document.

## Microsoft 365 daily tasks

| Task | Where |
|------|-------|
| Assign or remove licenses | Microsoft 365 admin center > Users > Active users > Licenses and apps |
| Reset a cloud password | Active users > Reset password |
| Block sign-in | User > Block this user (for suspected compromise or leavers) |
| Check service health | Admin center > Health > Service health |
| Shared mailbox | Teams and groups > Shared mailboxes |
| Mailbox settings, forwarding | Exchange admin center |
| Message trace | Exchange admin center > Mail flow > Message trace |
| Device status | Intune admin center > Devices |
| Sign-in logs | Entra admin center > Monitoring > Sign-in logs |

Your role decides what you can see. If a menu is missing, you probably lack the role. Do not ask others to share their admin credentials.

## Sign-in log basics

In **Sign-in logs**, filter by user and time. Look at:

- **Status:** success, failure, or interrupted
- **Failure reason** (for example invalid password, MFA not completed, blocked by conditional access)
- **Location and IP**
- **Client app** and **device**
- **Conditional access** result: which policy applied or blocked

That usually explains "I cannot sign in" faster than guessing.

## Conditional access (Tier 2 awareness)

Policies that allow or block access based on user, location, device compliance, app, and risk. Common reasons for blocks:

- Device not compliant or not enrolled in Intune
- Sign-in from an untrusted country or location
- Legacy authentication (old mail clients)
- Missing MFA registration

Changing policies is a Tier 3 task. Report the policy name from the sign-in log.

## Licenses and "why can I not access this"

1. License assigned? Wait several minutes after assignment.
2. Correct plan (for example Teams or Exchange included)?
3. Group-based licensing errors? Check the group license status.
4. Region or usage location set on the account (required for licensing).

## Mailbox tasks

- **Shared mailbox:** add Full Access and Send As permissions, and allow time for them to appear. Auto-mapping can take a while.
- **Forwarding rules:** if mail goes missing, check mailbox rules and forwarding. Unknown forwarding means possible compromise.
- **Mailbox full:** archive, clean up, or enable archive. Do not raise limits without approval.
- **Out of office or delegate:** the user can set it. Admins set it only with approval.

## Security reminders

- Never share MFA codes or approve unexpected prompts.
- Report MFA fatigue (lots of prompts) immediately.
- Password and MFA resets are high-risk actions. Verify every time.

## Escalate if

- Possible account takeover
- Conditional access or tenant settings need to change
- Admin roles are required that you do not have
- Service health shows an outage
