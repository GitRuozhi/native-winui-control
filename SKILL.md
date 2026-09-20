---
name: native-winui-control
description: Control native WinUI 3 (Windows App SDK) desktop windows from PowerShell using UIAutomation and user32 P/Invoke, with zero dependencies beyond Windows itself. Use for window discovery, accessibility-tree inspection, button clicks, tab and item selection, real-mouse input, and screenshot verification when a native WinUI 3 app cannot be driven through browser automation or vision-based approaches.
---

# Native WinUI Control

Use this skill to control native WinUI 3 (Windows App SDK) desktop
applications from PowerShell. It is intended for AI agents and local desktop
automation where browser-based Playwright does not apply and installing tools
(winapp CLI, WinAppDriver, FlaUI) is not an option.

Zero dependencies: Windows PowerShell 5.1+ or PowerShell 7, the .NET
UIAutomation assemblies that ship with Windows, and `user32.dll` P/Invoke.
Nothing to install, nothing to deploy — the recipes run inline on any
Windows 10/11 machine.

## Verified environment

- Windows PowerShell 5.1 or PowerShell 7 on Windows 10/11.
- .NET `UIAutomationClient` and `UIAutomationTypes` assemblies.
- `System.Drawing` for screen capture.
- `user32.dll` P/Invoke for foreground, cursor, and mouse events.

Field-tested end-to-end against a real WinUI 3 app across versions; see
`references/verified-apps.md` for the per-app notes, including which details
survived a 14-version jump and which broke.

## How WinUI 3 windows look to UIA

Facts that make targeting reliable — and pitfalls that break naive scripts:

- Every WinUI 3 desktop app's top-level window has the class
  `WinUIDesktopWin32WindowClass`. It is created and owned by the XAML
  runtime, so it is stable across apps and versions.
- All WinUI 3 apps share that class name. Never take the first match —
  filter by `Current.Name` (the window title) as well.
- Some apps open extra top-level windows (dialogs, tools windows) with
  similar titles. Match the main window with an exact title comparison and
  treat everything else as a separate target.
- `ListItem` and similar elements may expose the view-model type name
  (`…ViewModels.SomeItem`) as their UIA `Name` instead of the display name.
  When the names look like type names, dig display text out of the item's
  descendant elements before matching.
- WebView2 islands, canvas-style custom controls, and owner-drawn regions may
  expose almost nothing usable. Fall back to real mouse input from fresh
  bounding rectangles.

## Workflow

### 1. Load dependencies

```powershell
Add-Type -AssemblyName UIAutomationClient,UIAutomationTypes
Add-Type -AssemblyName System.Drawing

$user32 = Add-Type -MemberDefinition @'
[System.Runtime.InteropServices.DllImport("user32.dll")]
public static extern bool SetProcessDPIAware();

[System.Runtime.InteropServices.DllImport("user32.dll")]
public static extern bool SetForegroundWindow(System.IntPtr h);

[System.Runtime.InteropServices.DllImport("user32.dll")]
public static extern void SetCursorPos(int x, int y);

[System.Runtime.InteropServices.DllImport("user32.dll")]
public static extern void mouse_event(int flags, int dx, int dy, int data, System.IntPtr extraInfo);
'@ -Name NativeWin32 -PassThru

[void]$user32::SetProcessDPIAware()
```

### 2. Find the target window

Do not use the first WinUI window blindly. Multiple WinUI applications can
share the same class name, so filter by `Current.Name`.

```powershell
$root = [System.Windows.Automation.AutomationElement]::RootElement
$classCondition = New-Object System.Windows.Automation.PropertyCondition(
    [System.Windows.Automation.AutomationElement]::ClassNameProperty,
    'WinUIDesktopWin32WindowClass')

$candidates = $root.FindAll(
    [System.Windows.Automation.TreeScope]::Children,
    $classCondition)

$window = @(
    $candidates |
        Where-Object { $_.Current.Name -eq 'Your App Title' }
)[0]

if ($null -eq $window) {
    throw 'Target window was not found.'
}
```

### 3. Inspect the accessibility tree before acting

Element indexes and coordinates are valid only for the latest observation.
Refresh after every action that can change layout or selection.

```powershell
$elements = $window.FindAll(
    [System.Windows.Automation.TreeScope]::Descendants,
    [System.Windows.Automation.Condition]::TrueCondition)

foreach ($element in $elements) {
    [pscustomobject]@{
        Type         = $element.Current.ControlType.ProgrammaticName
        Name         = $element.Current.Name
        AutomationId = $element.Current.AutomationId
        Patterns     = $element.GetSupportedPatterns() -join ','
        Enabled      = $element.Current.IsEnabled
    }
}
```

Use the output to decide whether to use UIA patterns or real-mouse input.

### 4. Match controls by AutomationId, then act with patterns

Prefer `AutomationId` over display-name matching: display names change with
localization, whitespace, and app version, while AutomationIds stay stable.
Fall back to display name only when no AutomationId exists.

