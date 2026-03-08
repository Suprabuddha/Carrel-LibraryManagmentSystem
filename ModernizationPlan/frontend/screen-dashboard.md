# Dashboard Screen — Frontend Implementation Document

> Original: DashBoard.xaml / DashBoard.xaml.vb (221 LOC, God Class, Very High complexity) | Maps to: All Microservices

---

## 1. Screen Overview

| Property | Value |
|----------|-------|
| **Original Component** | DashBoard.xaml / DashBoard.xaml.vb |
| **Original LOC** | 221 (code-behind) + ~500 (XAML) |
| **Complexity** | Very High — god class managing all dialogs, camera, timer, QR routing, statistics |
| **Maps to Services** | All 5 microservices (orchestration layer) |
| **Route** | `/dashboard` (authenticated, protected route) |

---

## 2. UI Layout

```
┌──────────────────────────────────────────────────────────────────┐
│  [Camera Preview]     │   Statistics Cards                        │
│  ┌─────────────┐      │   ┌──────────┐ ┌──────────┐ ┌──────────┐│
│  │ QR Scanner  │      │   │Total     │ │Books     │ │Total     ││
│  │             │      │   │Books     │ │Issued    │ │Members   ││
│  │             │      │   │  150     │ │   23     │ │  150     ││
│  └─────────────┘      │   └──────────┘ └──────────┘ └──────────┘│
│                        │                                          │
│  [Snackbar area]       │                                          │
│                        │                              ┌──────┐    │
│                        │                              │ FAB  │    │
│                        │                              │  +   │    │
│                        │                              └──────┘    │
│                        │                                          │
│  ┌──── Dialog Overlay ─────────────────────────────────────────┐ │
│  │  (MemberPopup / AdminPopup / ViewBook / BookForm / etc.)    │ │
│  └─────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

- **Full-screen layout** (replacing WindowState=Maximized, WindowStyle=None)
- **Statistics Cards:** Material Design Cards with ShadowDepth, MinWidth 250, MinHeight 350
- **FAB:** Pink accent, multi-action popup (Add Book, Add Member), disabled when dialog open
- **Snackbar:** Bottom notification bar with action buttons (PRINT QR, VIEW)

---

## 3. Component Architecture (Decomposing the God Class)

```
DashboardPage (container — replaces DashBoard.xaml.vb god class)
├── StatisticsPanel
│   ├── StatCard (Total Books) → GET /api/v1/catalog/books/stats
│   ├── StatCard (Books Issued) → GET /api/v1/circulation/stats
│   └── StatCard (Total Members) → GET /api/v1/members/stats
├── QrScannerWidget
│   ├── Camera preview
│   └── QR decode → QrRoutingService
├── FabMenu
│   ├── Add Book action → open BookFormDialog
│   └── Add Member action → open MemberFormDialog
├── NotificationSnackbar
│   ├── Message text
│   └── Action buttons (PRINT QR, VIEW)
├── DialogManager
│   ├── BookFormDialog
│   ├── MemberFormDialog
│   ├── ViewBookDialog
│   ├── MemberPopupDialog
│   ├── AdminPopupDialog
│   └── DeleteConfirmDialog
└── Services (extracted from god class)
    ├── QrRoutingService (decision tree logic)
    ├── CameraManager (start/stop lifecycle)
    └── DialogService (open/close coordination)
```

---

## 4. QR Code Routing Decision Tree (Preserved from DashBoard.QrScanned)

```typescript
function routeQrCode(qrContent: string, activeDialog: DialogType | null): QrAction {
  const qrType = detectQrType(qrContent); // 'ADM' | 'MEM' | 'BOOK'

  if (activeDialog === 'MemberPopup') {
    if (qrType === 'BOOK') return { action: 'CHECK_BOOK_IN_LIST', data: parseBookQr(qrContent) };
    if (qrType === 'MEM')  return { action: 'CLOSE_MEMBER_POPUP' };
    return { action: 'SHOW_MESSAGE', message: 'Please scan a book' };
  }

  if (activeDialog === 'AdminPopup') {
    if (qrType === 'ADM') return { action: 'LOGOUT' };  // Close app / end session
    return { action: 'NONE' };
  }

  if (activeDialog === 'ViewBook') {
    if (qrType === 'BOOK') return { action: 'CLOSE_VIEW_BOOK' };
    return { action: 'NONE' };
  }

  // No dialog open — main context
  if (qrType === 'MEM')  return { action: 'OPEN_MEMBER_POPUP', data: parseMemberQr(qrContent) };
  if (qrType === 'ADM')  return { action: 'OPEN_ADMIN_POPUP', data: parseAdminQr(qrContent) };
  if (qrType === 'BOOK') return { action: 'OPEN_VIEW_BOOK', data: parseBookQr(qrContent) };

  return { action: 'UNKNOWN_QR' };
}
```

### Borrow/Return Sub-Flow (CHECK_BOOK_IN_LIST):
1. Get member's borrowed books from `GET /api/v1/circulation/borrowed/{memberUid}`
2. Check if scanned bookUid is in the list
3. If found → `POST /api/v1/circulation/return` → show snackbar "Book returned"
4. If not found → `POST /api/v1/circulation/borrow` → show snackbar "Book borrowed"
5. Refresh borrowed books list in MemberPopup

---

## 5. API Integration

| Endpoint | Purpose | When Called |
|----------|---------|------------|
| GET /api/v1/catalog/books/stats | Total Books card | Page load + dialog close |
| GET /api/v1/circulation/stats | Books Issued card | Page load + dialog close |
| GET /api/v1/members/stats | Total Members card | Page load + dialog close |

**Caching:** React Query with `staleTime: 30000` (30s), invalidated on dialog close events.

---

## 6. State Management

```typescript
interface DashboardState {
  activeDialog: 'BookForm' | 'MemberForm' | 'ViewBook' | 'MemberPopup' | 'AdminPopup' | 'Delete' | null;
  qrScannerActive: boolean;  // Paused when dialog is open (except MemberPopup)
  fabEnabled: boolean;        // Disabled when any dialog is open
  activeDialogContext: {      // Data for the active dialog
    memberUid?: string;
    bookUid?: string;
    adminUid?: string;
  };
}
```

**Key Behaviors:**
- QR scanner pauses when most dialogs open, but stays active when MemberPopup is open (for borrow/return)
- FAB disabled when any dialog is open
- Statistics refresh on every dialog close

---

## 7. Keyboard Handling
- **Alt+F4 prevention:** Replaced with proper session management (no browser override needed)
- **Exit:** Admin QR scan while AdminPopup open → calls POST /api/v1/auth/logout → redirect to /login
- **Keyboard shortcuts:** Optional — Ctrl+B (Add Book), Ctrl+M (Add Member)

---

## 8. Error Handling & Notifications

| Notification Type | Example | Implementation |
|------------------|---------|----------------|
| Success with action | "Book added successfully" [PRINT QR] | Snackbar with action button |
| Success with navigation | "Member added" [VIEW] | Snackbar with action → open MemberPopup |
| Error | "Failed to borrow book" | Snackbar with error styling |
| QR scan result | "Book returned" | Brief snackbar, auto-dismiss 3s |

---

> **Previous:** [Login Screen](./screen-login.md) | **Next:** [Book Form](./screen-book-form.md)

*Generated by AI-Assisted Frontend Design*
