# 🔀 User Flows

Below are the detailed user flows mapped out for our core MVP features.

### 1. Registration & Authentication Flow
Handles secure account creation, social logins, and user session management.
#### Flow 1 — Registration
<img width="1115" height="401" alt="Registration" src="https://github.com/user-attachments/assets/244e21f6-e924-4e16-a812-1cfe068338a0" />

**Key rules:**
- Setting at least one trusted contact is **compulsory** during registration before account activation.
- Returning users skip to the Login process directly.

#### Flow 2 — Authentication (Login)
<img width="1090" height="380" alt="Authentication" src="https://github.com/user-attachments/assets/f9d87455-26b3-4cbe-84dd-603a80af1d97" />

**Key rules:**
- Incorrect credentials surface an error and return the user to the login form.
- Failed OAuth also routes back via the Display Error state.

### 2. Scheduled Safety Check-in Flow
Guides the user through setting trusted contacts and responding to routine safety prompts.

#### Flow 3 — Scheduled Safety Check-in
<img width="932" height="466" alt="Checkin" src="https://github.com/user-attachments/assets/49e485e5-71e2-48b0-8545-4c10b55292c0" />

**Key rules:**
- Users who have already checked in can browse history.
- Users who missed their window go through the Check-in Delay path before being able to check in.

### 3. Late Check-in Alert Flow
The automated background process that triggers warnings to users and sends distress signals to trusted contacts if a check-in is missed.
#### Flow 4 — Late Check-in Reminder
<img width="930" height="233" alt="LateCheckin" src="https://github.com/user-attachments/assets/8dbbf9c0-242d-4163-bfe2-3d2a81830e0f" />

**Key rules:**
- Reminders are only sent when the deadline is approaching AND no check-in has been recorded.

#### Flow 5 — Late Check-in Alert to Trusted Contacts
<img width="953" height="245" alt="SetTrustedContacts" src="https://github.com/user-attachments/assets/a209cdaa-488c-481e-9462-f5ef51c78634" />

**Key rules:**
- Alerts to trusted contacts only fire after **both** the check-in deadline AND the grace period have elapsed.
- The alert includes the last known location and timestamp.

### 4. Emergency SOS Activation Flow
The critical, rapid-response flow that bypasses standard UI to capture media and location data immediately upon hardware button activation.

#### Flow 6 — Emergency SOS Activation
<img width="796" height="450" alt="SOSActivation" src="https://github.com/user-attachments/assets/33f9e7c8-7347-4302-8fb3-a4e1ac650250" />

**Key rules:**
- All three capture tasks (GPS, photos, audio) run **concurrently** upon SOS activation.
- If permissions are denied, a clear error is displayed — SOS cannot proceed without them.
- Media is uploaded to cloud storage before alerts are dispatched to trusted contacts.


⬅️ **Previous:** [Impact-Effort Matrix](Impact-Effort-Matrix) | 🏠 **Back to:** [Project Overview](Home)