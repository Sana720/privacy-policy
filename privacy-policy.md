# Privacy Policy for Google Chrome Profile Lock

**Last Updated:** August 14, 2026

## 1. Overview
This Privacy Policy outlines how **Google Chrome Profile Lock** ("Extension", "we", "our") handles user information when you use our browser extension. We are committed to maintaining maximum transparency and safeguarding your privacy.

Our core design principle is **Local-First Privacy**: the extension operates almost entirely on your local device without transferring personal data to external servers.

---

## 2. Information We Collect and Process

### A. Information Stored Locally on Your Device (`chrome.storage`)
To provide password protection and profile locking, the extension stores the following items locally in your browser:
* **Authentication Credentials:** 
  * Password hashes (generated locally using secure cryptographic `SHA-256` hashing).
  * Password hint (plain text provided voluntarily by the user).
  * Security recovery question and hashed security answer (`SHA-256`).
* **Extension Preferences:** 
  * Lock status (`isLocked`), auto-lock timeout duration, selected visual theme, and list of user-configured protected web domains.
* **Local Audit & Security Logs:** 
  * Timestamped local security logs (e.g. failed login attempts, password updates, or manual lock events) stored exclusively on your device.
* **Local Diagnostic Counters:** 
  * Extension installation timestamp and total unlock count stored locally to manage user preferences and internal state.

### B. Information Processed via External Services (PRO License Verification)
If you choose to purchase or activate a **PRO License**, the extension connects to Gumroad (`https://api.gumroad.com/v2/licenses/verify`):
* **Data Transmitted:** License key entered by the user and extension product identifier.
* **Data Received:** License key validity, subscription status, and product tier.
* **Purpose:** Exclusively to verify your purchase and grant access to PRO features. No personal credentials or browsing activity are ever sent to Gumroad or any other third party.

---

## 3. How We Use Your Information

We use the collected local data strictly for the following purposes:
* To authenticate you when unlocking your Chrome browser profile.
* To automatically lock your browser based on configured inactivity timers.
* To protect designated web domains based on your custom rules.
* To verify your PRO license status.

---

## 4. Data Sharing, Selling, and Disclosure

* **No Selling of User Data:** We **DO NOT** sell, rent, trade, or monetize your personal data, credentials, browsing activity, or usage history to any third party, broker, or advertiser under any circumstances.
* **No Telemetry or Tracking:** We do not collect, track, or record your web browsing history, web pages visited, IP address, or personal identifier details.
* **No Third-Party Analytics:** We do not embed external tracking libraries (such as Google Analytics or Mixpanel).

---

## 5. Data Storage, Security, and Retention

* **Storage Location:** All passwords, security questions, settings, and logs reside exclusively within Chrome's local storage (`chrome.storage.sync` and `chrome.storage.local`).
* **Encryption:** Passwords and security answers are hashed using standard cryptographic functions (`SHA-256`) prior to storage. Plain-text passwords are never stored.
* **Retention:** Data remains stored on your device until you modify your settings, reset the extension, or uninstall the extension.

---

## 6. Data Control and Deletion (User Rights)

You retain complete control over your data:
* **Modifying Data:** You can update or change your password, hint, security question, and protected domains at any time through the Extension Options page.
* **Deleting Data:** You can clear all data instantly by uninstalling the extension from your browser (`chrome://extensions`) or by clearing browser extension storage data.

---

## 7. Compliance with Web Store Policies

This Privacy Policy complies fully with the **Google Chrome Web Store User Data Privacy Policy**, including the **Limited Use** requirements.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy periodically. Any revisions will be published with an updated "Last Updated" date at the top of this document.

---

## 9. Contact Us

If you have any questions, feedback, or concerns regarding this Privacy Policy, please contact us at:
* **Email:** saahmed311@gmail.com
