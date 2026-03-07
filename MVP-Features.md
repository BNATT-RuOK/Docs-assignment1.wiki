# ⭐ Minimum Viable Product (MVP) & Epics

## 📌 MUST HAVE FEATURES FOR MVP
*(The absolute core features required for the application to function and solve the user's primary pain points in the first release).*

### Epic A – User Authentication & Contact Management
*Provides secure user registration/login and allows users to configure a list of trusted emergency contacts.*

#### A1. Registration with Email & Password
**User Story:** As a new user, I want to register an account using my email and password, so that I can access the application and share my location with my trusted contacts.

**Acceptance Criteria:**
*Scenario 1 – Successful Registration*
- Given I am on the registration form and do not have an existing account,
- When I enter a valid email, a strong password, and matching password confirmation,
- Then the system displays a "Registration successful" message,
- And redirects me to the profile setup page (adding at least 1 trusted contact is compulsory).

*Scenario 2 – Validation Errors*
- Given I am on the registration form,
- When I enter invalid information (e.g., weak password or mismatched passwords),
- Then the system displays specific validation error messages.

---

#### A2. Registration / Login with Social Accounts (Google / Facebook)
**User Story:** As a user, I want to register or log in using my Google or Facebook account, so that I can save time and avoid remembering a separate password.

**Acceptance Criteria:**
*Scenario 1 – Successful Social Authentication*
- Given I select the option to authenticate with Google or Facebook,
- When I successfully authenticate via OAuth,
- Then the system creates a new account or logs me into my existing account,
- And redirects me to the main screen.

> 🔀 *(For the visual step-by-step process, view the [Registration & Authentication Flow](User-Flows)).*
---

### Epic B – Safety Monitoring & Emergency Response
*The core protection mechanisms, including daily routine monitoring and rapid distress signaling.*

#### B1. Flexible Scheduled Safety Check-in
**User Story:** As a user, I want to schedule one or multiple safety check-ins throughout the day, so that I can stay protected at specific intervals or fixed times.

**Acceptance Criteria:**
- Given I have configured one or more check-in slots for the day,
- When any scheduled time is reached, the system triggers a push notification,
- Then if no response is received within the pre-defined grace period, the system retrieves my GPS coordinates and sends an alert to my emergency contacts.

> 🔀 *(See exactly how users interact with this in the [Scheduled Safety Check-in Flow](User-Flows)).*

#### B2. Emergency SOS Activation
**User Story:** As a user in distress, I want to trigger an SOS via hardware buttons or the UI, so that my location and environment data are instantly shared.

**Acceptance Criteria:**
- Given the application has permission to access GPS, camera, and microphone,
- When I activate SOS (via volume buttons or UI button),
- Then the system captures current GPS coordinates,
- And takes photos using both front and rear cameras,
- And records 15 seconds of ambient audio,
- And uploads all data to the cloud server,
- And sends an emergency alert with location and captured data to all emergency contacts.

> 🔀 *(Review the critical background processes in our [Emergency SOS Activation Flow](User-Flows)).*
---

### Epic C – Late Check-in Detection and Alerts
*Automated background processes to handle missed check-ins and notify trusted contacts.*

#### C1. Late Check-in Reminders & Alerts
**User Story:** As a user and a trusted contact, I want the system to manage missed deadlines, so that everyone stays informed if I fail to check in.

**Acceptance Criteria:**
*Scenario 1 – Pre-deadline Reminder*
- Given my check-in deadline is approaching,
- When the reminder time is reached,
- Then the system sends me a reminder notification.

*Scenario 2 – Trigger Late Alert to Trusted Contacts*
- Given the deadline and grace period have passed without a check-in,
- When no action is taken by the user,
- Then the system triggers an alert to all configured trusted contacts,
- And includes the last known location and timestamp.

---
---

## 💡 SHOULD / COULD HAVE FEATURES
*(High-value additions that significantly improve user experience and provide competitive advantages, targeted for future updates).*

### B3. Active Guardian Mode
**User Story:** As a user in a high-risk situation, I want to enable an intensive monitoring mode, so that I am checked on more frequently (every 15 minutes).

**Acceptance Criteria:**
- Given I am logged into the application,
- When I enable Active Guardian Mode,
- Then the system requires a check-in every 15 minutes,
- And requires biometric authentication (fingerprint) or passcode to deactivate.

---

### C2. Activity Log & View Check-in History
**User Story:** As a user, I want to view my recent check-in history, so that I can verify what has been recorded and review movement history for investigative or safety purposes.

**Acceptance Criteria:**
- Given I am logged into the application,
- When I open the History section,
- Then I see a list of check-ins with timestamps and location status,
- And any check-in without GPS data is labelled "Location unavailable".


⬅️ **Previous:** [Business Model Canvas](Business-Canvas) | **Next:** [Impact-Effort Matrix](Impact-Effort-Matrix) ➡️