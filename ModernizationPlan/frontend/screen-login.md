# Login Screen — Frontend Implementation Document

> Original: Login.xaml / Login.xaml.vb (225 LOC, High complexity) | Bounded Context: Identity & Access Management

---

## 1. Screen Overview

| Property | Value |
|----------|-------|
| **Original Component** | Login.xaml / Login.xaml.vb |
| **Original LOC** | 225 (code-behind) + 372 (XAML) |
| **Complexity** | High — state machine with camera lifecycle, auth flow, PIN entry |
| **Bounded Context** | Identity & Access Management |
| **Maps to Service** | Identity & Access Service |
| **Route** | `/login` (unauthenticated route) |

---

## 2. UI Layout & Components

### 2.1 Layout Structure
```
┌─────────────────────────────────────────┐
│           CARREL LOGO / TITLE           │
├─────────────────────────────────────────┤
│                                         │
│    ┌─────────────────────────┐          │
│    │                         │          │
│    │    CAMERA PREVIEW       │          │
│    │    (QR Scanner)         │          │
│    │                         │          │
│    └─────────────────────────┘          │
│                                         │
│    ┌─────────────────────────┐          │
│    │  ● ● ● ● ● ●          │  ← PIN   │
│    │  (dot indicators)       │  dots    │
│    │                         │          │
│    │  [1] [2] [3]           │          │
│    │  [4] [5] [6]           │  ← Number│
│    │  [7] [8] [9]           │    Pad   │
│    │      [0]               │          │
│    └─────────────────────────┘          │
│                                         │
│    ┌─────────────────────────┐          │
│    │  Status Message Area    │          │
│    └─────────────────────────┘          │
└─────────────────────────────────────────┘
```

### 2.2 Design Specifications
- **Theme:** Material Design — Amber primary, Roboto font, font size 13
- **Camera Preview:** Replaces AForge webcam with browser MediaDevices API + html5-qrcode library
- **PIN Entry:** 6 dot indicators (upgraded from 4), number pad buttons 0-9
- **Status Messages:** Inline (replacing MsgBox) — success green, error red, info amber
- **Animation:** Text slide on successful QR scan (replacing WPF Storyboard 'moveText')
- **Audio:** Web Audio API beep on successful QR scan (replacing ScannerBeep.wav)

---

## 3. Component Architecture

```
LoginPage (container)
├── QrScannerComponent
│   ├── Camera permission request
│   ├── Video preview element
│   └── QR decode callback (html5-qrcode)
├── PinEntryComponent
│   ├── DotIndicators (6 dots, filled on input)
│   └── NumberPad (buttons 0-9, clear, backspace)
├── StatusMessageComponent
│   ├── Error messages (red background)
│   ├── Success messages (green)
│   └── Info messages (amber)
└── LoginPageStyles (Material Design theming)
```

### 3.1 State Management (Local — no global state needed)

```typescript
interface LoginState {
  phase: 'SCANNING' | 'PIN_ENTRY' | 'AUTHENTICATING' | 'ERROR';
  qrData: { uid: string; name: string } | null;
  pin: string;
  pinDots: boolean[];  // [false, false, false, false, false, false]
  errorMessage: string | null;
  errorType: 'INVALID_CARD' | 'ADMIN_NOT_FOUND' | 'WRONG_PIN' | null;
  isLoading: boolean;
}
```

---

## 4. User Flow & State Machine (Preserved from Login.xaml.vb)

### State: SCANNING
1. Camera active, QR scanner running continuously
2. QR decoded → validate contains 'ADM' prefix
3. If no 'ADM' prefix → show "Invalid Card! Please scan an Admin card." (inline, not MsgBox)
4. If valid → deserialize JSON `{uid, name}` → send to API

### API Call: POST /api/v1/auth/login (step 1 — CheckUser equivalent)
```json
{ "qrData": { "uid": "ADM-001", "name": "TestAdmin" } }
```
- **Success (200):** Transition to PIN_ENTRY state, camera pauses, slide animation
- **Failure (401):** Show "Admin not found" with red background for 2 seconds, resume scanning

### State: PIN_ENTRY
1. Number pad active, dot indicators show progress
2. Each digit press → fill next dot indicator, append to PIN string
3. At 6 digits (upgraded from 4) → auto-submit

### API Call: POST /api/v1/auth/login (step 2 — MatchPin equivalent)
```json
{ "qrData": { "uid": "ADM-001", "name": "TestAdmin" }, "pin": "123456" }
```
- **Success (200):** Receive JWT + admin profile → store token → redirect to `/dashboard`
- **Failure (401):** Show "Wrong PIN!" → clear all dots and PIN string → stay in PIN_ENTRY
- **Failure (423):** Show "Account locked. Try again in X minutes."

### State: AUTHENTICATED
- JWT stored in httpOnly cookie (preferred) or secure localStorage
- React Router navigates to `/dashboard`

---

## 5. API Integration

| API Call | When | Endpoint | Purpose |
|----------|------|----------|---------|
| CheckUser + VerifyPin | QR scanned + PIN complete | POST /api/v1/auth/login | Combined auth (QR data + PIN) |

**Token Storage:** httpOnly secure cookie set by API response header (Set-Cookie) for XSS protection.

---

## 6. Audio Integration

| Original | Modernized |
|----------|-----------|
| `My.Computer.Audio.Play(ScannerBeep.wav, AudioPlayMode.Background)` | Web Audio API: `new Audio('/assets/scanner-beep.mp3').play()` on successful QR decode |

---

## 7. Responsive Design
- Desktop: Centered card layout (max-width 500px)
- Tablet/Mobile: Full-width card, larger number pad buttons for touch

---

## 8. Accessibility
- Number pad buttons have `aria-label` for screen readers
- Camera status announced via `aria-live` region
- Error messages use `role="alert"`
- Keyboard navigation support for number pad (Tab + Enter)

---

## 9. Error Handling

| Original Pattern | New Pattern |
|-----------------|-------------|
| `MsgBox("Invalid Card!")` | Inline StatusMessage with red background, auto-dismiss after 3s |
| `MsgBox("Wrong Pin!")` | Inline StatusMessage, PIN auto-cleared |
| Background = OrangeRed for "Admin not found" | CSS class with red background, 2s duration (preserved timing) |
| Camera not found exception | "Camera permission required" message with fallback instructions |
| Network error | "Connection error. Please check your network." with retry button |

---

> **Next:** [Dashboard Screen](./screen-dashboard.md)

*Generated by AI-Assisted Frontend Design*
