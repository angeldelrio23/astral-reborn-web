---
title: Astral Reborn Privacy Policy
permalink: /privacy/
---

# Astral Reborn Privacy Policy

**Last updated:** December 22, 2026  
**Application:** Astral Reborn (`com.astralreborn.game`, Android)  
**Data Controller:** Ángel del Río (Spain)  
{% if site.astral_soporte_url %}**Contact & Privacy Requests:** [Astral Reborn Support]({{ site.astral_soporte_url }}){% else %}**Contact & Privacy Requests:** via the in-game feedback tool (**Settings → Report a Bug / Idea**) or the support email listed on the Google Play Store page.{% endif %}

*Disponible en español: [Política de privacidad]({{ '/privacidad/' | relative_url }}).*

---

## 1. Plain-Language Summary

- **Astral Reborn** is an always-online mobile game. It stores your save data on cloud servers to validate progress, sync across sessions, and run leaderboards, guilds, and live events.
- **We do not sell your personal data.**
- **Optional analytics (GDPR opt-in):** on first launch, we ask whether you want to enable gameplay analytics (**"Accept analytics"** or **"Essential only"**). No analytics events are sent before you choose. You can change your choice anytime in **Settings → Anonymous analytics (GDPR)**.
- **Optional ads:** ads are strictly optional rewarded videos that you choose to watch. In the EU/EEA and UK, ad consent is handled under GDPR; without ad consent, only non-personalized ads are requested.
- **Audience:** Astral Reborn is **not directed to children under 13** (or the minimum digital consent age in your country). If you are a parent or guardian and believe a child provided data to us, please contact us so we can delete it.

---

## 2. Data We Process and Why

### 2.1 Account, Game Progress, and Online Features (Necessary for the Service)
Legal basis: **performance of a contract** (Art. 6(1)(b) GDPR).

- **Player ID** assigned by Unity Authentication (anonymous by default).
- **Display name and avatar** chosen by you (or a generated placeholder name). Your display name is public in leaderboards, Leagues, and Guilds: **do not enter personal data** (real name, email, phone number, etc.) in your nickname.
- **Optional sign-in credentials** (username/password managed by Unity Authentication; we never store your plaintext password in game files). If **Google Play Games** is enabled, the associated sign-in identifier.
- **Gameplay state:** progress, inventory, settings, leaderboard and League scores, Guild membership and preset quick-chat phrases (no free-text chat), friends list, in-game mailbox, and server-side anti-cheat validation metadata.
- **Player reports:** the message you voluntarily submit through the in-game report form, together with basic technical context to investigate the issue.

### 2.2 In-App Purchases (If You Make a Purchase)
Legal basis: **performance of a contract** (Art. 6(1)(b) GDPR) and **legitimate interest** in fraud prevention (Art. 6(1)(f) GDPR).

- Payments are processed exclusively by **Google Play**. We **never** receive or store credit card or bank account details.
- We receive the product ID and purchase receipt/token from Google Play to verify its cryptographic signature on our server, deliver items, restore non-consumable purchases, and prevent duplicate redemptions.

### 2.3 Crash Diagnostics and Technical Stability (Essential)
Legal basis: **legitimate interest** in keeping the game secure and stable (Art. 6(1)(f) GDPR).

- When an unhandled crash or prolonged freeze (ANR) occurs, the game records technical diagnostics: error signature/stack trace, app version, device model, Android version, approximate RAM, screen resolution, hero level/sector, and connection state.
- These diagnostics are sent to our game backend (aggregated by crash signature and device model) and to **Firebase Crashlytics**, and are not used for advertising or commercial profiling.

### 2.4 Gameplay Analytics (Optional, With Your Consent)
Legal basis: **explicit consent** (Art. 6(1)(a) GDPR).

- Only if you tap **"Accept analytics"** (and keep it enabled in **Settings → Anonymous analytics (GDPR)**), we send anonymous gameplay events to **Firebase Analytics** (app launch, screen visits, tutorial and level milestones, retention cohort by days since install, battle/dungeon outcomes, and technical network/store status codes—never payment receipts or personal messages).
- If you choose **"Essential only"** or revoke consent in Settings, analytics collection stops immediately.

### 2.5 Rewarded Ads (If You Choose to Watch an Ad)
Legal basis: **consent** (Art. 6(1)(a) GDPR) for personalized ads where required, or **service delivery / legitimate interest** for non-personalized contextual ads.

- When live ads are enabled, we use **Unity LevelPlay** (Unity Technologies / ironSource mediation) together with **Unity Ads** and **Google AdMob**.
- These networks may process your device Advertising ID (GAID), approximate IP address, device specifications, and ad interactions to serve videos, prevent ad fraud, and confirm rewards.
- In the EEA, UK, and Switzerland, you can manage ad consent preferences through the **Google UMP (GDPR)** consent dialog and update your choice anytime in **Settings → Ad Preferences (GDPR)** where applicable. You can also reset or limit the Advertising ID in your Android device settings (*Settings → Google → Ads*).

---

## 3. Third-Party Service Providers

We use trusted infrastructure providers that may process data inside or outside the EEA under appropriate legal safeguards (such as EU Standard Contractual Clauses or the EU-US Data Privacy Framework):

- **Unity Technologies (Unity Gaming Services — Authentication, Cloud Save, Cloud Code, Leaderboards — and Unity LevelPlay / Unity Ads / ironSource):** [Unity Privacy Policy](https://unity.com/legal/privacy-policy).
- **Google LLC (Google Play, Google Play Billing, Google Play Games, Firebase Analytics, Firebase Crashlytics, Google AdMob & Google UMP):** [Google Privacy Policy](https://policies.google.com/privacy).

---

## 4. Data Retention

- **Account and save data:** retained while your account is active or until you request deletion.
- **Reports and crash logs:** retained as long as needed to diagnose issues and keep the game stable.
- **Purchase receipt tokens:** retained in pseudonymized form (without your player ID in new records after deletion) as needed to prevent duplicate redemptions, combat fraud, and meet legal obligations.
- **Archived leaderboards:** active leaderboards are purged on account deletion. Unity Gaming Services does not support deleting an individual player from an archived League version; therefore, if an erasure request (Art. 17 GDPR) affects archived versions of past Leagues, we delete the affected archived version in full.

---

## 5. Account and Data Deletion

You can delete your account directly inside the game via **Settings → Account and cloud game → Delete account and game**, or request deletion through support if you cannot access the app.

See full details on what is deleted and how the process works on our [Account Deletion]({{ '/delete-account/' | relative_url }}) page.

---

## 6. Your Rights (GDPR & Equivalent Laws)

Where applicable (including the EU/EEA and UK), you have the right to:

- **Access** your personal data.
- **Rectify** inaccurate data (you can change your display name inside the game).
- **Erase** your data (*right to be forgotten*, via in-game deletion or support).
- **Restrict or object** to processing where applicable.
- **Withdraw consent** at any time (analytics in **Settings → Anonymous analytics**, ad preferences via privacy/device settings) without affecting the lawfulness of prior processing.
- **Lodge a complaint** with your local supervisory authority (in Spain, the [Spanish Data Protection Agency — AEPD](https://www.aepd.es)).

To exercise these rights, please include your **Player ID** (found in **Settings → Account and cloud game**) and never send your password{% if site.astral_soporte_url %} via [support]({{ site.astral_soporte_url }}){% endif %}.

---

## 7. Updates to This Policy

We may update this policy as features, providers, or legal requirements evolve. The current version will always be available on this page with its latest update date.
