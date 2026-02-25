# Workflow Documentation

## Table of Contents
- [Overview](#overview)
- [Authentication Workflows](#authentication-workflows)
- [Book Management Workflows](#book-management-workflows)
- [Member Management Workflows](#member-management-workflows)
- [Circulation Workflows](#circulation-workflows)
- [Administrative Workflows](#administrative-workflows)
- [QR Code Workflows](#qr-code-workflows)

## Overview

This document describes the operational workflows of the Carrel Library Management System, detailing step-by-step processes for all major operations. Each workflow includes preconditions, steps, decision points, and outcomes based on static code analysis.

---

## Authentication Workflows

### WF-AUTH-001: Admin Login Process

**Entry Point:** Application Start → StartUp Window → Login Window

**Actors:** Admin User, System

**Preconditions:**
- Admin has physical ID card with QR code
- Webcam is connected and functional
- Admin knows their 4-digit PIN

**Workflow Steps:**

```
1. System Initialization
   ├─ Login window loads
   ├─ Initialize Camera object
   ├─ Start webcam capture (Camera.StartCamera())
   ├─ Initialize DispatcherTimer (interval: 0.2 seconds)
   ├─ Start timer for QR scanning loop
   └─ Display "Scan your ID card" message

2. QR Code Scanning Loop
   ├─ Timer ticks every 0.2 seconds
   ├─ Capture current frame from camera (Camera.Frame)
   ├─ Create QRDecoder instance
   ├─ Call QRDecoder.ScanQR(frame)
   ├─ IF QR detected: Go to Step 3
   └─ ELSE: Continue loop

3. QR Code Validation
   ├─ Extract QR string data
   ├─ Play scanner beep sound
   ├─ Check if QR contains "ADM"
   ├─ IF NOT "ADM": 
   │   ├─ Show error: "Invalid Card! Please scan an Admin card."
   │   └─ Continue scanning loop
   └─ IF "ADM": Go to Step 4

4. Parse QR Data
   ├─ Deserialize JSON to Admin object
   ├─ Extract: UID and FName
   └─ Go to Step 5

5. Database Validation (First Factor)
   ├─ Call AdminService.CheckUser(UID, FName)
   ├─ Query: SELECT COUNT(*) FROM ADMIN WHERE UID=@UID AND FName=@FName
   ├─ IF count = 0:
   │   ├─ Change background to orange-red
   │   ├─ Display "Admin not found"
   │   ├─ Stop timer
   │   ├─ Wait 2 seconds
   │   ├─ Restart timer
   │   └─ Return to Step 2
   └─ IF count = 1: Go to Step 6

6. Stop Scanning and Prepare PIN Entry
   ├─ Stop camera (Camera.StopCamera())
   ├─ Stop timer
   ├─ Animate welcome text (Storyboard)
   ├─ Display: "Welcome, [FirstName]"
   ├─ Display: "Please enter your PIN"
   ├─ Enable PIN text field
   ├─ Clear PIN field
   └─ Set keyboard focus to PIN field

7. PIN Entry (Second Factor)
   ├─ User enters digits via keyboard or on-screen number pad
   ├─ Only numeric input accepted (non-numeric rejected)
   ├─ Visual feedback: dots fill as digits entered
   ├─ 1 digit → 1 dot filled (black)
   ├─ 2 digits → 2 dots filled
   ├─ 3 digits → 3 dots filled
   ├─ 4 digits → 4 dots filled, trigger validation
   └─ Go to Step 8

8. PIN Validation
   ├─ Call AdminService.MatchPin(UID, PIN)
   ├─ Query: SELECT COUNT(*) FROM ADMIN WHERE UID=@UID AND PIN=@PIN
   ├─ IF count = 0:
   │   ├─ Show message box: "Wrong Pin!"
   │   ├─ Clear PIN field
   │   ├─ Clear dots
   │   └─ Return to Step 7
   └─ IF count = 1: Go to Step 9

9. Authentication Success
   ├─ Stop camera
   ├─ Create new DashBoard window instance
   ├─ Show DashBoard
   ├─ Close Login window
   └─ END (Success)

10. Application Close (Alternative Path)
    ├─ User clicks close button at any time
    ├─ Stop camera
    ├─ Stop timer
    ├─ Set shutdown mode to explicit
    ├─ Shutdown application
    └─ END (Cancelled)
```

**Post conditions:**
- Success: User authenticated, Dashboard displayed, camera stopped
- Failure: User returns to QR scanning or PIN entry
- Cancelled: Application exits

---

## Book Management Workflows

### WF-BOOK-001: Add New Book(s) to Catalog

**Entry Point:** Dashboard → "Add Book" Button

**Actors:** Admin User, System

**Preconditions:**
- Admin authenticated and on Dashboard
- Book details available (ISBN, Title, Author, etc.)

**Workflow Steps:**

```
1. Open Book Form
   ├─ User clicks "Add Book" button on Dashboard
   ├─ Stop camera and timer
   ├─ Open BookForm dialog
   ├─ Clear all form fields
   ├─ Disable FAB (Floating Action Button)
   └─ Load author dropdown (AuthorService.GetAuthors())

2. Enter Book Details
   ├─ Enter ISBN (10 digits required)
   │   └─ ISBNLength validation applied on blur
   ├─ Enter Title (required)
   │   └─ NotEmpty validation applied
   ├─ Select or enter Author (required)
   │   ├─ If new author: AuthorService.AddAuthor() called
   │   └─ NotEmpty validation applied
   ├─ Enter Publisher (optional)
   ├─ Enter Edition (optional numeric)
   ├─ Enter Price (optional numeric)
   ├─ Enter Rack location (optional)
   └─ Enter Number of Copies (required numeric)

3. Validate Form
   ├─ ISBN: Exactly 10 characters
   ├─ Title: Not empty
   ├─ Author: Not empty
   ├─ IF validation fails:
   │   ├─ Show validation error messages
   │   └─ Return to Step 2
   └─ IF validation passes: Go to Step 4

4. Prepare Book Object
   ├─ Create anonymous object:
   │   New With {
   │     .ISBN = txtISBN.Text,
   │     .Title = txtTitle.Text,
   │     .Author = cmbAuthor.Text,
   │     .Publisher = txtPublisher.Text,
   │     .Edition = CInt(txtEdition.Text),
   │     .Price = CInt(txtPrice.Text),
   │     .Rack = txtRack.Text
   │   }
   └─ Go to Step 5

5. Add Book to Database
   ├─ Call BookService.AddBook(bookObject, numberOfCopies)
   ├─ Service serializes object to JSON
   ├─ Service inserts: INSERT INTO JSON VALUES ('BOOK', @JSONString, @Number)
   ├─ Database trigger fires:
   │   ├─ Parse JSON
   │   ├─ Loop numberOfCopies times
   │   ├─ Generate unique UID for each copy
   │   └─ INSERT INTO BOOK table (one row per copy)
   └─ IF rows affected > 0: Go to Step 6, ELSE: Go to Step 7

6. Success Path
   ├─ Show snackbar message: "Book added successfully"
   ├─ Optionally retrieve last added book (BookService.GetLastAdded())
   ├─ Close BookForm dialog
   ├─ Restart camera and timer
   ├─ Enable FAB
   ├─ Update Dashboard statistics
   └─ END (Success)

7. Error Path
   ├─ Catch exception
   ├─ Show message box with error details
   ├─ Keep form open
   └─ Return to Step 2 (User can retry)

8. Cancel Path
    ├─ User clicks Cancel/Close
    ├─ Close BookForm dialog
    ├─ Restart camera and timer
    ├─ Enable FAB
    └─ END (Cancelled)
```

**Postconditions:**
- Success: Book(s) added to catalog with unique UIDs, available for borrowing
- Each copy is a separate database record
- All copies initially marked as Available = 1

---

### WF-BOOK-002: Edit Book Information

**Entry Point:** Dashboard → BookForm → Enter existing ISBN

**Preconditions:**
- Admin authenticated
- Book with target ISBN exists in catalog

**Workflow Steps:**

```
1. Open Book Form
   ├─ User clicks "Add Book" button
   ├─ BookForm opens
   └─ Go to Step 2

2. Enter ISBN for Lookup
   ├─ User enters ISBN (10 digits)
   ├─ User triggers lookup (button click or event)
   └─ Go to Step 3

3. Check if ISBN Exists
   ├─ Call BookService.GetNumber(ISBN)
   ├─ Returns count of books with that ISBN
   ├─ IF count = 0:
   │   └─ Proceed as new book (WF-BOOK-001)
   └─ IF count > 0: Go to Step 4

4. Retrieve Existing Book Data
   ├─ Get first book with that ISBN
   ├─ Populate form fields:
   │   ├─ ISBN (read-only)
   │   ├─ Title
   │   ├─ Author
   │   ├─ Publisher
   │   ├─ Edition
   │   ├─ Price
   │   └─ Rack
   └─ Change form mode to "Edit"

5. Modify Book Details
   ├─ User edits fields (except ISBN)
   ├─ Same validation rules as add
   └─ User clicks Save/Update

6. Update Book in Database
   ├─ Call BookService.EditBooks(bookObject)
   ├─ Execute: UPDATE Book SET Title=@Title, Author=@Author, 
   │          Publisher=@Publisher, Edition=@Edition, 
   │          Price=@Price, Rack=@Rack WHERE ISBN=@ISBN
   ├─ **Important: Updates ALL copies with that ISBN**
   └─ IF rows affected > 0: Go to Step 7, ELSE: Go to Step 8

7. Success Path
   ├─ Show snackbar: "Book updated successfully"
   ├─ Close BookForm
   ├─ Update Dashboard
   └─ END (Success)

8. Error Path
   ├─ Show error message
   ├─ Keep form open
   └─ Allow retry
```

**Impact:**
- **All** physical copies with the same ISBN are updated
- Cannot edit individual copies separately
- Borrowing status and history not affected

---

### WF-BOOK-003: Delete Book Copy

**Entry Point:** Dashboard → Delete Dialog → Select Book UID

**Preconditions:**
- Admin authenticated
- Book UID known

**Workflow Steps:**

```
1. Select Book for Deletion
   ├─ User navigates to Delete dialog/interface
   ├─ User enters or selects Book UID
   └─ User confirms deletion intent

2. Confirm Deletion
   ├─ System shows confirmation dialog
   ├─ Display book details for confirmation
   ├─ IF user cancels: END (Cancelled)
   └─ IF user confirms: Go to Step 3

3. Delete Book from Database
   ├─ Call BookService.Delete(UID)
   ├─ Execute: DELETE FROM BOOK WHERE UID = @UID
   ├─ **No validation for borrowed status**
   └─ IF rows affected > 0: Go to Step 4, ELSE: Go to Step 5

4. Success Path
   ├─ Show success message
   ├─ Close delete dialog
   ├─ Update Dashboard statistics
   └─ END (Success)

5. Error Path
   ├─ Show error message
   ├─ Log exception
   └─ END (Failure)
```

**Warning:**
- Can delete borrowed books (creates data integrity issue)
- Deletes only one copy (by UID), not all copies with same ISBN
- Deletion is permanent, no undo

---

## Member Management Workflows

### WF-MEM-001: Register New Library Member

**Entry Point:** Dashboard → "Add Member" Button

**Workflow Steps:**

```
1. Open Member Form
   ├─ User clicks "Add Member" button
   ├─ Stop camera and timer
   ├─ Open MemberForm dialog
   ├─ Clear all fields
   ├─ Load department dropdown (DepartmentService.GetDept())
   └─ Load semester dropdown (1-6)

2. Enter Member Details
   ├─ Enter First Name (required)
   ├─ Enter Last Name (required)
   ├─ Enter Phone (10 digits required)
   ├─ Select or enter Department
   │   └─ If new: DepartmentService.AddDepartment() called
   └─ Select Semester (1-6)

3. Validate Form
   ├─ First Name: Not empty
   ├─ Last Name: Not empty
   ├─ Phone: Exactly 10 digits
   ├─ Department: Selected
   ├─ Semester: Selected
   ├─ IF validation fails: Return to Step 2
   └─ IF validation passes: Go to Step 4

4. Create Member Object
   ├─ Create anonymous object with member data
   └─ Go to Step 5

5. Add Member to Database
   ├─ Call MemberService.AddMember(memberObject)
   ├─ Serialize to JSON
   ├─ INSERT INTO JSON VALUES ('MEM', @JSONString)
   ├─ Database trigger:
   │   ├─ Parse JSON
   │   ├─ Generate unique UID (e.g., "MEM001")
   │   ├─ Set default MaxBooks value
   │   ├─ Set Dues = 0
   │   └─ INSERT INTO MEMBER table
   └─ IF successful: Go to Step 6, ELSE: Go to Step 9

6. Retrieve Generated UID
   ├─ Call MemberService.GetLastUid()
   ├─ Returns newly generated UID
   └─ Go to Step 7

7. Generate Member ID Card
   ├─ Open Card window
   ├─ Display member information
   ├─ Generate QR code:
   │   ├─ Format: "UID|FirstName" or JSON
   │   ├─ Call QrGenerator.Generate(qrString)
   │   └─ Display QR on card (150x150 pixels)
   └─ Go to Step 8

8. Print ID Card (Optional)
   ├─ User clicks Print button
   ├─ Open PrintPopup dialog
   ├─ User confirms print
   ├─ Send to printer
   ├─ Close PrintPopup
   ├─ Close Card window
   ├─ Close MemberForm
   ├─ Restart camera and timer
   ├─ Update Dashboard statistics
   └─ END (Success)

9. Error Path
   ├─ Show error message
   ├─ Keep form open
   └─ Allow retry
```

**Postconditions:**
- Member registered with unique UID
- ID card with QR code generated
- Member can now borrow books (no approval process)

---

### WF-MEM-002: Edit Member Information

**Entry Point:** Dashboard → Scan Member QR → MemberPopup → Edit Button

**Workflow Steps:**

```
1. Open Member Details
   ├─ Scan member QR code on Dashboard
   ├─ Extract member UID
   ├─ Call MemberService.GetMember(UID)
   ├─ Display member details in MemberPopup
   └─ User clicks Edit button

2. Load Edit Form
   ├─ Open MemberForm in edit mode
   ├─ Pre-populate fields with current data
   ├─ UID field disabled (immutable)
   └─ Load department dropdown

3. Modify Member Details
   ├─ User edits: First Name, Last Name, Phone, Dept, Semester
   ├─ Same validation as registration
   └─ User clicks Save

4. Update Member in Database
   ├─ Call MemberService.EditMember(UID, memberObject)
   ├─ Execute: UPDATE MEMBER SET FName=@FName, LName=@LName,
   │          Phone=@Phone, Dept=@Dept, Sem=@Sem WHERE UID=@UID
   └─ IF successful: Go to Step 5, ELSE: Go to Step 6

5. Success Path
   ├─ Show success message
   ├─ Close MemberForm
   ├─ Refresh MemberPopup with updated data
   └─ END (Success)

6. Error Path
   ├─ Show error message
   └─ Allow retry
```

---

## Circulation Workflows

### WF-CIRC-001: Issue Book to Member

**Entry Point:** Dashboard → Scan Member QR → MemberPopup Open → Scan Book QR

**Workflow Steps:**

```
1. Open Member Account
   ├─ User on Dashboard
   ├─ Scan member QR code
   ├─ System extracts member UID
   ├─ System opens MemberPopup dialog
   ├─ System loads member details
   └─ System loads currently borrowed books list

2. Prepare for Book Scanning
   ├─ MemberPopup is open
   ├─ Camera and timer running
   ├─ System ready to scan book QR
   └─ User scans book QR code

3. Process Book QR Scan
   ├─ System detects QR contains "BOOK"
   ├─ Extract book UID from QR
   └─ Go to Step 4

4. Check if Book Already Borrowed by This Member
   ├─ Call memberAccount.CheckBookInList(bookUID)
   ├─ Query member's borrowed books list
   ├─ IF book found in list: Go to Step 5 (Return)
   └─ IF book not in list: Go to Step 7 (Borrow)

5. Return Book (Book in Member's List)
   ├─ Call BookService.Returned(bookUID)
   ├─ Execute: UPDATE BOOK SET BORROWEDBY=NULL, 
   │          BORROWEDON=NULL, AVAILABLE=1 WHERE UID=@UID
   ├─ Play scanner beep sound
   └─ Go to Step 6

6. Refresh Member Details After Return
   ├─ Reload member data
   ├─ Update borrowed books list (book removed)
   ├─ Update Dashboard statistics
   ├─ Restart camera and timer
   └─ END (Book Returned)

7. Borrow Book (Book Not in Member's List)
   ├─ Call BookService.Borrowed(bookUID, memberUID)
   ├─ Execute: UPDATE BOOK SET BORROWEDBY=@MemberUID,
   │          BORROWEDON=@CurrentDate, AVAILABLE=0 WHERE UID=@BookUID
   ├─ Play scanner beep sound
   └─ Go to Step 8

8. Refresh Member Details After Borrow
   ├─ Reload member data
   ├─ Update borrowed books list (book added)
   ├─ Update Dashboard statistics
   ├─ Restart camera and timer
   └─ END (Book Issued)

9. Error Path
   ├─ IF database update fails:
   │   ├─ Show error: "Failed to Update database"
   │   ├─ Keep MemberPopup open
   │   └─ Allow retry
   └─ IF invalid QR scanned:
       ├─ Show error: "Please scan a book to add or return"
       └─ Continue scanning
```

**Business Logic:**
- No validation for member borrowing limit (MaxBooks)
- No validation for outstanding dues
- No due date calculation or tracking
- Smart detection: If book in member's list, return it; otherwise, borrow it

---

### WF-CIRC-002: Return Book (Alternative Method)

**Entry Point:** Dashboard → Scan Book QR (MemberPopup Not Open)

**Workflow Steps:**

```
1. Scan Book QR on Dashboard
   ├─ User on Dashboard
   ├─ No dialogs open
   ├─ User scans book QR code
   ├─ System detects QR contains "BOOK"
   └─ Go to Step 2

2. Open Book Details
   ├─ Extract book UID from QR
   ├─ Open ViewBook dialog
   ├─ Call BookService.GetBookById(bookUID)
   ├─ Display book details
   └─ Show borrowing status

3. View Borrower Information
   ├─ IF book borrowed (BorrowedBy NOT NULL):
   │   ├─ Display: BorrowedBy UID
   │   ├─ Display: Borrower Name (lookup from MEMBER)
   │   ├─ Display: BorrowedOn date
   │   └─ Show "Return Book" option
   └─ IF book available:
       └─ Show "Available for borrowing"

4. Return Book Action
   ├─ Admin chooses to return book
   ├─ Call BookService.Returned(bookUID)
   ├─ Execute: UPDATE BOOK SET BORROWEDBY=NULL,
   │          BORROWEDON=NULL, AVAILABLE=1 WHERE UID=@UID
   ├─ Update book details display
   └─ END (Book Returned)
```

**Note:** This is an alternative return method when member QR is not scanned first

---

## Administrative Workflows

### WF-ADMIN-001: Semester Rollover (Change Semester)

**Entry Point:** Dashboard → Scan Admin QR → AdminPopup → Change Semester Button

**Workflow Steps:**

```
1. Open Admin Account
   ├─ User on Dashboard
   ├─ Scan admin QR code
   ├─ System opens AdminPopup dialog
   └─ Display admin details

2. Initiate Semester Change
   ├─ Admin clicks "Change Semester" button
   ├─ System opens ChangeSemDialog
   ├─ Display warning about operation
   └─ Request confirmation

3. Confirm Operation
   ├─ Display confirmation dialog:
   │   "This will increment all semesters and remove 6th semester students"
   ├─ IF admin cancels: END (Cancelled)
   └─ IF admin confirms: Go to Step 4

4. Execute Semester Change
   ├─ Call AdminService.ChangeSem()
   ├─ Execute SQL operations:
   │   ├─ DELETE FROM MEMBER WHERE SEM = 6
   │   │   └─ Removes all graduating students
   │   └─ UPDATE MEMBER SET SEM = SEM + 1 WHERE SEM > 0
   │       └─ Increments all remaining students
   └─ IF successful: Go to Step 5, ELSE: Go to Step 6

5. Success Path
   ├─ Show success message
   ├─ Close ChangeSemDialog
   ├─ Update Dashboard statistics (total members changes)
   └─ END (Success)

6. Error Path
   ├─ Show error message with details
   ├─ Operation may be partially complete
   └─ END (Failure - requires manual database check)
```

**Impact:**
- **IRREVERSIBLE** operation
- All semester 6 students permanently removed
- All other students moved to next semester
- No backup or rollback mechanism
- Typically performed once per academic year

---

### WF-ADMIN-002: Register New Admin User

**Entry Point:** Dashboard → AdminForm

**Workflow Steps:**

```
1. Open Admin Form
   ├─ Navigate to AdminForm
   ├─ Clear all fields
   └─ Load security questions dropdown

2. Enter Admin Details
   ├─ Enter First Name (required)
   ├─ Enter Last Name (required)
   ├─ Enter Phone (10 digits)
   ├─ Enter 4-digit PIN
   ├─ Re-enter PIN for confirmation
   ├─ Select security question
   └─ Enter security answer

3. Validate Form
   ├─ All required fields filled
   ├─ Phone: 10 digits
   ├─ PIN: 4 digits numeric
   ├─ PIN confirmation matches
   └─ IF validation passes: Go to Step 4

4. Create Admin Object and Save
   ├─ Create anonymous object with admin data
   ├─ Call AdminService.AddAdmin(adminObject)
   ├─ JSON serialization
   ├─ INSERT INTO JSON VALUES ('ADM', @JSONString)
   ├─ Database trigger generates UID
   └─ IF successful: Go to Step 5, ELSE: Go to Step 7

5. Retrieve Generated UID
   ├─ Call AdminService.GetLastUid()
   └─ Go to Step 6

6. Generate Admin ID Card
   ├─ Open Card window
   ├─ Display admin info
   ├─ Generate QR with format: {"UID":"ADM001","FName":"John"}
   ├─ Display QR on card
   ├─ User prints card
   ├─ Close all dialogs
   └─ END (Success)

7. Error Path
   ├─ Show error message
   └─ Allow retry
```

---

## QR Code Workflows

### WF-QR-001: Generate Member/Admin QR Code

**Entry Point:** Card Window (after Member or Admin registration)

**Workflow Steps:**

```
1. Prepare QR Data
   ├─ Input: UID (e.g., "MEM001" or "ADM001")
   ├─ Input: FirstName (e.g., "John")
   ├─ Format QR string:
   │   Option 1: "UID|FirstName"
   │   Option 2: JSON {"UID":"...","FName":"..."}
   └─ Go to Step 2

2. Generate QR Code Bitmap
   ├─ Call QrGenerator.Generate(qrString)
   ├─ Create ZXing BarcodeWriter instance
   ├─ Set format: QR_CODE
   ├─ Set dimensions: 150x150 pixels
   ├─ Call Write(qrString) → returns Bitmap
   └─ Go to Step 3

3. Convert Bitmap to WPF ImageSource
   ├─ Get Bitmap handle (GetHbitmap())
   ├─ Call Interop.Imaging.CreateBitmapSourceFromHBitmap()
   ├─ Returns ImageSource compatible with WPF Image control
   └─ Go to Step 4

4. Display QR on ID Card
   ├─ Set Image control source to generated ImageSource
   ├─ Display on Card window
   ├─ Card shows:
   │   ├─ Member/Admin name
   │   ├─ UID
   │   ├─ QR code image
   │   └─ Print button
   └─ END (QR displayed)
```

**QR Code Contents:**
- Member Card: "MEM001|John" or JSON equivalent
- Admin Card: "ADM001|Jane" or JSON equivalent
- Book QR: "BOOK-UID" (exact format not shown in code)

---

### WF-QR-002: Scan and Decode QR Code

**Entry Point:** Any window with active camera (Login, Dashboard)

**Workflow Steps:**

```
1. Continuous Scanning Loop
   ├─ Camera captures frames continuously
   ├─ Timer ticks every 0.2 seconds (5 times per second)
   └─ For each tick: Go to Step 2

2. Capture Frame
   ├─ Get current frame from Camera.Frame (Bitmap)
   └─ Go to Step 3

3. Attempt QR Decode
   ├─ Create QRDecoder instance
   ├─ Call QRDecoder.ScanQR(frameBitmap)
   ├─ ZXing BarcodeReader attempts to decode
   ├─ IF no QR found:
   │   ├─ Catch ArgumentNullException (silently)
   │   ├─ Catch NullReferenceException (silently)
   │   └─ Return to Step 1 (continue loop)
   └─ IF QR decoded: Go to Step 4

4. Extract QR String
   ├─ BarcodeReader returns Result object
   ├─ Call Result.ToString() to get string
   ├─ Trim whitespace
   └─ Go to Step 5

5. Process QR Data (Context-Dependent)
   ├─ Check QR string contents
   ├─ IF contains "ADM": Admin QR detected
   ├─ IF contains "MEM": Member QR detected
   ├─ IF contains "BOOK": Book QR detected
   ├─ Parse data (JSON or pipe-delimited)
   ├─ Call appropriate handler based on context
   └─ END (QR processed)
```

**Performance:**
- Scans 5 times per second
- Immediate feedback on successful scan (beep sound)
- No artificial delays in scanning loop
- Continuous until QR found or window closed

---

## Related Documentation

- [Business Logic](business-logic.md)
- [Decision Logic](decision-logic.md)
- [Error Handling](error-handling.md)
- [API Reference](../reference/interfaces.md)

---

*This workflow documentation captures all operational processes based on static code analysis of the Carrel Library Management System.*
