# Privacy Policy for Google Chrome Profile Lock

**Last Updated:** December 27, 2026

## 1. Overview
This Privacy Policy explains how **Google Chrome Profile Lock** ("Extension", "we", "our", or "us"), operated by **Sana Ahmad (`ahmadblogs.com`)**, collects, processes, stores, uses, and shares user data when you install or use our Chrome extension.

Our core principle is **Local-First Privacy**: your passwords, security answers, biometrics, browsing tabs, and security logs are processed and stored locally on your device. External network requests are used strictly for optional **PRO license activation/validation** and **trusted UTC time verification** for the Auto-Reset safety timer.

---

## 2. All User Data We Collect, Access, and Process

### A. Data Stored Locally on Your Device (`chrome.storage.local`, `chrome.storage.sync`, `chrome.storage.session`)
To provide browser profile protection, locking, and recovery features, the Extension stores the following data inside your browser's built-in storage:
* **Authentication Credentials (Master Security):**
  * Cryptographic `SHA-256` hash of your Master Password (plain-text passwords are never stored).
  * Optional password hint (plain text provided by you).
  * Selected security recovery question and `SHA-256` hash of your security answer.
  * Password length and calculated entropy strength score.
* **Biometric / Fingerprint Unlock Identifier (PRO — Optional):**
  * If you explicitly enable Touch ID / Windows Hello unlock, the Extension stores a locally generated WebAuthn credential identifier (`biometricCredentialId`) and enabled flag (`biometricEnabled`) strictly in `chrome.storage.local`.
  * Your actual fingerprint or facial template is **never** accessed, read, or stored by the Extension; biometric matching occurs exclusively inside your operating system's hardware enclave (macOS Touch ID / Windows Hello TPM).
* **Local Security & Intruder Logs:**
  * Timestamped security events (`securityLog`), failed password attempt counters (`failedAttempts`), brute-force cooldown timestamps (`lockoutUntil`), and failed unlock attempt timestamps (`intruderAttempts`) stored locally on your device.
* **Extension Settings & Preferences:**
  * Lock state (`isLocked`), inactivity auto-lock timeout (`lockTimeout`), selected lock screen theme (`lockTheme`), Panic / Decoy screen customization (`decoyPreset`, `decoyTitle`, `decoyMessage`), Advanced Trigger toggles (System Sleep, Browser Minimize, Auto-Mute), Auto-Reset period (`autoResetDays`), and user-configured protected website domains (`protectedSites`).
* **Temporary Session State (`chrome.storage.session`):**
  * Active lock window state (`lockState`, `lockWindowId`), window minimize/restore dimensions (`savedWindowStates`), Panic Mode active state (`isPanicActive`), and IDs of tabs temporarily muted during a lock session (`autoMutedTabIds`). These are cleared automatically when your browser closes.
* **Local Diagnostics & License Metadata:**
  * Random locally generated device identifier (`deviceId` UUID), installation timestamp (`installDate`), unlock counter (`unlockCount`), cached PRO license status (`isPro`, `proPlan`), license key (`licenseKey`), customer email (`customerEmail`), and last license validation timestamps.

### B. Chrome Identity Information (`chrome.identity` & `chrome.identity.email`)
* **What We Access:** If you are signed into a Chrome browser profile, the Extension reads your Chrome profile email address via `chrome.identity.getProfileUserInfo` to display your active profile identity inside the Extension popup/settings UI and to pre-fill your purchase email when activating or validating a PRO license.
* **Manual Fallback:** If no Chrome profile email is available and you activate a PRO license, you may manually provide your purchase email address.

### C. Active Tab URLs, Audio State & Web Page Overlays (`tabs` and `<all_urls>`)
* **What We Access:** When you browse or lock your browser, the Extension checks active tab URLs locally against your configured `protectedSites` list (Domain Lock), checks tab audible status locally to perform Auto-Mute on lock, and displays the local lock-screen overlay (`locked.html`) when your profile or a protected site is locked.
* **No History Collection:** We **do not** record, log, collect, or transmit your browsing history, visited URLs, search queries, form inputs, or page contents to any external server.

### D. Data Transmitted Off-Device (Optional PRO Licensing & Time Verification)
The Extension communicates over encrypted `HTTPS` with our first-party domain (`https://www.ahmadblogs.com`) only in the following specific cases:
1. **PRO License Activation & Periodic Validation (Only if you enter a PRO license key):**
   * **Endpoints:** `https://www.ahmadblogs.com/api/license/activate` and `https://www.ahmadblogs.com/api/license/validate`.
   * **Data Transmitted:** Your entered `licenseKey`, `productId` (`google-chrome-profile-lock`), locally generated `deviceId`, and purchase/profile `customerEmail`.
   * **Data Received:** License validity status, subscription plan tier (`planId`), and revocation/expiration status.
   * **Purpose:** Strictly to verify your purchase, enforce device activation limits, and maintain your PRO license status (with a 7-day offline grace period).
