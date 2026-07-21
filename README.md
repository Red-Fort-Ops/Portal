# Red Fort Ops Office — Desktop & Mobile Workspace

![License: Proprietary](https://img.shields.io/badge/License-Proprietary%20%2F%20All%20Rights%20Reserved-red)
![Platform: Windows x64](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-blue)
![Build: Native Desktop](https://img.shields.io/badge/Build-Tauri%20v2%20%2B%20Rust-success)

Official enterprise application suite for **Red Fort Ops Limited**. This software provides unbreakable real-time time tracking, project management, and team collaboration natively across Windows desktop and Android mobile devices.

---

## 🔒 Important Legal Notice

**Copyright (c) 2026 Red Fort Ops Limited. All Rights Reserved.**

This repository and its associated release binaries contain proprietary software developed for the exclusive use of Red Fort Ops Limited employees and authorized contractors. Unauthorized copying, decompilation, reverse engineering, redistribution, or modification of any part of this application is strictly prohibited by law.

---

## 💻 System Requirements

### Desktop Application

* **Operating System:** Windows 10 (64-bit) or Windows 11
* **Memory:** 4 GB RAM minimum (8 GB recommended)
* **Network:** An active internet connection is required for real-time Firebase cloud synchronization.

### Mobile Application

* **Operating System:** Android 8.0 (Oreo) or higher
* **Storage:** ~15 MB free space
* **Network:** An active internet connection is required for real-time Firebase cloud synchronization.

---

## 📥 Installation Guide

### 1. Windows Desktop Installation

1. **Download the Setup File:**
Navigate to the [Releases page](../../releases/latest) of this repository and download the latest installer (e.g., `Red_Fort_Ops_2.0.0_x64-setup.exe` or `.msi`).
2. **Run the Installer:**
Double-click the downloaded file to launch the installation wizard.
3. **Handling Windows Defender SmartScreen:**
Because this is an internally distributed enterprise application lacking a commercial EV code-signing certificate, Windows Defender SmartScreen may display a **"Windows protected your PC"** or **"Unknown Publisher"** warning.
* Click the **More info** link.
* Click the **Run anyway** button to complete the installation.


4. **Launch the Workspace:**
Once installed, open **Red Fort Ops** from your Windows Start Menu or Desktop shortcut.

### 2. Android Mobile Installation

1. **Download the APK:**
Navigate to the [Releases page](../../releases/latest) from your mobile browser and download `Red.Fort.Ops_1.0.0_android.apk`.
2. **Open the Package:**
Tap the downloaded APK file in your notification panel or file manager to start the installation.
3. **Handling Installation Security Warnings:**
Since this is an internal enterprise application distributed outside the Google Play Store, your device or Google Play Protect may display a blocking prompt or security warning.
* Tap on **More details** (or **More info**).
* Tap on **Install anyway** (or **Anyway**) to proceed with the setup.


4. **Launch the Mobile Companion:**
Open the app from your app drawer. *Note: As a lightweight companion client interfacing with the backend web infrastructure, its version lifecycle operates independently from the desktop environment.*

---

## ⚙️ How to Use the Workspace

### 1. The Desktop Taskbar Widget

Upon authentication, the desktop application docks itself directly above your Windows taskbar as a lightweight, floating 280px timer widget. It remains locked on top of other windows to ensure seamless session monitoring.

* **Clock In / Resume:** Starts or resumes your live PKT server timer.
* **Pause (Break):** Temporarily pauses your session (e.g., during lunch or step-aways).
* **End Session:** Closes your daily log and marks your profile offline.

### 2. The Main Portal Dashboard

Clicking the red brand icon on the floating widget expands the full portal window. Here you can access:

* **Project Board:** Track assigned tasks, deadlines, and deliverables.
* **Team Chat:** Participate in group discussions or send direct messages to colleagues.
* **Notice Board:** Read official company announcements and policy updates.
* **My Timesheet:** Review your aggregated daily and monthly working hours.

*Tip: Clicking the Close **(X)** button on the portal window simply minimizes it back into your taskbar widget without ending your active work session.*

### 3. Native OS Notifications

Incoming direct messages and critical team alerts will natively trigger system toast notifications on Windows platform. Tapping or clicking any notification will automatically open the active chat cabin.

---

## 🛡️ Public Document Verification

External agencies, banks, or clients verifying employee offer letters and official documentation do not need to install this software.

Please direct external parties to use our public web browser verification tool:

* **Portal URL:** [office.redfortops.dev](https://office.redfortops.dev) -> **Verify Employee Document**
* **Requirement:** The unique 12-character Verification Hash printed at the bottom of the official document.

---

## 🆘 Support & Troubleshooting

If you experience network disconnection overlays, login freezes, or installation errors:

1. Ensure your local internet connection is active and not restricted by a firewall blocking Firebase Cloud services.
2. If the UI freezes, right-click the desktop taskbar icon or use the widget settings menu to restart the application.
3. For account lockouts, mobile installation hurdles, or password resets, contact the Red Fort Ops Administration team directly at **ops[at]redfortops.dev**.
