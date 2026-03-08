# 04 — Frontend Architecture

> Carrel Library Management System — Modern SPA Architecture

---

## 1. Technology Stack

| Layer | Technology | Replaces |
|-------|-----------|----------|
| **Framework** | React 18+ with TypeScript | WPF (.NET Framework 4.6.1) |
| **UI Library** | Material UI (MUI) v5 | MaterialDesignThemes 2.3.1 |
| **State Management** | React Context + React Query (TanStack Query) | Code-behind state |
| **Routing** | React Router v6 | Window navigation (StartUp→Login→DashBoard) |
| **QR Scanning** | html5-qrcode (browser MediaDevices API) | AForge + ZXing.NET |
| **QR Generation** | qrcode.react | QrGenerator.vb (ZXing.NET) |
| **HTTP Client** | Axios / Fetch API | ADO.NET SqlClient |
| **Build Tool** | Vite | MSBuild 15.0 |
| **Testing** | Vitest + React Testing Library | No tests (zero coverage) |

---

## 2. Application Shell Design

```
App (Root)
├── AuthProvider (JWT context, login state, route guards)
├── NotificationProvider (Snackbar/Toast system)
├── ThemeProvider (Material UI Amber theme)
└── Router
    ├── /login → LoginPage (unauthenticated)
    ├── /dashboard → DashboardPage (authenticated)
    │   ├── StatisticsPanel
    │   ├── QrScannerWidget
    │   ├── FabMenu
    │   ├── DialogManager
    │   │   ├── BookFormDialog
    │   │   ├── MemberFormDialog
    │   │   ├── ViewBookDialog
    │   │   ├── MemberPopupDialog
    │   │   ├── AdminPopupDialog
    │   │   ├── DeleteConfirmDialog
    │   │   ├── SemesterChangeDialog
    │   │   └── QrCardDialog
    │   └── NotificationSnackbar
    └── /* → 404 Page
```

---

## 3. Screen Documents Index

All 13 original UI components are mapped to modernized screen documents:

| # | Original Component | Screen Document | Bounded Context |
|---|-------------------|----------------|-----------------|
| 1 | StartUp.xaml | (Eliminated — replaced by SPA loading) | — |
| 2 | Login.xaml | [screen-login.md](./frontend/screen-login.md) | Identity & Access |
| 3 | DashBoard.xaml | [screen-dashboard.md](./frontend/screen-dashboard.md) | All (orchestration) |
| 4 | BookForm.xaml | [screen-book-form.md](./frontend/screen-book-form.md) | Catalog |
| 5 | ViewBook.xaml | [screen-view-book.md](./frontend/screen-view-book.md) | Catalog + Circulation |
| 6 | MemberForm.xaml | [screen-member-form.md](./frontend/screen-member-form.md) | Member |
| 7 | MemberPopup.xaml | [screen-member-popup.md](./frontend/screen-member-popup.md) | Member + Circulation |
| 8 | AdminForm.xaml | [screen-admin-form.md](./frontend/screen-admin-form.md) | Identity & Access |
| 9 | Adminpopup.xaml | [screen-admin-popup.md](./frontend/screen-admin-popup.md) | Identity & Access |
| 10 | ChangeSemDialog.xaml | [screen-semester-change.md](./frontend/screen-semester-change.md) | Academic Operations |
| 11 | Delete.xaml | [screen-delete-confirmation.md](./frontend/screen-delete-confirmation.md) | Shared |
| 12 | Card.xaml | [screen-qr-card-print.md](./frontend/screen-qr-card-print.md) | Shared |
| 13 | PrintPopup.xaml | [screen-qr-card-print.md](./frontend/screen-qr-card-print.md) | Shared (combined with Card) |

**All 13 original UI components covered ✅** (StartUp eliminated as SPA handles loading; Card + PrintPopup combined)

---

## 4. Shared Components

| Component | Used By | Purpose |
|-----------|---------|---------|
| QrScannerComponent | Login, Dashboard | Browser camera QR scanning |
| DeleteConfirmationDialog | ViewBook, MemberPopup | Reusable entity deletion |
| QrCardDisplay | AdminPopup, BookForm, MemberPopup | QR card generation + print |
| NotificationSnackbar | All screens | Toast notifications with actions |
| DialogManager | Dashboard | Modal dialog overlay management |

---

## 5. State Management Strategy

| State Type | Technology | Scope |
|-----------|-----------|-------|
| **Authentication** | React Context (AuthProvider) | Global — JWT, admin profile, role |
| **Server data** | React Query (TanStack Query) | Per-query — books, members, stats |
| **Dialog state** | React useState in Dashboard | Local — which dialog is open |
| **Form state** | React Hook Form | Local — form field values |
| **QR scanner** | React useState | Local — scanning/paused state |

---

## 6. Authentication Flow

1. User navigates to `/dashboard` → AuthGuard checks JWT
2. No valid JWT → redirect to `/login`
3. Login page: QR scan → PIN entry → receive JWT
4. JWT stored in httpOnly cookie (Set-Cookie from API)
5. All API calls include JWT via cookie (automatic)
6. Token refresh via `/api/v1/auth/refresh` before expiry
7. Logout: POST /api/v1/auth/logout → clear cookie → redirect /login
8. Route guards check role for protected routes (e.g., semester change → SUPER_ADMIN)

---

## 7. QR Scanning Modernization

| Original | Modernized |
|----------|-----------|
| AForge.Video.DirectShow (webcam capture) | navigator.mediaDevices.getUserMedia() |
| ZXing.NET (QR decode, created per 200ms tick) | html5-qrcode library (continuous scanning) |
| DispatcherTimer polling every 200ms | RequestAnimationFrame-based scanning |
| QrDecoder class with empty catch blocks | Error boundary with user-friendly messages |
| Camera.StartCamera / StopCamera lifecycle | Component mount/unmount lifecycle |

---

## 8. Responsive Design

| Breakpoint | Layout |
|-----------|--------|
| Desktop (>1200px) | Full dashboard with camera preview alongside stats |
| Tablet (768-1200px) | Camera and stats stacked, full-width dialogs |
| Mobile (<768px) | Camera full-width, collapsible stats, bottom sheet dialogs |

---

> **Previous:** [03 — Microservice Designs](./03-microservice-designs.md) | **Next:** [05 — Business Rules](./05-business-rules.md)

*Generated by AI-Assisted Frontend Architecture*