2. **Trusted Network Time Check (Only if Auto-Reset Safety Net is active while locked):**
   * **Endpoint:** Lightweight `HEAD` request to `https://www.ahmadblogs.com`.
   * **Data Transmitted:** Standard HTTP `HEAD` network request only (no personal data, credentials, or extension identifiers are sent).
   * **Data Received:** Server UTC `Date` header used solely to prevent local system-clock tampering during Auto-Reset countdowns.
3. **Optional Uninstall Feedback Page:**
   * If you uninstall the Extension, Chrome opens `https://www.ahmadblogs.com/uninstall-profile-lock` where you may optionally submit feedback directly on the webpage.

---

## 3. How We Use Collected Data

We use the data described above solely for the following single-purpose functions:
* **Profile Authentication & Security:** Verifying your Master Password, Security Question answer, or local WebAuthn biometric assertion to unlock your browser.
* **Automation & Privacy Protection:** Triggering inactivity auto-lock, OS lock/sleep locking, browser minimize locking, Panic / Decoy Mode, Auto-Mute, and Domain Lock rules.
* **Recovery & Anti-Lockout Safety:** Managing your optional Auto-Reset countdown without losing your bookmarks, history, or open tabs.
* **Intruder Detection:** Displaying local failed-attempt alerts and audit logs to you.
* **PRO License Management:** Displaying your signed-in profile email in the UI and verifying your PRO license with `ahmadblogs.com`.

---

## 4. Data Sharing & All Parties User Data Is Shared With

We maintain complete transparency about every party that receives any data from the Extension:

* **First-Party Developer Server (`ahmadblogs.com` — Operated by Sana Ahmad):**
  * Receives `licenseKey`, `deviceId`, `productId`, and `customerEmail` **only** when you activate or maintain a PRO license key, strictly to authenticate your purchase and manage device activations.
* **Payment Processors (Website Checkout Only):**
  * If you choose to purchase a PRO license on `https://www.ahmadblogs.com/products/google-chrome-profile-lock`, payments are processed on the website (such as PayPal or UPI), outside the Extension itself.
* **Zero Third-Party Sharing, Selling, or Advertising:**
  * We **DO NOT** sell, rent, trade, or transfer any user data to advertisers, data brokers, marketing platforms, AI training services, or third-party analytics providers (we do not use Google Analytics, Mixpanel, or any tracking SDKs).
  * Your Master Password hash, security question/answer hash, biometric credential ID, protected domains, and security audit logs **never leave your device** and are not shared with anyone—not even us.

---

## 5. Data Storage, Security, and Retention

* **Local Encryption:** Master passwords and security answers are hashed client-side using `SHA-256` before being saved. Plain-text passwords are never stored or transmitted.
* **Storage Scope:** Credentials, preferences, and audit logs remain inside `chrome.storage.local` and `chrome.storage.sync` (Chrome Sync, if enabled by you in your Google Chrome browser). Biometric credential IDs (`biometricCredentialId`) and `intruderAttempts` are stored exclusively in `chrome.storage.local`.
* **Retention:** Local data remains on your device until you clear it, update your credentials, or uninstall the Extension. PRO license activation records on `ahmadblogs.com` are retained only as long as necessary to support your active license and customer support requests, or until you request deletion by contacting us.

---

## 6. User Control, Access, and Deletion Rights

You are always in full control of your data:
* **Update or Remove Credentials:** Change your password, hint, security question, Auto-Reset timer, Panic Decoy text, or disable Fingerprint / Touch ID unlock anytime in the Extension Settings page.
* **Clear Logs & Domain Rules:** Clear your local Security Audit Log, Intruder Alerts, or Protected Domains anytime in the Extension popup or Settings.
* **Complete Local Deletion:** Uninstalling the Extension from `chrome://extensions` immediately removes all local extension storage from your device.
* **License / Email Deletion Request:** To request deletion of any PRO license activation record (`customerEmail` / `deviceId`) stored on `ahmadblogs.com`, email `saahmed311@gmail.com`.

---

## 7. Compliance with Chrome Web Store User Data Policy & Limited Use

The use of information received from Google APIs and Chrome extension APIs adheres strictly to the **Chrome Web Store User Data Policy**, including the **Limited Use** requirements:
* Data is used solely to provide and improve the single purpose of **Google Chrome Profile Lock** (browser profile security and privacy).
* Data is never transferred to third parties except as necessary to verify your PRO license with our first-party server (`ahmadblogs.com`) or as required by law.
* Data is never used for personalized advertising, creditworthiness, or lending.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy when new features or policy requirements are introduced. Any updates will be published on `https://www.ahmadblogs.com/privacy-policy` with a revised **Last Updated** date.

---

## 9. Contact Us

If you have any questions, privacy concerns, or data deletion requests, please contact the developer:
* **Developer:** Sana Ahmad
* **Website:** https://www.ahmadblogs.com
* **Email:** saahmed311@gmail.com
