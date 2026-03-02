# WPF-Specific Documentation

> [← Back to README](../../README.md) | [SQL Server Docs →](../sql-server/database-schema.md)

---

## 1. Material Design Theming

### Application-Level Theme Configuration (`Application.xaml`)

```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source=".../MaterialDesignTheme.PopupBox.xaml" />
    <ResourceDictionary Source=".../MaterialDesignTheme.Light.xaml" />
    <ResourceDictionary Source=".../MaterialDesignTheme.Defaults.xaml" />
    <ResourceDictionary Source=".../MaterialDesignColor.amber.xaml" />   <!-- Primary -->
    <ResourceDictionary Source=".../MaterialDesignColor.pink.xaml" />    <!-- Accent -->
</ResourceDictionary.MergedDictionaries>
```

| Theme Property | Value |
|---------------|-------|
| **Primary Color** | Amber |
| **Accent Color** | Pink |
| **Base Theme** | Light |
| **Font Family** | Roboto (set on each Window element) |
| **Font Size** | 13 (base) |

**Commented-out custom colors** exist in `Application.xaml` for a blue/indigo theme (lines 20-29).

---

## 2. XAML Animation Patterns

### 2.1 Splash Screen Book Animation (`StartUp.xaml`)

**Storyboard:** `bookopoen` (note: typo in name)
- **Type:** `DoubleAnimationUsingKeyFrames` on `ScaleTransform.ScaleX` and `TranslateTransform`
- **Target:** SVG book page paths (`path12_Copy`, `path12_Copy1`, `path12_Copy2`)
- **Behavior:** Book pages flip open with scale and translate transforms at staggered timings (0.4s, 0.8s, 1.1s)
- **Speed:** `SpeedRatio="0.75"`
- **Repeat:** `RepeatBehavior="Forever"` — loops continuously during splash
- **Trigger:** `FrameworkElement.Loaded` event via `EventTrigger`

### 2.2 Login Text Animation (`Login.xaml`)

**Storyboard:** `moveText` (referenced in `Login.xaml.vb`)
- **Behavior:** Slides text element on successful QR scan
- **Trigger:** Programmatic via `BeginStoryboard(_movetxt)` in `UpdateScreen()`

---

## 3. Material Design Components Used

### 3.1 DialogHost (`DashBoard.xaml`)

The DashBoard window uses multiple `materialDesign:DialogHost` controls for modal dialogs:

| Dialog Host Name | Content | CloseOnClickAway |
|-----------------|---------|------------------|
| `BookFormDialog` | `BookForm` UserControl | True |
| `MemberFormDialog` | `MemberForm` UserControl | True |
| `ViewBookDialog` | `ViewBook` UserControl | True |
| `MemberPopupDialog` | `MemberPopup` UserControl | True |
| `AdminPopupDialog` | `AdminPopup` UserControl | True |

**Pattern:** Each dialog host wraps a `UserControl` instance. Open/close is managed via `IsOpen` property from code-behind.

### 3.2 PopupBox FAB (`DashBoard.xaml`)

```xml
<materialDesign:PopupBox x:Name="FAB"
    Style="{StaticResource MaterialDesignMultiFloatingActionAccentPopupBox}"
    PlacementMode="TopAndAlignCentres">
    <StackPanel>
        <Button x:Name="BtnAddMember" ToolTip="ADD MEMBER">
            <materialDesign:PackIcon Kind="Account" />
        </Button>
        <Button x:Name="BtnAddBook" ToolTip="ADD BOOK">
            <materialDesign:PackIcon Kind="BookVariant" />
        </Button>
    </StackPanel>
</materialDesign:PopupBox>
```

- **Style:** Multi-FAB with accent color (pink)
- **Icons:** MaterialDesign PackIcons (Account, BookVariant)
- **Behavior:** FAB disabled when any dialog is open

### 3.3 Snackbar (`DashBoard.xaml`)

```xml
<materialDesign:Snackbar x:Name="Snackbar" 
    MessageQueue="{materialDesign:MessageQueue}" />
```

- **Usage:** Notifications with optional action buttons (e.g., "PRINT QR", "VIEW")
- **Shared Queue:** `DashBoard.SnackBarMessageQueue` is `Public Shared` for access from other components
- **Action Callbacks:** Lambda subs passed to `Enqueue()` for snackbar button actions

### 3.4 Cards (`DashBoard.xaml`)

Three statistics cards using `materialDesign:Card`:
- Total Books (`LblTotalBooks`)
- Books Issued (`LblTotalIssued`)
- Total Members (`LblTotalMembers`)

Properties: `ShadowAssist.ShadowDepth="Depth5"`, `MinWidth="250"`, `MinHeight="350"`

### 3.5 ShadowAssist

Used on background card: `materialDesign:ShadowAssist.ShadowDepth="Depth0"` for flat background.

---

## 4. Window Configuration Patterns

| Window | WindowStyle | WindowState | ResizeMode | Startup Location |
|--------|------------|-------------|------------|-----------------|
| StartUp | None | Normal | NoResize | CenterScreen |
| Login | (default) | Normal | (default) | CenterScreen |
| DashBoard | None | Maximized | (default) | CenterScreen |

**DashBoard specifics:**
- `WindowStyle="None"` — no title bar or borders
- `WindowState="Maximized"` — full screen
- Alt+F4 disabled via `KeyDown` handler
- Only exit: scan admin QR while admin dialog is open

---

## 5. SVG-to-XAML Graphics

The splash screen (`StartUp.xaml`) contains extensive SVG paths converted to XAML `<Path>` elements for the "CARREL" logo and open-book graphic. These are the largest contributor to the file's 403 LOC.

**Elements:** `path3` through `path12_Copy2` (13 Path elements)
- Book spine, pages, and cover rendered as vector paths
- Text "CARREL" rendered as letter outlines (C, A, R, R, E, L)
- Fill colors use theme brushes: `{DynamicResource PrimaryHueDarkBrush}`

---

## 6. WPF Validation Binding Pattern

ValidationRules are bound in XAML:
```xml
<TextBox>
    <TextBox.Text>
        <Binding UpdateSourceTrigger="PropertyChanged">
            <Binding.ValidationRules>
                <local:NotEmpty />
            </Binding.ValidationRules>
        </Binding>
    </TextBox.Text>
</TextBox>
```

Combined with `PreviewTextInput` regex handlers in code-behind for input character filtering.

---

## 7. Audio Integration

- **File:** `Resources/ScannerBeep.wav`
- **Usage:** `My.Computer.Audio.Play(My.Resources.ScannerBeep, AudioPlayMode.Background)`
- **Trigger:** Plays on every successful QR scan in Login and DashBoard

---

> [← Back to README](../../README.md) | [SQL Server Docs →](../sql-server/database-schema.md)

*Generated by ATX Comprehensive Codebase Analysis*
