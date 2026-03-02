# System Overview

> [← Back to README](../README.md) | [Components →](./components.md) | [Dependencies →](./dependencies.md)

---

## 1. Architecture Summary

Carrel is a **WPF desktop application** built with VB.NET targeting .NET Framework 4.6.1. It follows a **3-tier architecture** pattern (albeit simplified):

```
┌─────────────────────────────────────────────────────────┐
│                   PRESENTATION LAYER                     │
│  ┌──────────┐  ┌──────────┐  ┌────────────────────────┐ │
│  │ StartUp  │→│  Login   │→│      DashBoard          │ │
│  │ (Splash) │  │ (Auth)   │  │  ┌──────┐ ┌──────────┐ │ │
│  └──────────┘  └──────────┘  │  │Forms │ │ Popups   │ │ │
│                              │  └──────┘ └──────────┘ │ │
│                              └────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│                 QR INFRASTRUCTURE                        │
│  ┌──────────┐  ┌────────────┐  ┌──────────────┐        │
│  │ Camera   │  │ QrDecoder  │  │ QrGenerator  │        │
│  │ (AForge) │  │ (ZXing)    │  │ (ZXing)      │        │
│  └──────────┘  └────────────┘  └──────────────┘        │
├─────────────────────────────────────────────────────────┤
│                   SERVICE LAYER                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ │
│  │AdminService  │ │BookService   │ │MemberService     │ │
│  ├──────────────┤ ├──────────────┤ ├──────────────────┤ │
│  │AuthorService │ │DepartmentSvc │ │                  │ │
│  └──────────────┘ └──────────────┘ └──────────────────┘ │
│        ↓ ADO.NET (SqlConnection/SqlCommand)              │
├─────────────────────────────────────────────────────────┤
│                   DATA LAYER                             │
│  ┌─────────────────────────────────────────────────────┐ │
│  │         SQL Server LocalDB (CARREL database)        │ │
│  │  ┌──────┐ ┌───────┐ ┌────────┐ ┌──────┐ ┌──────┐  │ │
│  │  │Book  │ │Admin  │ │Member  │ │Author│ │Dept  │  │ │
│  │  └──────┘ └───────┘ └────────┘ └──────┘ └──────┘  │ │
│  │  ┌──────┐ ┌──────────────────┐                     │ │
│  │  │JSON  │ │AddData (Trigger) │                     │ │
│  │  └──────┘ └──────────────────┘                     │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Tier Descriptions

### 2.1 Presentation Layer (UI)
- **Technology:** WPF with XAML + VB.NET code-behind
- **Pattern:** Code-behind (NOT MVVM)
- **Theming:** Material Design via MaterialDesignInXamlToolkit
- **Windows:** StartUp (splash), Login (authentication), DashBoard (main hub)
- **Dialogs/Forms:** BookForm, MemberForm, AdminForm, MemberPopup, AdminPopup, ViewBook, Delete, ChangeSemDialog, Card, PrintPopup
- **Dialog Hosting:** MaterialDesign `DialogHost` control embedded in DashBoard

### 2.2 QR Infrastructure Layer
- **Camera Management:** AForge.NET framework for webcam capture
- **QR Decoding:** ZXing.NET for frame-by-frame QR code scanning
- **QR Generation:** ZXing.NET for creating QR code images for ID cards
- **Lifecycle:** Camera continuously captures frames; timer-driven QR decode loop

### 2.3 Service Layer (Data Access)
- **Pattern:** Static shared methods per service class (no interfaces, no DI)
- **Data Access:** Direct ADO.NET with `SqlConnection` and `SqlCommand`
- **Serialization:** Newtonsoft.Json for entity serialization on inserts
- **Connection:** Per-operation connection creation from `App.config` connection string
- **No ORM:** All SQL is hand-written inline strings with parameterized queries

### 2.4 Data Layer (Database)
- **Engine:** SQL Server LocalDB (`(localdb)\MSSQLLocalDB`)
- **Database:** `CARREL`
- **Schema:** 6 tables + 3 sequences + 1 trigger + 1 index
- **Special Pattern:** JSON intermediary table with `AFTER INSERT` trigger for dispatching entity creation
- **Connection String:** Stored in `App.config`, uses Integrated Security, `Encrypt=False`

---

## 3. Application Flow

```
Application Launch
       │
       ▼
┌──────────────┐  5s delay + DB warmup
│   StartUp    │ ──────────────────────→ ┌──────────────┐
│  (Splash)    │                          │    Login     │
└──────────────┘                          │  QR Scan +   │
                                          │  PIN Entry   │
                                          └──────┬───────┘
                                                 │ Authenticated
                                                 ▼
                                          ┌──────────────┐
                                          │  DashBoard   │
                                          │  (Main Hub)  │
                                          │              │
                                          │ ┌──────────┐ │
                                          │ │QR Scanner│ │
                                          │ └────┬─────┘ │
                                          │      │       │
                                          │  ┌───┴───┐   │
                                          │  │Routes │   │
                                          │  └┬──┬──┬┘   │
                                          │   │  │  │    │
                                          │   ▼  ▼  ▼    │
                                          │ ADM MEM BOOK  │
                                          └──────────────┘
```

---

## 4. Key Architecture Decisions

| Decision | Choice | Impact |
|----------|--------|--------|
| UI Pattern | Code-behind (no MVVM) | Tight coupling between UI and logic; difficult to unit test |
| Data Access | Direct ADO.NET | No ORM overhead but manual SQL management |
| Insert Pattern | JSON intermediary table + trigger | Decouples insert logic into SQL layer; unusual pattern |
| Authentication | QR code + 4-digit PIN | Simple but weak security model |
| Camera Integration | AForge.NET | Mature but abandoned library |
| Shared Methods | Static service methods | No dependency injection possible; tight coupling |
| Connection Management | Per-operation new connections | No connection pooling management; relies on ADO.NET default pooling |

---

> [← Back to README](../README.md) | [Components →](./components.md)

*Generated by ATX Comprehensive Codebase Analysis*
