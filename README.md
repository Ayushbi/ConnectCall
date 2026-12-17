# ConnectCall – Flutter Audio Calling & Contacts App

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![State Management](https://img.shields.io/badge/State_Management-Riverpod-00A8E8)
![Real-Time](https://img.shields.io/badge/WebRTC-Peer--to--Peer-333333?logo=webrtc&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Firebase_Firestore-FFCA28?logo=firebase&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Android_%7C_iOS-3DDC84?logo=android&logoColor=white)

A cross-platform Flutter calling and contacts application built with Riverpod, Firebase Cloud Firestore, and `flutter_webrtc` for peer-to-peer audio communication.

---
## Live Proof (APK & Source)
- **Android Release APK:** [Download Latest APK (GitHub Releases)](https://github.com/Ayushbi/ConnectCall/releases/tag/v1.0.0)
- **Source Code:** [GitHub Repository](https://github.com/Ayushbi/ConnectCall)
<!-- - **20-Second App Walkthrough:** [Watch Demo](<demo-url>) -->

## App Screenshots

| Login | Contacts | Dialer |
| :---: | :---: | :---: |
| <img src="images/login.jpg" width="220" alt="Login" /> | <img src="images/contact_screen.jpg" width="220" alt="Contacts" /> | <img src="images/dialer.jpg" width="220" alt="Dialer" /> |

| Active Call | Call History | Settings |
| :---: | :---: | :---: |
| <img src="images/calling_screen.jpg" width="220" alt="Active Call" /> | <img src="images/call_history.jpg" width="220" alt="Call History" /> | <img src="images/settings.jpg" width="220" alt="Settings" /> |

---
## Core Features
- **Peer-to-Peer Audio Calling:** Real-time audio calls powered by `flutter_webrtc` with local and remote audio streams.
- **Registration Check & Invite Sharing:** Checks whether a selected contact is registered on ConnectCall; if not, allows sending an invite link directly using `share_plus`.
- **Firestore Signaling Flow:** Exchanges WebRTC session descriptions (SDP offer/answer) and ICE candidates in real time through Firebase Cloud Firestore.
- **Contacts Management:** Browse and select contacts cleanly to initiate calls and manage call sessions.
- **Call Controls:** Support for essential in-call actions such as audio mute/unmute, speaker toggle, and ending calls cleanly.
- **Reactive State Management:** Manages active call state, contact lists, and signaling streams using Riverpod (`flutter_riverpod`).

## Tech Stack & Keywords
- **Framework & Language:** Flutter, Dart (Cross-Platform Mobile Development)
- **State Management:** Riverpod (`flutter_riverpod`)
- **Real-Time Communication:** `flutter_webrtc` (Peer-to-Peer Audio, SDP, ICE Candidates)
- **Backend & Signaling:** Firebase Cloud Firestore
- **Sharing & Utilities:** `share_plus` (Invite link sharing)
- **Tooling & Deployment:** Git, Android Studio, GitHub Releases (Android Release APK)

---

## Architecture & Engineering Highlights
- **State & Separation of Concerns:** Kept WebRTC peer connection logic, Firestore signaling streams, and UI screens separated using Riverpod providers for cleaner state updates across call screens.
- **Signaling & Connection Lifecycle:** Coordinated offer/answer negotiation and ICE candidate exchange through Cloud Firestore so callers and callees establish peer-to-peer audio connections reliably.
- **Contact Verification & Onboarding Flow:** Checked contact registration status against Firestore before starting a call, falling back cleanly to a native share sheet invite (`share_plus`) for unregistered users.
- **Resource Cleanup & Edge Cases:** Properly disposed local/remote media tracks and peer connections on hang-up to avoid memory leaks and stuck microphone sessions.


## Project Structure
```text
lib/
├── controller/     # Controls overall call flow and state transitions
├── models/         # Contact, user, and call/signaling data models
├── navigator/      # App routing and navigation helpers
├── screens/        # Contacts list, dialer/incoming call, and active audio call screens
├── services/       # WebRTC peer connection, Firestore signaling, and share_plus invite services
├── utilities/      # Helper functions, constants, and shared utilities
├── common_button.dart # Reusable custom button widget
└── main.dart       # App entry point and ProviderScope setup
```
### What's New in v1.1.0
- Added mandatory email verification before login using Firebase Authentication (`sendEmailVerification`).
- Added a "Forgot Password?" flow to send password reset links directly from the login screen (`sendPasswordResetEmail`).
- Updated auth handling to reload user status and sign out unverified sessions automatically.
