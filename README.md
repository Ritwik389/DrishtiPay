<div align="center">

<img src="assets/icon.png" alt="DrishtiPay logo: an eye with a QR code as its iris" width="170" />

# DrishtiPay

**Voice-first UPI payments for the visually impaired**

*Scan, speak, draw, done. No need to see the screen.*

<br/>

![Flutter](https://img.shields.io/badge/Flutter-475569?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-475569?style=flat-square&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-5B7A99?style=flat-square)
![Google ML Kit](https://img.shields.io/badge/Google_ML_Kit-5B7A99?style=flat-square&logo=google&logoColor=white)
![Android | iOS](https://img.shields.io/badge/Android_%7C_iOS-6B8E7F?style=flat-square)

[The Problem](#the-problem) ·
[How It Works](#how-it-works) ·
[Features](#features) ·
[Getting Started](#getting-started) ·
[Using the App](#using-the-app) ·
[Roadmap](#roadmap)

</div>

---

## The Problem

UPI made payments instant for everyone **who can see the screen**. For visually impaired users, every step is a barrier:

| Barrier | What happens today |
|:--|:--|
| **QR codes need precise aiming** | There is no feedback on whether the camera is pointed at the code |
| **Details must be read visually** | Payee name, UPI ID and amount are shown, not spoken |
| **PINs are typed on a visual keypad** | Users often hand their phone to a stranger and give away their PIN |

The result is lost independence, lost privacy and a real risk of fraud.

## The Solution

DrishtiPay is a **voice-first payment flow built into the wallet**. Saying *"DrishtiPay"* turns the payment into a guided conversation that combines **voice**, **haptics** and **simple gestures**, so the user can pay on their own, privately.

> **Drishti** (दृष्टि) is Hindi for *vision*.

---

## How It Works

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    A["Say<br/>'DrishtiPay'"] --> B{"QR or<br/>UPI ID?"}
    B -->|QR| C["Scan QR<br/><i>haptic pulses</i>"]
    B -->|UPI ID| D["Speak number<br/>or UPI ID"]
    C --> E["Speak amount<br/><i>read back + confirm</i>"]
    D -->|"read back + confirm"| E
    E --> F["Draw PIN<br/>+ biometrics"]
    F --> G["Spoken<br/>confirmation"]
```

1. **Activate.** Say *"DrishtiPay"* on the wallet home screen, or press **Open DrishtiPay**.
2. **Choose.** Say *"QR"* or *"UPI"*.
3. **Pay to.** Scan a QR code (the app reads out the merchant's name) or speak a mobile number or UPI ID.
4. **Amount.** Say it. DrishtiPay repeats it back and waits for *"confirm"*.
5. **Authenticate.** Draw your 4-digit PIN with your finger, then use your fingerprint or face.
6. **Done.** *"Payment of 500 rupees to Sharma Grocery successful."*

---

## Features

<table>
<tr>
<td width="50%" valign="top">

#### Voice conversation
- Wake phrase with fuzzy matching for common mis-hearings
- Understands spoken digits, including homophones like *"won"* and *"ate"*
- Turns *"rahul at okaxis"* into `rahul@okaxis`
- Say **"back"** to return to the previous screen

</td>
<td width="50%" valign="top">

#### Speech written for the ear
- Phone numbers are read **digit by digit**
- `@` is spoken as *"at"*, and U.P.I. is spelled out
- Indian English (`en-IN`) voice
- The app never listens while it is speaking

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Haptic feedback
- A gentle pulse every 2 seconds while searching for a QR code
- A long vibration when the code is found
- A short vibration for each accepted PIN digit
- A long vibration when the payment succeeds

</td>
<td width="50%" valign="top">

#### Private PIN entry
- **Draw** each digit instead of speaking it aloud
- The app says *how many* digits were accepted, never *which* ones
- Handwriting is recognised **on the device** by ML Kit Digital Ink
- Then a fingerprint or face check

</td>
</tr>
</table>

---

## Accessibility by Design

| Principle | How DrishtiPay applies it |
|:--|:--|
| **Confirm before commit** | The recipient and the amount are read back and need an explicit *"confirm"* before the payment continues |
| **More than one way in** | Key steps work by **voice**, **gesture** or **on-screen button**, for noisy streets, hand tremors and sighted helpers |
| **Errors that guide** | Instead of "invalid input", the app says *"Please say the amount clearly like 100 or 500"* |
| **High contrast, large targets** | Black and yellow screens, text up to 110px, and large tap areas |
| **Turn-taking** | The microphone pauses while the app speaks, so it never mistakes its own voice for the user |
| **Clean sessions** | Payment details are reset every time DrishtiPay is activated |

---

## Tech Stack

| Layer | Technology |
|:--|:--|
| **Framework** | Flutter · Dart |
| **State** | Riverpod |
| **Speech** | `speech_to_text` (speech recognition) · `flutter_tts` (text-to-speech) |
| **QR scanning** | `mobile_scanner` (Google ML Kit) |
| **Handwritten PIN** | Google ML Kit Digital Ink Recognition |
| **Device APIs** | `vibration` · `local_auth` (biometrics) |

<details>
<summary><b>Project structure</b></summary>

```
lib/
├── main.dart                        # App entry and routes
├── providers/
│   └── accessibility_provider.dart  # TTS, haptics, biometrics, payment state
├── screens/
│   ├── standard_wallet_screen.dart  # Wallet home + wake phrase
│   ├── input_selection_screen.dart  # "QR or UPI?"
│   ├── qr_scanner_screen.dart       # Camera + haptic feedback
│   ├── upi_id_screen.dart           # Spoken mobile number / UPI ID
│   ├── voice_amount_screen.dart     # Spoken amount + confirmation
│   ├── pin_canvas_screen.dart       # Handwritten PIN + biometrics
│   └── success_screen.dart          # Spoken receipt
├── services/
│   └── app_speech_recognizer.dart   # Speech recognition wrapper
├── utils/
│   ├── upi_voice_parser.dart        # Speech → mobile number / UPI ID
│   ├── upi_validation.dart          # Indian mobile + UPI ID rules
│   └── voice_back.dart              # "Back" voice command
└── widgets/
    └── accessible_layout.dart       # Shared gestures (swipe, double tap)
```

</details>

---

## Getting Started

**Prerequisites**
- [Flutter SDK](https://docs.flutter.dev/get-started/install) with **Dart 3.11 or newer**
- A **physical Android or iOS phone** is recommended, since the app uses the microphone, camera and vibration
- An internet connection on the first PIN entry, to download the handwriting model once

**Install and run**

```bash
git clone https://github.com/Ritwik389/DrishtiPay.git
cd DrishtiPay
flutter pub get
flutter run
```

**Run the tests**

```bash
flutter test
```

---

## Using the App

<table>
<tr>
<td valign="top">

#### Voice commands

| Say | To |
|:--|:--|
| *"DrishtiPay"* | Activate from home |
| *"QR"* / *"scan"* | Open the scanner |
| *"UPI"* / *"mobile number"* | Enter a payee by voice |
| *"98765 43210"* | Give a mobile number |
| *"name at bank"* | Give a UPI ID |
| *"500"* | Set the amount |
| *"confirm"* | Accept what was read back |
| *"back"* | Go to the previous screen |

</td>
<td valign="top">

#### Gestures

| Gesture | Action |
|:--|:--|
| **Swipe right** | Confirm / continue |
| **Swipe left** | Go back |
| **Double tap** | Repeat the prompt / listen again |
| **Tap anywhere** (home) | Restart listening |

</td>
</tr>
</table>

---

## Roadmap

- [ ] **Directional QR guidance**: *"move left"*, *"move closer"*, using the QR code's position in the camera frame
- [ ] **Multilingual voice**: Hindi and other Indian languages via Bhashini
- [ ] **Offline voice**: on-device speech recognition and wake-word detection
- [ ] **Screen reader integration**: work hand in hand with TalkBack and VoiceOver
- [ ] **Hardware activation**: start DrishtiPay with a button press
- [ ] **Bank integration**: connect to a UPI payment service provider

---

<div align="center">

**Team Pikachu · DTU (Batch of 2029)**

Ritwik Jain · Ananya Mittal · Aarna Gupta

<br/>

*DrishtiPay bridges the last-mile accessibility gap in UPI.*

</div>
