# Structural Diagrams

> [← Back to README](../../README.md) | [Behavioral Diagrams →](../behavioral/diagrams.md)

---

## 1. Component Diagram — Application Layers

```mermaid
graph TB
    subgraph "Presentation Layer"
        StartUp[StartUp<br/>Splash Screen]
        Login[Login<br/>QR + PIN Auth]
        DashBoard[DashBoard<br/>Main Hub]
        subgraph "Embedded Dialogs"
            BookForm[BookForm]
            MemberForm[MemberForm]
            AdminForm[AdminForm]
            MemberPopup[MemberPopup]
            AdminPopup[AdminPopup]
            ViewBook[ViewBook]
            Delete[Delete]
            ChangeSem[ChangeSemDialog]
            Card[Card]
            PrintPopup[PrintPopup]
        end
    end

    subgraph "QR Infrastructure"
        Camera[Camera<br/>AForge]
        QrDecoder[QrDecoder<br/>ZXing]
        QrGenerator[QrGenerator<br/>ZXing]
    end

    subgraph "Service Layer"
        AdminSvc[AdminService]
        BookSvc[BookService]
        MemberSvc[MemberService]
        AuthorSvc[AuthorService]
        DeptSvc[DepartmentService]
    end

    subgraph "Data Layer"
        DB[(SQL Server<br/>LocalDB<br/>CARREL)]
    end

    StartUp --> Login
    Login --> DashBoard
    Login --> Camera
    Login --> QrDecoder
    Login --> AdminSvc
    DashBoard --> Camera
    DashBoard --> QrDecoder
    DashBoard --> BookForm
    DashBoard --> MemberForm
    DashBoard --> MemberPopup
    DashBoard --> AdminPopup
    DashBoard --> ViewBook
    BookForm --> BookSvc
    BookForm --> AuthorSvc
    MemberForm --> MemberSvc
    MemberForm --> DeptSvc
    AdminForm --> AdminSvc
    MemberPopup --> MemberSvc
    MemberPopup --> BookSvc
    AdminPopup --> AdminSvc
    ViewBook --> BookSvc
    ViewBook --> MemberSvc
    Delete --> BookSvc
    Delete --> MemberSvc
    ChangeSem --> AdminSvc
    Card --> QrGenerator
    AdminSvc --> DB
    BookSvc --> DB
    MemberSvc --> DB
    AuthorSvc --> DB
    DeptSvc --> DB
```

---

## 2. Class Relationship Diagram

```mermaid
classDiagram
    class Book {
        +String ISBN
        +String Title
        +String Author
        +String Publisher
        +Integer Edition
        +Integer Price
        +String Rack
    }

    class Admin {
        +String Uid
        +String FName
    }

    class Camera {
        +VideoCaptureDevice Camera
        +FilterInfoCollection VideoDevices
        +Bitmap Frame
        -Boolean disposed
        +StartCamera()
        +Capturer()
        +StopCamera()
        +Dispose()
    }

    class QrDecoder {
        -Camera _camera
        -Result _result
        -BarcodeReader _reader
        -Boolean disposed
        +ScanQr(Bitmap) Object
        +Dispose()
    }

    class QrGenerator {
        +Generate(String) ImageSource$
        -ImageSourceForBitmap(Bitmap)$
    }

    class AdminService {
        +MatchPin(String, Integer) Integer
        +CheckUser(String, String) Integer
        +GetAdmin(String) ArrayList$
        +AddAdmin(Object) Task~Integer~$
        +EditAdmin(Object, String) Task~Integer~$
        +GetLastUid() String$
        +ChangeSem()$
    }

    class BookService {
        +AddBook(Object, Integer) Task~Integer~$
        +GetBooksBorrowed(String) DataView$
        +GetLastAdded() ArrayList$
        +Returned(String) Task~Integer~$
        +Borrowed(String, String) Task~Integer~$
        +GetBookById(String) Object$
        +GetNumber(String) String$
        +TotalBooks() Task~String~$
        +TotalBooksIssued() Task~String~$
        +GetAvailable(String) String$
        +EditBooks(Object) Task~Integer~$
        +Delete(String) Task~Integer~$
    }

    class MemberService {
        +AddMember(Object) Task~Integer~$
        +Delete(String) Task~Boolean~$
        +TotalMembers() Task~String~$
        +GetLastUid() String$
        +EditMember(String, Object) Task~Integer~$
        +GetMember(String) ArrayList$
        +GetMemberById(String) String$
    }

    class IsbnLength {
        +Validate(Object, CultureInfo) ValidationResult
    }

    class NotEmpty {
        +Validate(Object, CultureInfo) ValidationResult
    }

    class None {
        +Validate(Object, CultureInfo) ValidationResult
    }

    Camera ..|> IDisposable
    QrDecoder ..|> IDisposable
    IsbnLength --|> ValidationRule
    NotEmpty --|> ValidationRule
    None --|> ValidationRule
    QrDecoder --> Camera : uses frame
    QrGenerator --> Book : generates QR for
```

---

## 3. Package / File Organization Diagram

```mermaid
graph LR
    subgraph "Root"
        SLN[LibraryManagement.sln]
        DB_DIR[Database/]
        LM_DIR[LibraryManagement/]
    end

    subgraph "Database/"
        SQL[CARREL.sql]
    end

    subgraph "LibraryManagement/"
        CONFIG[App.config<br/>packages.config<br/>.vbproj]
        APP[Application.xaml]

        subgraph "UI Windows"
            STARTUP[StartUp.xaml/.vb]
            LOGIN_F[Login.xaml/.vb]
            DASH[DashBoard.xaml/.vb]
        end

        subgraph "UI Controls"
            BKFORM[BookForm.xaml/.vb]
            MEMFORM[MemberForm.xaml/.vb]
            ADMFORM[AdminForm.xaml/.vb]
            MEMPOP[MemberPopup.xaml/.vb]
            ADMPOP[Adminpopup.xaml/.vb]
            VWBOOK[ViewBook.xaml/.vb]
            DEL[Delete.xaml/.vb]
            CHGSEM[ChangeSemDialog.xaml/.vb]
            CARD_F[Card.xaml/.vb]
            PRINT[PrintPopup.xaml/.vb]
        end

        subgraph "Class/"
            BOOK_C[Book.vb]
            CAM[Camera.vb]
            QRDEC[QRDecoder.vb]
            QRGEN[QrGenerator.vb]
        end

        subgraph "Sevices/"
            ASVC[AdminService.vb]
            BSVC[BookService.vb]
            MSVC[MemberService.vb]
            AUSVC[AuthorService.vb]
            DSVC[DepartmentService.vb]
        end

        subgraph "Validations/"
            ISBN_V[ISBNLength.vb]
            NONE_V[None.vb]
            NOTEMPTY[NotEmpty.vb]
        end
    end

    DB_DIR --> SQL
    LM_DIR --> CONFIG
    LM_DIR --> APP
```

---

> [← Back to README](../../README.md) | [Behavioral Diagrams →](../behavioral/diagrams.md)

*Generated by ATX Comprehensive Codebase Analysis*
