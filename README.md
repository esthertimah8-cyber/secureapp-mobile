# SecureApp Mobile — Enterprise Mobile Security & Access Portal

> **Tim's Manufacturing Ltd.**  
> *"Innovation • Quality • Excellence"*

This repository contains the mobile-recreated version of the **SecureApp** enterprise access and authentication system. It has been transformed from a desktop web portal into a touch-first, mobile-optimized application ready for deployment on **Firebase** (Hosting + Cloud Functions) and execution on **Android and iOS mobile devices** (as an installable Progressive Web App or native Capacitor APK/IPA).

---

## 📱 Quick Start: Running on a Mobile Device

You can test and run this mobile application on your physical smartphone or mobile emulator right away.

### Option A: Local Mobile Device Testing via Wi-Fi (Fastest)

1. Open your terminal in this project directory:
   ```bash
   cd C:\Users\REV\.gemini\antigravity\scratch\secureapp-mobile
   ```
2. Start the local mobile server:
   ```bash
   npm start
   ```
   *The server binds to `0.0.0.0:3000` to allow local network connections.*

3. Find your computer's local IPv4 address:
   - On Windows: Run `ipconfig` (e.g. `192.168.1.50`)
   - On macOS/Linux: Run `ifconfig` or `ip a`

4. Connect your mobile phone to the **same Wi-Fi network** as your computer.

5. On your phone's browser (Safari on iPhone, Chrome on Android), navigate to:
   ```
   http://<YOUR-COMPUTER-IP>:3000
   ```
   *(Example: `http://192.168.1.50:3000`)*

---

## 🔥 Deploying to Firebase

This project is configured with `firebase.json`, `.firebaserc`, and serverless Firebase Cloud Functions in `functions/`.

### 1. Prerequisites
Install the Firebase CLI and login to your Google account:
```bash
npm install -g firebase-tools
firebase login
```

