# Third Eye — Privacy Policy

**Last updated:** 2026-11-21

This policy explains how the Third Eye Android app ("the app", "we") handles personal
data, in line with India's **Digital Personal Data Protection Act, 2023 (DPDP Act)**.

## Who we are (Data Fiduciary)

Third Eye is published by **Kaniska Jaiswal** (the "Data Fiduciary").
Grievance / data-protection contact: **kaniskajaiswal@rediffmail.com**.

## What the app does with data, and where it stays

### 1. Intruder photos and unlock logs — stay on your device
When enabled, the app photographs the person attempting to unlock your device after a
failed PIN/password/pattern (and, only if you turn it on, on successful unlocks). These
photos and the event logs are stored in the app's private storage on your phone.

- They are **never uploaded** to us or any server.
- They leave the device only if **you** choose to share a photo.
- You can delete any entry, or wipe everything, from inside the app. Deleted photos are
  overwritten before removal (best effort on flash storage).

Using the app to protect your own device is a **personal/domestic purpose**, which is
outside the main obligations of the DPDP Act. You are responsible for using captured
images lawfully — for example, not to monitor other people outside your own household
or for any unlawful purpose.

### 2. Data we (the developer) may process
These involve data leaving your device and are governed by the DPDP Act. Each is
**consent-based** and controlled by you:

| Data | Purpose | Default | Control |
|------|---------|---------|---------|
| Firebase Cloud Messaging token | Deliver developer announcements (updates, news) | **Off** until you enable it | Settings → Privacy & Data → Developer Announcements (off deletes the token) |
| Crash diagnostics (crash stack trace, device model, OS version) via Firebase Crashlytics | Fix device-specific bugs | **Off** | Settings → Privacy & Data / Maintenance → Share Crash Reports |

We do **not** use Firebase Analytics, advertising, A/B testing, or behavioural tracking.

### 3. App updates
The app checks a public GitHub Releases page to see if a newer version exists. This is a
plain web request and does not send personal data. Downloaded updates are verified
against the app's signing certificate before they can be installed.

## Legal basis and consent

Optional processing (announcements, crash reports) happens only with your **consent**,
collected through a clear, affirmative choice during onboarding. Consent is:

- **Specific** — each purpose has its own switch.
- **Informed** — described here and in-app.
- **Withdrawable** — turn any switch off, or use **Withdraw Consent**, at any time. Doing
  so is as easy as granting it, and stops that processing (and deletes the FCM token).

## Data retention

- On-device photos/logs: kept until you delete them or uninstall the app.
- FCM token: kept while announcements are on; deleted when you turn them off or uninstall.
- Crash reports: retained by Firebase per Google's retention schedule; only collected
  while you have crash reporting on.

## Security

Data on the device sits in the app's private, sandboxed storage protected by Android's
file-based encryption, and can be further gated behind biometric App Lock. Network calls
use HTTPS. Update APKs are signature-verified before install.

## Your rights under the DPDP Act

You may:
- **Access** a summary of the personal data we process about you and how.
- **Correct, complete, update or erase** your personal data.
- **Withdraw consent** at any time (in-app switches, as above).
- **Grieve / complain** to us using the grievance contact, and escalate to the
  **Data Protection Board of India** if unresolved.
- **Nominate** another person to exercise your rights in case of death or incapacity.

To exercise any right, email the grievance contact above. On-device photos and logs are
under your direct control inside the app and are not held by us.

## Children

The app is intended for users **18 and older** and is not directed at children. We do not
knowingly process children's personal data or carry out tracking or behavioural
monitoring of children.

## Changes

We may update this policy. Material changes will be reflected here and, where appropriate,
surfaced in the app.

## Contact

Data Fiduciary grievance contact: **kaniskajaiswal@rediffmail.com**
