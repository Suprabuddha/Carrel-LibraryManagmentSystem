# Decision Logic Documentation

## Table of Contents
- [Overview](#overview)
- [Authentication Decision Logic](#authentication-decision-logic)
- [QR Code Processing Decision Logic](#qr-code-processing-decision-logic)
- [Validation Decision Logic](#validation-decision-logic)
- [Circulation Decision Logic](#circulation-decision-logic)
- [UI State Decision Logic](#ui-state-decision-logic)

## Overview

This document captures all conditional logic, decision points, and branching patterns in the Carrel Library Management System based on static code analysis. Each decision point is documented with conditions, actions, and outcomes.

---

## Authentication Decision Logic

### DL-AUTH-001: QR Code Type Detection (Login)

**Location:** Login.xaml.vb → QrScanned()

**Decision Point:** Determine if scanned QR is valid admin card

```vb
IF qrString.Contains("ADM") THEN
    ' Valid admin QR
    Deserialize JSON to Admin object
    Proceed to database validation
ELSE
    ' Invalid QR (not admin card)
    Show error: "Invalid Card! Please scan an Admin card."
    Continue scanning loop
END IF
```

**Decision Criteria:**
- String contains "ADM" → Admin card
- String does NOT contain "ADM" → Invalid/other card type

**Outcomes:**
- TRUE: Extract UID and FName, call CheckUser()
- FALSE: Show error message, reject card

---

### DL-AUTH-002: Admin User Validation

**Location:** Login.xaml.vb → QrScanned() → CheckUser validation

**Decision Point:** Verify admin exists in database

```vb
IF AdminService.CheckUser(admin.UID, admin.FName) = 1 THEN
    ' Admin found in database
    Stop camera
    Stop timer
    Display PIN entry screen
ELSE
    ' Admin not found
    Change background to orange-red
    Display "Admin not found"
    Stop timer for 2 seconds
    Restart timer
END IF
```

**Decision Criteria:**
- CheckUser returns 1 → Match found in ADMIN table
- CheckUser returns 0 → No match in database

**SQL Logic:**
```sql
SELECT COUNT(*) FROM ADMIN WHERE UID=@UID AND FName=@FName
Result = 1 means record exists
Result = 0 means no match
```

---

### DL-AUTH-003: PIN Validation

**Location:** Login.xaml.vb → TxtPIN_TextChanged()

**Decision Point:** Validate 4-digit PIN

```vb
SELECT CASE PIN.Length
    CASE 0
        ' Clear all dots
        
    CASE 1
        ' Fill 1 dot
        
    CASE 2
        ' Fill 2 dots
        
    CASE 3
        ' Fill 3 dots
        
    CASE 4
        ' Fill 4 dots and validate
        IF AdminService.MatchPin(admin.UID, PIN) = 1 THEN
            ' PIN correct
            Stop camera
            Open Dashboard
            Close Login
        ELSE
            ' PIN incorrect
            Show message: "Wrong Pin!"
            Clear PIN field
        END IF
END SELECT
```

**Decision Criteria:**
- PIN length < 4 → Update visual dots only
- PIN length = 4 → Trigger validation
  - MatchPin returns 1 → Authentication success
  - MatchPin returns 0 → Authentication failure

---

## QR Code Processing Decision Logic

### DL-QR-001: Dashboard QR Context Detection

**Location:** DashBoard.xaml.vb → QrScanned()

**Decision Tree:**

```
IF MemberPopupDialog.IsOpen THEN
    ├─ IF qrString.Contains("BOOK") THEN
    │   ├─ IF CheckBookInList(qrString) THEN
    │   │   └─ Return book (book in member's list)
    │   └─ ELSE
    │       └─ Borrow book (book not in member's list)
    ├─ ELSE IF qrString.Contains("MEM") THEN
    │   └─ Close MemberPopup (switch to different member)
    └─ ELSE
        └─ Show error: "Please scan a book to add or return"

ELSE IF AdminPopupDialog.IsOpen THEN
    └─ IF qrString.Contains("ADM") THEN
        ├─ Stop camera
        └─ Close Dashboard (logout)

ELSE IF ViewBookDialog.IsOpen THEN
    └─ IF qrString.Contains("BOOK") THEN
        └─ Close ViewBook dialog

ELSE (No dialog open)
    ├─ IF qrString.Contains("MEM") THEN
    │   └─ Open MemberPopup with member details
    ├─ ELSE IF qrString.Contains("ADM") THEN
    │   └─ Open AdminPopup with admin details
    └─ ELSE IF qrString.Contains("BOOK") THEN
        └─ Open ViewBook with book details
```

**Context Hierarchy:**
1. Check MemberPopup state first (highest priority)
2. Check AdminPopup state second
3. Check ViewBookDialog state third
4. Default: No dialog open (lowest priority)

**String Detection Logic:**
- `Contains("MEM")` → Member QR
- `Contains("ADM")` → Admin QR  
- `Contains("BOOK")` → Book QR
- None of above → Invalid/unknown QR

---

### DL-QR-002: Book Borrow/Return Decision

**Location:** Dashboard.xaml.vb → QrScanned() → MemberPopup context

**Decision Point:** Determine if book should be borrowed or returned

```vb
IF Await memberAccount.CheckBookInList(bookQrString) THEN
    ' Book is in member's borrowed list
    ' Action: RETURN the book
    Call Returned(bookQrString)
    Refresh member data
    Restart camera
ELSE
    ' Book is NOT in member's borrowed list
    ' Action: BORROW the book
    IF Await BookService.Borrowed(bookQrString, memberUID) THEN
        ' Borrow successful
        Refresh member data
        Restart camera
    ELSE
        ' Borrow failed
        Show error: "Failed to Update database"
    END IF
END IF
```

**Smart Logic:**
- Check if book UID exists in member's borrowed books list
- If YES → User is returning (reverse borrow)
- If NO → User is borrowing (new borrow)
- No explicit "borrow" or "return" button needed
- Decision made automatically based on current state

---

## Validation Decision Logic

### DL-VAL-001: ISBN Length Validation

**Location:** Validations/ISBNLength.vb

**Decision Point:** Validate input is exactly 10 characters

```vb
IF value.ToString.Trim.Length = 10 THEN
    ' Valid
    RETURN New ValidationResult(True, "")
ELSE
    ' Invalid
    RETURN New ValidationResult(False, "Must be a 10 digit number")
END IF
```

**Usage:**
- ISBN field validation (BookForm)
- Phone number validation (MemberForm)

**Validation Timing:** On field blur/focus lost

---

### DL-VAL-002: Not Empty Validation

**Location:** Validations/NotEmpty.vb

**Decision Point:** Validate field is not empty or whitespace

```vb
IF String.IsNullOrWhiteSpace(value.ToString()) THEN
    ' Invalid - field is empty
    RETURN New ValidationResult(False, "Field is required.")
ELSE
    ' Valid - field has content
    RETURN ValidationResult.ValidResult
END IF
```

**Null Handling:**
```vb
' Convert null to empty string before checking
value = If(value, "")
```

**Usage:**
- Book Title (required)
- Book Author (required)
- Member First Name (required)
- Member Last Name (required)

---

### DL-VAL-003: Numeric PIN Input Validation

**Location:** Login.xaml.vb → TxtPIN_PreviewTextInput()

**Decision Point:** Allow only numeric characters in PIN field

```vb
' Regex check: [^0-9] means "not a digit"
IF Regex.IsMatch(e.Text, "[^0-9]") THEN
    ' Non-numeric character detected
    e.Handled = True  ' Reject input
ELSE
    ' Numeric character (0-9)
    e.Handled = False  ' Accept input
END IF
```

**Logic:**
- Pattern `[^0-9]` matches any non-digit
- If match found → Input rejected
- If no match → Input accepted

**Effect:** User cannot type letters, symbols, or spaces in PIN field

---

## Circulation Decision Logic

### DL-CIRC-001: Book Availability Check

**Location:** Inferred from BookService methods

**Decision Point:** Determine if book can be borrowed

```vb
' Querying book status
IF book.AVAILABLE = 1 THEN
    ' Book is available
    Allow borrowing operation
ELSE
    ' Book is borrowed (AVAILABLE = 0)
    Do not allow borrowing
    Show book is unavailable
END IF
```

**Database Field:**
- AVAILABLE = 1 → Book on shelf, can be borrowed
- AVAILABLE = 0 → Book checked out, unavailable

**Note:** No explicit code enforcement in service layer; validation likely done in UI

---

### DL-CIRC-002: Member Borrowing Limit Check

**Location:** MISSING - Not implemented

**Expected Decision Point:**

```vb
' Expected but NOT FOUND in code
IF member.CurrentBorrowedCount < member.MaxBooks THEN
    ' Under limit
    Allow book borrow
ELSE
    ' At or over limit
    Reject borrow
    Show error: "Member has reached borrowing limit"
END IF
```

**Implementation Status:** ❌ **NOT IMPLEMENTED**

**Risk:** Members can borrow unlimited books; MaxBooks field is not enforced

---

### DL-CIRC-003: Outstanding Dues Check

**Location:** MISSING - Not implemented

**Expected Decision Point:**

```vb
' Expected but NOT FOUND in code
IF member.Dues > 0 THEN
    ' Member has outstanding dues
    Show warning
    Optionally block borrowing
ELSE
    ' No dues
    Allow borrowing
END IF
```

**Implementation Status:** ❌ **NOT IMPLEMENTED**

**Risk:** Members with fines can continue borrowing

---

## UI State Decision Logic

### DL-UI-001: Form Dialog Visibility

**Location:** Dashboard.xaml.vb → Dialog event handlers

**Decision Point:** Control FAB (Floating Action Button) state based on dialog visibility

```vb
' When form dialog closes
IF BookFormDialog.IsOpen = False OR MemberFormDialog.IsOpen = False THEN
    ' Dialog is closed
    FAB.IsEnabled = True
END IF
```

**Logic:**
- Dialog open → Disable FAB (prevent new dialogs)
- Dialog closed → Enable FAB (allow opening dialogs)

---

### DL-UI-002: Camera State Management

**Location:** Dashboard.xaml.vb → Various event handlers

**Decision Logic:**

```
Action: Open BookForm or MemberForm
├─ Stop camera
├─ Stop timer
└─ Disable FAB

Action: Close BookForm or MemberForm
├─ Stop camera (cleanup)
├─ Wait 100ms (delay)
├─ Restart camera
├─ Restart timer
└─ Enable FAB

Action: Open MemberPopup, AdminPopup, or ViewBook
├─ Keep camera running (no stop)
└─ Continue QR scanning

Action: Close MemberPopup, AdminPopup, or ViewBook
├─ Stop camera
├─ Wait 100ms
├─ Restart camera
└─ Restart timer
```

**Reason for Different Handling:**
- Forms: Stop camera during data entry (performance)
- Popups: Keep camera for QR scanning workflow (borrow/return)

---

### DL-UI-003: Dashboard Statistics Update

**Location:** Dashboard.xaml.vb → DashBoard_GotFocus()

**Decision Point:** When to update dashboard statistics

**Trigger Events:**
```vb
Handles Me.Loaded
Handles MemberPopupDialog.DialogClosing
Handles MemberPopup.Unloaded
Handles MemberFormDialog.DialogClosing
Handles MemberForm.Unloaded
Handles BookFormDialog.DialogClosing
Handles BookForm.Unloaded
Handles ViewBookDialog.DialogClosing
Handles BookView.Unloaded
```

**Action on any trigger:**
```vb
LblTotalMembers.Text = Await MemberService.TotalMembers()
LblTotalIssued.Text = Await BookService.TotalBooksIssued()
LblTotalBooks.Text = Await BookService.TotalBooks()
```

**Logic:** Update statistics whenever a form/dialog closes (data may have changed)

---

### DL-UI-004: PIN Dot Visual Feedback

**Location:** Login.xaml.vb → TxtPIN_TextChanged()

**Decision Tree for Visual Feedback:**

```
PIN Length = 0
└─ Clear all dots (white background)

PIN Length = 1
├─ Clear all dots
└─ Fill dot 1 (black)

PIN Length = 2
├─ Clear all dots
└─ Fill dots 1, 2 (black)

PIN Length = 3
├─ Clear all dots
└─ Fill dots 1, 2, 3 (black)

PIN Length = 4
├─ Clear all dots
├─ Fill all 4 dots (black)
└─ Trigger PIN validation
```

**Visual Pattern:** Clear all dots first, then fill appropriate number

---

## Book Management Decision Logic

### DL-BOOK-001: Add vs Edit Mode

**Location:** BookForm.xaml.vb (implied from service methods)

**Decision Point:** Determine if operation is add or edit

```vb
' Check if ISBN exists in database
count = BookService.GetNumber(ISBN)

IF count = 0 THEN
    ' ISBN not found - NEW BOOK
    Mode = "Add"
    Enable: Number of Copies field
    Action: BookService.AddBook()
ELSE
    ' ISBN exists - EDIT EXISTING
    Mode = "Edit"
    Disable: Number of Copies field (not applicable)
    Load: Existing book data
    Action: BookService.EditBooks()
END IF
```

**Impact of Edit:**
- Updates ALL copies with that ISBN
- Cannot edit individual book copies

---

### DL-BOOK-002: ISBN Validation Scope

**Location:** BookForm validation

**Decision Point:** When to apply ISBN validation

```vb
' On field blur/focus lost
IF ISBN field loses focus THEN
    IF ISBN.Length != 10 THEN
        Show validation error
        Prevent form submission
    END IF
END IF

' On form submit
IF Submitting form THEN
    IF ISBN.Length != 10 THEN
        Block submission
        Highlight error
    END IF
END IF
```

---

## Semester Management Decision Logic

### DL-SEM-001: Semester Rollover

**Location:** AdminService.vb → ChangeSem()

**Decision Logic:**

```sql
-- Step 1: Delete graduating students
DELETE FROM MEMBER WHERE SEM = 6

-- Step 2: Increment remaining students
UPDATE MEMBER SET SEM = SEM + 1 WHERE SEM > 0
```

**Condition:** `WHERE SEM > 0`
- SEM > 0 → Active student, increment semester
- SEM = 0 → Inactive/special status (not incremented)

**Effect:**
- SEM 1 → 2
- SEM 2 → 3
- SEM 3 → 4
- SEM 4 → 5
- SEM 5 → 6
- SEM 6 → DELETED
- SEM 0 → 0 (unchanged)

---

## Error Handling Decision Logic

### DL-ERR-001: Exception Handling Pattern

**Location:** All service methods

**Decision Pattern:**

```vb
Try
    ' Database operation
    connection.Open()
    ' Execute query
    RETURN result
Catch ex As Exception
    ' Show error to user
    MsgBox(ex.ToString())
    ' Re-throw exception
    Throw
Finally
    ' Always close connection
    query.Connection.Close()
End Try
```

**Decision Points:**
1. Exception caught → Show message box
2. Exception caught → Re-throw (let caller handle)
3. Finally → Always execute cleanup

---

### DL-ERR-002: QR Decode Exception Handling

**Location:** QRDecoder.vb → ScanQr()

**Decision Pattern:**

```vb
Try
    result = reader.Decode(frame)
    string = result.ToString()
Catch ex As ArgumentNullException
    ' Silently ignore - frame is null
Catch ex As NullReferenceException
    ' Silently ignore - no QR found
Catch ex As Exception
    ' Show other errors
    MsgBox(ex.Message)
End Try
```

**Logic:**
- Expected exceptions (no QR found) → Ignore silently
- Unexpected exceptions → Show error message

---

## Related Documentation

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Error Handling](error-handling.md)
- [Program Structure](../reference/program-structure.md)

---

*This decision logic documentation captures all conditional branching, validation logic, and decision points based on static code analysis.*