```powershell
$buttonCondition = New-Object System.Windows.Automation.PropertyCondition(
    [System.Windows.Automation.AutomationElement]::ControlTypeProperty,
    [System.Windows.Automation.ControlType]::Button)

$buttons = $window.FindAll(
    [System.Windows.Automation.TreeScope]::Descendants,
    $buttonCondition)

$button = @($buttons | Where-Object { $_.Current.AutomationId -eq 'ConfirmButton' })[0]
$invoke = $button.GetCurrentPattern(
    [System.Windows.Automation.InvokePattern]::Pattern)
$invoke.Invoke()
```

Prefer `TryGetCurrentPattern` when the control type or pattern support is not
certain.

### 5. Select tabs, list items, and toggleable entries

Title-bar tabs, navigation items, and list rows are typically `ListItem`
elements supporting `SelectionItemPattern`. Remember: their `Current.Name`
may be a view-model type name — dig the display text from descendants when
matching by label.

```powershell
$listCondition = New-Object System.Windows.Automation.PropertyCondition(
    [System.Windows.Automation.AutomationElement]::ControlTypeProperty,
    [System.Windows.Automation.ControlType]::ListItem)

$listItems = @($window.FindAll(
    [System.Windows.Automation.TreeScope]::Descendants,
    $listCondition))

$target = $listItems[7]   # pick by inspection, not by guesswork
$selection = $target.GetCurrentPattern(
    [System.Windows.Automation.SelectionItemPattern]::Pattern)
$selection.Select()
```

After selection, refresh the UIA tree before using new indexes, and confirm
the flip by reading `IsSelected` from a fresh observation:

```powershell
$p = $null
if ($target2.TryGetCurrentPattern(
    [System.Windows.Automation.SelectionItemPattern]::Pattern, [ref]$p)) {
    $p.Current.IsSelected
}
```

### 6. Real mouse input

Use real mouse input for controls that do not expose a usable UIA pattern,
such as topology/canvas nodes or right-click menus.

```powershell
$bounds = $element.Current.BoundingRectangle
$centerX = [int]($bounds.X + $bounds.Width / 2)
$centerY = [int]($bounds.Y + $bounds.Height / 2)

[void]$user32::SetForegroundWindow(
    [System.IntPtr]$window.Current.NativeWindowHandle)
Start-Sleep -Milliseconds 600

$user32::SetCursorPos($centerX, $centerY)

# Left click
$user32::mouse_event(0x0002, 0, 0, 0, [System.IntPtr]::Zero)
$user32::mouse_event(0x0004, 0, 0, 0, [System.IntPtr]::Zero)

# Right click
$user32::mouse_event(0x0008, 0, 0, 0, [System.IntPtr]::Zero)
$user32::mouse_event(0x0010, 0, 0, 0, [System.IntPtr]::Zero)
```

Always get a fresh `BoundingRectangle` from the latest UIA observation.

### 7. Screenshot verification

```powershell
[void]$user32::SetForegroundWindow(
    [System.IntPtr]$window.Current.NativeWindowHandle)
Start-Sleep -Milliseconds 700

$bounds = $window.Current.BoundingRectangle
$bitmap = New-Object System.Drawing.Bitmap(
    [int]$bounds.Width,
    [int]$bounds.Height)

$graphics = [System.Drawing.Graphics]::FromImage($bitmap)
$graphics.CopyFromScreen(
    [int]$bounds.X,
    [int]$bounds.Y,
    0,
    0,
    $bitmap.Size)

$bitmap.Save('C:\path\to\shot.png', [System.Drawing.Imaging.ImageFormat]::Png)
$graphics.Dispose()
$bitmap.Dispose()
```

Call `SetProcessDPIAware` before capture. On high-DPI systems, missing DPI
awareness can produce wrong coordinates or an offset screenshot.

### 8. Verify that a launched app actually started

A spawned process alone is not evidence of a running app. Poll the process:
success requires `MainWindowHandle -ne 0` and a `MainWindowTitle` equal to
the expected title (or at least non-empty). A process with handle `0` after
a reasonable wait is a failed or stuck launch.

## Important rules

- Match controls by `AutomationId` first; use display names only as a
  fallback, and re-verify them on each app version.
- Use `[System.Windows.Automation.TreeScope]::Children` rather than the
  string `'Children'` where practical.
- Keep dropdown expansion and item selection in the same PowerShell process.
- Do not reuse element indexes, screenshot IDs, or coordinates after the UI
  changes.
- Reobserve after every action.
- Do not assume a WinUI control supports `ValuePattern`; inspect
  `GetSupportedPatterns()` first.
- Use `SetForegroundWindow` before mouse and screenshot actions.
- Do not use this skill for real storage-structure or data mutation unless
  the user explicitly asked for it. Prefer navigation-level and read-back
  operations.
