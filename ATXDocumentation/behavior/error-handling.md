# Error Handling Documentation

## Table of Contents
- [Overview](#overview)
- [Error Handling Patterns](#error-handling-patterns)
- [Exception Types and Handling](#exception-types-and-handling)
- [User Feedback Mechanisms](#user-feedback-mechanisms)
- [Recovery Strategies](#recovery-strategies)
- [Error Handling Gaps](#error-handling-gaps)

## Overview

This document analyzes the error handling strategies, exception management patterns, and error recovery mechanisms in the Carrel Library Management System based on static code analysis. The system uses a combination of Try/Catch blocks, message boxes, and visual feedback for error communication.

---

## Error Handling Patterns

### Pattern 1: Database Operation Error Handling

**Location:** All service layer classes (BookService, MemberService, AdminService, etc.)

**Standard Pattern:**

```vb
Try
    connection.Open()
    ' Execute database operation
    RETURN result
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
Finally
    query.Connection.Close()
End Try
```

**Characteristics:**
- **Catch all exceptions:** Generic `Exception` catch (not specific exceptions)
- **User notification:** Message box shows full exception details
- **Re-throw:** Exception propagated to caller after display
- **Guaranteed cleanup:** Finally block ensures connection closure

**Example from BookService.AddBook:**
```vb
Friend Shared Async Function AddBook(book As Object, number As Integer) As Task(Of Integer)
    Dim connection = New SqlConnection(...)
    Dim query = New SqlCommand(...)
    Try
        query.Parameters.Add(...)
        connection.Open()
        Return Await query.ExecuteNonQueryAsync()
    Catch ex As Exception
        MsgBox(ex.ToString())  ' Show full exception
        Throw                  ' Re-throw for caller
    Finally
        query.Connection.Close()  ' Always close
    End Try
End Function
```

---

### Pattern 2: Silent Exception Handling (QR Scanning)

**Location:** QRDecoder.vb → ScanQr()

**Selective Catch Pattern:**

```vb
Public Function ScanQr(frame As Bitmap) As String
    Try
        _result = _reader.Decode(frame)
        _string = _result.ToString.Trim
    Catch ex As ArgumentNullException
        ' Silently ignore - frame may be null
    Catch ex As NullReferenceException
        ' Silently ignore - no QR code in frame
    Catch ex As Exception
        MsgBox(ex.Message)  ' Show unexpected errors
    End Try
    Return _string  ' May return Nothing if no QR found
End Function
```

**Characteristics:**
- **Expected exceptions ignored:** ArgumentNullException, NullReferenceException
- **Unexpected exceptions shown:** Generic Exception displays error
- **Graceful degradation:** Returns Nothing instead of crashing

**Rationale:**
- QR not always present in frame → Expected condition
- No need to alert user for every frame without QR
- Only alert for genuine errors (camera failure, etc.)

---

### Pattern 3: UI Event Handler Error Pattern

**Location:** UI code-behind files (Login.xaml.vb, DashBoard.xaml.vb)

**Try/Catch with No Re-throw:**

```vb
Public Async Sub QrScanned(qrString As String)
    Try
        ' Parse and process QR
        If qrString.Contains("ADM") Then
            ' Process admin QR
        End If
    Catch ex As Exception
        MsgBox(ex.ToString)  ' Show error
        ' No Throw - stop propagation
    End Try
End Sub
```

**Characteristics:**
- **Catch and stop:** Exception not propagated
- **User notification:** Message box displayed
- **Continue execution:** UI remains responsive

---

## Exception Types and Handling

### Database Exceptions

#### SQL Connection Exceptions

**Source:** SqlConnection.Open()

**Possible Exceptions:**
- `SqlException` - Database connection failure
- `InvalidOperationException` - Connection already open
- `ConfigurationErrorsException` - Invalid connection string

**Current Handling:**
```vb
' Generic catch - treats all database errors the same
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
```

**Impact:**
- User sees technical error message (connection string, SQL server name, etc.)
- **Security risk:** Exposes internal implementation details
- No user-friendly error messages
- No specific recovery actions based on error type

---

#### SQL Query Execution Exceptions

**Source:** SqlCommand.ExecuteNonQuery(), ExecuteScalar(), ExecuteReader()

**Possible Exceptions:**
- `SqlException` - Query syntax error, constraint violation, timeout
- `InvalidOperationException` - Connection not open
- `InvalidCastException` - Type conversion failure

**Current Handling:**
```vb
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
```

**Missing Handling:**
- Constraint violations (unique key, foreign key)
- Timeout errors
- Deadlock detection
- Transaction rollback

---

### JSON Serialization Exceptions

**Source:** JsonConvert.SerializeObject()

**Possible Exceptions:**
- `JsonSerializationException` - Object cannot be serialized
- `ArgumentNullException` - Null object passed

**Current Handling:**
```vb
' No explicit handling in service methods
' Falls into generic Exception catch
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
```

**Risk:** If serialization fails, user sees JSON error message (confusing)

---

### Camera/Video Exceptions

**Source:** AForge.Video operations

**Possible Exceptions:**
- `ArgumentException` - Invalid camera index
- `InvalidOperationException` - Camera already started
- `ExternalException` - Camera hardware failure

**Current Handling:**

```vb
' Camera.StartCamera()
Try
    videoDevices = New FilterInfoCollection(FilterCategory.VideoInputDevice)
    camera = New VideoCaptureDevice(videoDevices(0).MonikerString)
    camera.Start()
    AddHandler camera.NewFrame, New NewFrameEventHandler(AddressOf Capturer)
Catch ex As Exception
    MsgBox("Camera not found!")  ' Generic message
End Try
```

**Characteristics:**
- **User-friendly message:** "Camera not found!" (good)
- **No re-throw:** Continues without camera (degrades gracefully)
- **Loss of functionality:** Login impossible without camera

---

### QR Decoding Exceptions

**Source:** ZXing BarcodeReader.Decode()

**Handled Exceptions:**

1. **ArgumentNullException**
   - **Cause:** Frame bitmap is null
   - **Handling:** Catch silently, continue scanning
   - **Recovery:** Next frame may be valid

2. **NullReferenceException**
   - **Cause:** No QR code found in frame
   - **Handling:** Catch silently, continue scanning
   - **Recovery:** Wait for QR to appear

3. **Generic Exception**
   - **Cause:** Unexpected error
   - **Handling:** Show message box
   - **Recovery:** Continue scanning

**Code:**
```vb
Try
    _result = _reader.Decode(frame)
    _string = _result.ToString.Trim
Catch ex As ArgumentNullException
    ' Silent - expected condition
Catch a As NullReferenceException
    ' Silent - no QR in frame
Catch ex As Exception
    MsgBox(ex.Message)  ' Alert user of real problem
End Try
```

---

### Validation Exceptions

**Source:** WPF ValidationRule implementations

**Exception Handling:** None (validation returns ValidationResult)

**Pattern:**
```vb
' NotEmpty.vb
Public Overrides Function Validate(value As Object, cultureInfo As CultureInfo) As ValidationResult
    Return If(String.IsNullOrWhiteSpace((If(value, "")).ToString()), 
              New ValidationResult(False, "Field is required."), 
              ValidationResult.ValidResult)
End Function
```

**No exceptions thrown:** Validation errors communicated via ValidationResult, not exceptions

---

## User Feedback Mechanisms

### Message Boxes (Primary Method)

**Usage Pattern:**

```vb
' Error notification
MsgBox(ex.ToString())

' Error with context
MsgBox("Failed to Update database")

' Validation error
MsgBox("Wrong Pin!")

' Invalid action
MsgBox("Invalid Card! Please scan an Admin card.")
```

**Characteristics:**
- **Blocking:** User must dismiss before continuing
- **Modal:** Interrupts workflow
- **No styling:** Default system message box
- **Full stack traces:** Technical details shown to users

**User Experience Issues:**
- Technical jargon in error messages
- Stack traces intimidating to non-technical users
- Exposes internal implementation details
- No error codes or help references

---

### Visual Feedback

#### Background Color Change

**Location:** Login.xaml.vb → Admin not found

```vb
' Change background to indicate error
Me.Background = Brushes.OrangeRed
txtLoginInstruction.Text = "Admin not found"
```

**Duration:** 2-second delay, then revert to scanning

---

#### Snackbar Messages (Material Design)

**Location:** Dashboard.xaml.vb

**Usage:**
```vb
' Assign snackbar message queue
SnackBarMessageQueue = Snackbar.MessageQueue

' In forms: Show success/error messages
DashBoard.SnackBarMessageQueue.Enqueue("Book added successfully")
```

**Characteristics:**
- **Non-blocking:** Appears briefly, auto-dismisses
- **User-friendly:** Material Design styling
- **Context-aware:** Appears at appropriate location
- **Success/info only:** Not used for critical errors

---

#### Validation Visual Indicators

**WPF Validation:**
- Red border around invalid fields
- Validation message tooltip
- Form submission blocked
- Real-time feedback on field blur

**Example:**
```xml
<!-- ISBN field with validation -->
<TextBox>
    <TextBox.Text>
        <Binding Path="ISBN" UpdateSourceTrigger="PropertyChanged">
            <Binding.ValidationRules>
                <validation:ISBNLength/>
            </Binding.ValidationRules>
        </Binding>
    </TextBox.Text>
</TextBox>
```

---

### Audio Feedback

**Scanner Beep Sound:**

```vb
' On successful QR scan
My.Computer.Audio.Play(My.Resources.ScannerBeep, AudioPlayMode.Background)
```

**Usage:**
- Successful QR code scan
- Book borrow confirmation
- Book return confirmation

**User Experience:** Provides immediate auditory confirmation

---

## Recovery Strategies

### Automatic Recovery

#### QR Scanning Loop Recovery

**Strategy:** Continuous retry until success

```vb
' Timer-based scanning loop
Public Sub SendImage_Tick() Handles _sendImage.Tick
    Dim qrDecoder As New QRDecoder
    Dim qrString = ""
    qrString = qrDecoder.ScanQR(_camera.frame)
    Try
        If qrString <> "" Then
            ' QR found - process
            QrScanned(qrString)
        End If
        ' If empty, loop continues automatically
    Catch ex As Exception
        MsgBox(ex.ToString)
    End Try
End Sub
```

**Recovery:** Timer continues running even after errors; next tick retries

---

#### Camera Restart on Dialog Close

**Strategy:** Reinitialize camera when UI state changes

```vb
Public Async Sub Dialog_DialogClosing() Handles ViewBookDialog.DialogClosing
    StopCameraAndTimer()
    Await Task.Delay(100)  ' Brief delay for cleanup
    StartCameraAndTimer()  ' Restart camera
    FAB.IsEnabled = True
End Sub
```

**Recovery:** If camera glitches, closing/reopening dialog restarts it

---

### Manual Recovery

#### Retry After Failure

**Login PIN Error:**
```vb
If _loginService.MatchPIN(_admin.UID, PIN) = 1 Then
    ' Success
    OpenDashboard()
Else
    ' Failure
    MsgBox("Wrong Pin!")
    TxtPIN.Clear()  ' Clear field for retry
End If
```

**Recovery:** User can immediately retry with correct PIN

---

#### Form Reopening

**Pattern:** Error in form keeps form open for correction

```vb
Try
    Await BookService.AddBook(book, count)
    ' Success - close form
    CloseForm()
Catch ex As Exception
    ' Error - keep form open
    MsgBox(ex.ToString())
    ' User can correct and resubmit
End Try
```

**Recovery:** User corrects input and resubmits

---

### Connection Management Recovery

**Finally Block Guarantees Cleanup:**

```vb
Try
    connection.Open()
    ' ... operations ...
Catch ex As Exception
    MsgBox(ex.ToString())
    Throw
Finally
    query.Connection.Close()  ' Always executes
End Try
```

**Recovery:** Connection always closed, preventing connection leaks even on error

---

## Error Handling Gaps

### Gap 1: No Structured Error Logging

**Issue:** Errors only shown in message boxes, not logged

**Missing:**
- Error log file
- Error database table
- Diagnostic logging
- Timestamp tracking
- User action context

**Impact:**
- Cannot diagnose issues after fact
- No audit trail of errors
- Cannot identify patterns or recurring issues

---

### Gap 2: No Error Classification

**Issue:** All errors treated the same (generic Exception)

**Should have:**
- Transient errors (retry automatically)
- Fatal errors (require restart)
- User errors (validation, input)
- System errors (database, network)

**Current:**
```vb
Catch ex As Exception  ' Catches everything
    MsgBox(ex.ToString())
    Throw
```

**Better:**
```vb
Catch ex As SqlException
    ' Database-specific handling
Catch ex As IOException
    ' File/network handling
Catch ex As ValidationException
    ' User input handling
```

---

### Gap 3: No Graceful Degradation

**Issue:** Some failures break entire workflow

**Examples:**
- Camera failure → Cannot login (no fallback)
- Database down → Application unusable (no offline mode)
- QR decode library fails → Cannot authenticate

**Missing:**
- Fallback authentication (manual UID entry)
- Offline mode (cached data)
- Manual entry alternatives

---

### Gap 4: Sensitive Information Exposure

**Issue:** Full exception details shown to users

**Example:**
```vb
MsgBox(ex.ToString())
```

**Exposes:**
- Database connection strings
- Server names and paths
- SQL query text
- Internal class/method names

**Security Risk:** Information useful for attackers

**Should be:**
```vb
' User-friendly message
MsgBox("An error occurred while saving data. Please try again.")
' Log full details securely
LogError(ex)
```

---

### Gap 5: No Retry Logic for Transient Errors

**Issue:** Temporary failures (network hiccup, timeout) not automatically retried

**Current:**
```vb
Catch ex As SqlException
    MsgBox(ex.ToString())
    Throw  ' Give up immediately
```

**Should have:**
```vb
Dim retries = 3
For i = 1 To retries
    Try
        ' Attempt operation
        Return result
    Catch ex As SqlException When IsTransient(ex)
        If i = retries Then Throw
        Await Task.Delay(1000)  ' Wait before retry
    End Try
Next
```

---

### Gap 6: No Validation Error Aggregation

**Issue:** WPF validation shows one error at a time

**Current:** Field-by-field validation feedback

**Better:** Show all validation errors at once (validation summary)

---

### Gap 7: No Database Transaction Management

**Issue:** No explicit transactions, especially in AdminService.ChangeSem

**Current:**
```vb
' Two separate SQL commands - not transactional
Dim query = New SqlCommand("DELETE Member WHERE SEM = 6", connection)
Dim query2 = New SqlCommand("UPDATE Member SET SEM = SEM+1...", connection)
query.ExecuteNonQuery()
query2.ExecuteNonQuery()
```

**Risk:** If UPDATE fails, DELETE has already executed (partial state)

**Should be:**
```vb
Dim transaction = connection.BeginTransaction()
Try
    query.Transaction = transaction
    query2.Transaction = transaction
    query.ExecuteNonQuery()
    query2.ExecuteNonQuery()
    transaction.Commit()
Catch
    transaction.Rollback()
    Throw
End Try
```

---

### Gap 8: No Network Error Handling

**Issue:** LocalDB connection string, but no handling for connection failures

**Missing:**
- Timeout configuration
- Retry on connection failure
- Notification when database unavailable
- Queue operations for later (if offline mode)

---

### Gap 9: No Concurrent Access Error Handling

**Issue:** No handling for multi-user conflicts (optimistic/pessimistic locking)

**Scenario:** Two admins try to borrow same book simultaneously

**Current:** Last writer wins (possible data corruption)

**Missing:**
- Optimistic concurrency (version checking)
- Pessimistic locking (row locking)
- Conflict detection and resolution

---

### Gap 10: No Input Sanitization Error Prevention

**Issue:** Relies solely on parameterized queries, no additional input validation

**Current:** SQL injection prevented by parameters (good)

**Missing:**
- Length validation at service layer
- Character set validation (alphanumeric, etc.)
- Format validation (dates, emails, etc.)
- Business rule validation (MaxBooks limit)

---

## Error Recovery Best Practices Not Followed

### 1. Circuit Breaker Pattern
**Not implemented:** Repeated failures don't trigger circuit breaker

### 2. Bulkhead Pattern
**Not implemented:** One component failure can affect entire system

### 3. Retry with Exponential Backoff
**Not implemented:** No automatic retry for transient failures

### 4. Dead Letter Queue
**Not implemented:** Failed operations lost, not queued for later

### 5. Health Checks
**Not implemented:** No proactive health monitoring

---

## Summary of Error Handling Characteristics

### Strengths ✅
- Consistent Try/Catch/Finally pattern in service layer
- Connection cleanup guaranteed via Finally blocks
- Silent handling of expected QR scanning exceptions
- User-friendly camera error message
- Visual and audio feedback for user actions
- WPF validation framework properly utilized

### Weaknesses ❌
- Generic exception catching (no specific exception types)
- Full exception details exposed to users (security risk)
- No error logging or audit trail
- No structured error classification
- No retry logic for transient errors
- No graceful degradation or fallback mechanisms
- No database transaction management in critical operations
- Message boxes block user (poor UX)
- No offline or degraded operation mode

---

## Recommended Improvements

1. **Implement structured error logging** (file or database)
2. **Create user-friendly error messages** (hide technical details)
3. **Add specific exception handling** (SqlException, IOException, etc.)
4. **Implement retry logic** with exponential backoff
5. **Add database transactions** for multi-step operations
6. **Create fallback mechanisms** (manual UID entry, offline mode)
7. **Replace blocking message boxes** with non-blocking notifications
8. **Add error codes** for support reference
9. **Implement health checks** for proactive monitoring
10. **Add concurrency handling** for multi-user scenarios

---

## Related Documentation

- [Business Logic](business-logic.md)
- [Workflows](workflows.md)
- [Decision Logic](decision-logic.md)
- [Security Vulnerabilities](../technical-debt/security-vulnerabilities.md)

---

*This error handling documentation captures all exception management patterns, recovery strategies, and identified gaps based on static code analysis.*