### 2. Connect Your Firebase Project
Link your Firebase project ID (replace `YOUR_FIREBASE_PROJECT_ID` with your project id from [Firebase Console](https://console.firebase.google.com)):
```bash
firebase use --add YOUR_FIREBASE_PROJECT_ID
```
*(Or edit `.firebaserc` directly)*

### 3. Deploy to Firebase

#### Full Deployment (Hosting + Cloud Functions API):
```bash
firebase deploy
```

#### Fast Hosting Deployment (Mobile Web App / PWA):
If you just want the fast global CDN mobile web app deployed immediately (on the free Firebase Spark plan without billing setup):
```bash
firebase deploy --only hosting
```
The CLI will output your live public URL:
```
✔  Deploy complete!
Hosting URL: https://<YOUR_FIREBASE_PROJECT_ID>.web.app
```

Open this URL on your mobile phone!

---

## 📲 How to Install & Run on Mobile Devices

### 1. Progressive Web App (PWA) — Zero App Store Needed

#### On Android (Google Chrome):
1. Open your deployed Firebase URL (`https://<project-id>.web.app`) in **Chrome**.
2. An **"Install SecureApp"** banner will automatically appear at the bottom. Tap **Install**.
   *(Or tap the 3-dots menu in Chrome → tap **"Install app"** or **"Add to Home screen"**)*.
3. The app is now installed on your home screen and app drawer with the native SecureApp shield icon.
4. When opened, it runs in full-screen standalone mode without any browser URL bar or navigation controls.

#### On iOS / iPhone (Apple Safari):
1. Open your deployed Firebase URL in **Safari**.
2. Tap the **Share** button (the square with an arrow pointing up at the bottom).
3. Scroll down and tap **"Add to Home Screen"**.
4. Tap **Add**.
5. Launch SecureApp from your home screen. It runs as a native iOS app with notch and safe-area inset support!

---

### 2. Native Android APK via Capacitor

If you want a native `.apk` package to install directly on Android phones or distribute via enterprise MDM:

1. Install dependencies:
   ```bash
   npm install
   ```
2. Initialize and open Android Studio:
   ```bash
   npx cap add android
   npx cap open android
   ```
3. In Android Studio, click **Run 'app'** with your Android device connected via USB (with USB Debugging enabled) or use the Android Virtual Device (AVD) emulator.
4. To build a standalone APK: In Android Studio, go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

---

## 🧪 Preloaded Test Accounts for Fast Demonstration

For effortless mobile testing, tap any of the quick-fill chips on the sign-in screen:

| Role | Email | Password | Permissions & Scope |
| :--- | :--- | :--- | :--- |
| **Super Admin** | `admin@example.com` | `Admin123!@#` | Full system access: Users, Roles, Sales & Stock, Audit Logs, Backups |
| **Marketing Manager** | `marketing@tim-mfg.com` | `Marketing123!@#` | Scoped access: Manage standard users in Marketing department only |
| **IT Manager** | `it@tim-mfg.com` | `ITManager123!@#` | Scoped access: Manage standard users in IT department only |
| **Standard User** | `esthertimah8@gmail.com` | `User123!@#` | Personal Dashboard, Profile, TOTP Authenticator setup, Recovery codes |

*Verification Code Note:* For two-factor verification during testing, enter `123456` or tap the active on-screen verification badge.

---

## 📋 Comprehensive Feature Comparison

Here is the exact breakdown of all features added, removed, and modified during the recreation:

### 1. Features Added 🚀
1. **Mobile-First Touch Navigation (Bottom Navigation Bar)**:
   - Added an ergonomic bottom tab bar (`Home`, `Users`, `Sales`, `Security`, `Profile`) positioned within natural thumb reach.
   - Dynamic visibility based on the user's role (Super Admin, Dept Manager, or Standard User).
2. **Progressive Web App (PWA) Engine**:
   - `manifest.webmanifest` with responsive icons (`192x192`, `512x512`), portrait orientation, and theme color `#172b45`.
   - `sw.js` Service Worker implementing intelligent asset caching and offline resilience.
   - Smart mobile install prompt banner with one-tap installation.
3. **Capacitor Native Mobile Bridge (`capacitor.config.json`)**:
   - Out-of-the-box configuration enabling compilation to native Android (`.apk`) and iOS (`.ipa`) applications.
4. **Touch-Friendly Bottom Modal Sheets**:
   - Modal action sheets for **Add User**, **Edit User**, **Record Sale**, **Add Product**, and **Restock Product** that slide smoothly from the bottom of mobile screens.
5. **Mobile Quick-Fill Test Chips**:
   - One-tap credential fillers on the login screen to switch effortlessly between Super Admin, Marketing, IT, and Standard User roles on mobile screens.
6. **Mobile Web Share API**:
   - One-tap button to share emergency 2FA recovery codes or sales summaries directly to mobile native apps (WhatsApp, Slack, Apple Notes, Mail).
7. **Mobile PIN / Screen Lock Simulation**:
   - Added a device-level 4-digit PIN toggle under Security settings for quick access on mobile devices.
8. **Live Mobile Toast System**:
   - Replaced fixed desktop notices with non-intrusive floating toasts with slide animations and auto-dismissal.
9. **Firebase Hosting & Functions Architecture**:
   - `firebase.json`, `.firebaserc`, and `functions/index.js` enabling single-command global deployment (`firebase deploy`).
10. **Dual-Mode Hybrid Client Engine**:
    - Automatic offline/Hosting-only fallback engine using LocalStorage, allowing the entire application to be 100% interactive even prior to backend database configuration.

---

### 2. Features Removed ❌
1. **Fixed Desktop Sidebar Layout**:
   - Removed the 250px fixed left desktop navigation rail that took up over 70% of mobile phone screens.
2. **Unwieldy Multi-Column Desktop Tables**:
   - Removed horizontal 6-column to 8-column tabular layouts (`.admin-users-table`, `sales-table`) that caused excessive horizontal scrolling and clipped text on mobile viewports.
3. **Obsolete PHP Files & Composer Artifacts**:
   - Removed legacy PHP files (`config.php`, `db.php`, `otp_debug.php`) and heavy `vendor/` directories which are incompatible with Firebase serverless hosting and modern mobile runtimes.
4. **Mandatory AWS S3 Cloud Dependency**:
   - Removed strict AWS SDK S3 IAM credential dependencies, replacing backup creation with mobile-compatible encrypted downloads and Firebase Cloud Storage integration.
5. **Cookie-Only Strict Session Lockout**:
   - Removed strict cross-site cookie requirements that fail inside mobile webviews and PWA standalone windows, replacing them with resilient token-based mobile session storage.

---

### 3. Features Modified 🔄
1. **Directory & User Administration**:
   - Replaced wide tables with compact **User Cards**, top search input, filter chips (All, Super Admin, Marketing, IT, User), and an expandable action menu.
2. **Sales & Inventory Management**:
   - Redesigned into mobile inventory cards with visual stock indicators (green/amber/red), category chips, and segmented tabs (`Inventory`, `Sales Log`, `Deleted`).
   - Retained complete inventory logic: recording a sale locks and deducts stock; deleting soft-deletes and returns stock; restoring validates inventory before re-deducting.
3. **Two-Factor Authentication (2FA) Flow**:
   - Formatted inputs for mobile keyboards (`inputmode="numeric"`, `maxlength="6"`).
   - Added a QR code display scalable for mobile screens and a **"Copy Setup Key"** button so users can easily paste the key into the Google Authenticator app on the same phone.
4. **Audit Logs & Activity**:
   - Converted the desktop log table into an activity timeline with action badges, actor names, target accounts, and relative timestamps.
5. **Safe Area & Viewport Handling**:
   - Enhanced CSS with `env(safe-area-inset-top)` and `env(safe-area-inset-bottom)` to prevent content from overlapping the camera notch, dynamic island, or gesture bar on modern iPhone and Android devices.
