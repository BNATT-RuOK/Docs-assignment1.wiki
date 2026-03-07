# 📊 Market Research

## Competitive Analysis

| Criteria | Personal Safety (Google) | SOS Alert \| Panic Button | GetHomeSafe | Snug Safety | AllsOK |
|---|---|---|---|---|---|
| **Developer** | Google LLC | Solvaday | GetHomeSafe Ltd | Snug Products LLC (USA) | SilverActivities Pte. Ltd. (Singapore) |
| **Pricing** | Free | Free, with ads & in-app purchases | Free, with in-app purchases (SMS credits), no ads | Free (basic). Paid ~$9.99–$19.99/month or $99.99–$199.99/year | 30-day free trial. Annual ~$19.99/year |
| **Platforms** | Android | Android | Android & iOS | Android & iOS | Android & iOS |
| **SOS Trigger** | Press power button 5× — auto-calls emergency services | Large on-screen button, shake to trigger | Countdown-based journey completion | No SOS button — relies on Dispatch call-out | No SOS button — missed check-in triggers automatic alerts |
| **Privacy** | Collects location & usage data; may share per Google policies | No data selling claimed; location sent via SMS/API | No data selling; encrypted transmission | Collects phone, address, location — encrypted on AWS | No third-party sharing; encrypts data during transmission |
| **Battery** | Medium (GPS + video recording during SOS) | Low → Medium | Medium → High (continuous GPS during check-in) | Background location tracking; simple UI reduces load | Very low (~7–14 MB, minimal background features) |
| **Key Strength** | Deep Android integration; advanced emergency features | Fast activation, multiple trigger methods | Ideal for solo trips; intelligent journey monitoring | Daily motivational quotes; live human Dispatch support | Multi-channel alerts (WhatsApp, Email); minimalist design for elderly |
| **Key Weakness** | Google ecosystem dependency; privacy concerns | Basic interface; limited advanced features | Battery-intensive for long tracking; outdated UI | Expensive premium; mainly US/Canada market | WhatsApp/Email alerts unreliable in Vietnam; complicated setup |

---

## Overall Evaluation

### Strengths Across the Market

- **Personal Safety (Google):** Gold standard reliability within Android; crash detection and emergency video recording.
- **SOS Alert | Panic Button:** Optimised for rapid response with multiple soft-trigger methods and customisable alert messages.
- **GetHomeSafe:** Specialises in time-based safety for solo travel and late-night commuting.
- **Snug Safety:** Human-centered model that builds positive daily habits; Dispatch welfare checks for lost contact.
- **AllsOK:** Extremely minimalist; strong multi-channel alert advantage (WhatsApp) without relying on SMS.

---

## Gaps & Opportunities

### 1. Privacy & Data Transparency
Continuous real-time tracking creates a perception of surveillance and data leak risk, even on secure platforms.

**Opportunity:** Implement a *Privacy by Design* mechanism — location data is only decrypted and transmitted when the user fails to check in or activates SOS (end-to-end encryption).

### 2. The Gap Between "Check-in" and "SOS"
The market is split: some apps handle only emergency response (post-incident), others handle only routine check-ins.

**Opportunity:** Build a **Hybrid Model** — an app that ensures daily peace of mind via lightweight check-ins *and* provides robust SOS capabilities for unexpected emergencies.

### 3. Cost and Regional Barriers
Apps with human support (e.g., Snug) are expensive and limited to Western regions. Free apps tend to have outdated interfaces.

**Opportunity:** Build a modern, friendly interface (avoiding fear-inducing design). Integrate popular local messaging platforms (e.g., Zalo in Vietnam) to ensure reliable notifications without international SMS fees.


⬅️ **Previous:** [Project Overview](Home) | **Next:** [Business Model Canvas](Business-Canvas) ➡️