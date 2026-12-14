# Android Overlay Attack – Proof of Concept (PoC)

A simple Android security testing application that demonstrates how an external application can display an overlay screen on top of another running application.

## Overview

This PoC monitors a user-selected Android application and displays a clearly labelled test overlay when the target application is launched.

It demonstrates how malicious applications could abuse Android's **Display over other apps** functionality to imitate legitimate application screens and potentially trick users into disclosing sensitive information.

## Features

- Monitor a selected installed Android application.
- Select applications from the installed-app list or enter a package name manually.
- Display a custom overlay when the target application is launched.
- Manually close the overlay.
- Start and stop monitoring.

## Requirements

- Android 8.0 (API 26) or later.
- Usage Access permission.
- Display over other apps permission.

## Installation & Usage

1. Download and install the APK on an Android test device.
2. Grant the requested Usage Access permission.
3. Grant Display over other apps permission.
4. Select an installed application or enter its package name.
5. Tap **Start Monitoring**.
6. Launch the selected application to trigger the test overlay.
7. Close the overlay or stop monitoring when finished.

## Security Relevance

This PoC demonstrates a potential mobile phishing technique in which an external application displays deceptive content over a legitimate application.

Android developers should consider implementing overlay protection, obscured-touch detection and additional safeguards around sensitive authentication and payment operations.

## Disclaimer

This tool is intended strictly for authorized security testing, educational demonstrations and mobile application security research.

Use only on devices and applications for which you have explicit permission. This project does not collect credentials or transmit user information.

**For security research and educational purposes only.**
