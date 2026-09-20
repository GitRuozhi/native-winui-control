# Verified apps

Field notes from driving real WinUI 3 apps with this skill. Add an entry
when you verify a new app or a new version — record what held, what broke,
and the AutomationIds you relied on.

## WinPool (V0.39 → V0.53)

A Windows App SDK desktop app (tiered-storage management). The skill's
recipes were verified end-to-end against V0.53 on 2026-09-20, after
originally being developed against V0.39 — a 14-version jump that usefully
separated the stable facts from the brittle ones.

### What survived V0.39 → V0.53 (stable facts)

- Main window class stays `WinUIDesktopWin32WindowClass`.
- Main window title stays exactly `WinPool`.
- Title-bar tabs are UIA `ListItem` elements and support
  `SelectionItemPattern`; `Select()` flips `IsSelected` correctly.
- `InvokePattern.Invoke()` works on dialog buttons.
- Real mouse clicking on a tab correctly changes selection.
- DPI-aware screenshot capture works (verified on a 1440x900 window).

### What broke across the jump (brittle details)

- **Tab count and labels**: V0.39 had 6 tabs with Chinese display names
  directly on the `ListItem` (`管理 编辑 测试 监控 开发 设置`). V0.53 has 8:
  `硬件` was added and `编辑` split into two. Current order:

  ```text
  0 硬件
  1 管理
  2 存储结构编辑
  3 磁盘分区编辑
  4 测试
  5 监控
  6 开发
  7 设置
  ```

- **ListItem names**: since V0.53, `ListItem` `Current.Name` exposes the
  view-model type name (`WinPool.App.ViewModels.ShellNavigationItem`)
  instead of the display name. Display names must be dug from descendant
  text elements:

  ```powershell
  $displayName = @($listItem.FindAll(
      [System.Windows.Automation.TreeScope]::Descendants,
      [System.Windows.Automation.Condition]::TrueCondition) |
      ForEach-Object { $_.Current.Name } |
      Where-Object { $_ })[0]
  ```

- **First-run dialog**: the welcome dialog is a separate top-level window
  titled `欢迎使用 WinPool ！`, so the main window must be matched with
  `-eq 'WinPool'`, not `-like 'WinPool*'`. Its three buttons carry stable
  AutomationIds:

  | AutomationId  | Purpose            |
  | ------------- | ------------------ |
  | `CloseButton` | dismiss            |
  | `CycleButton` | random theme cycle |
  | `ConfirmButton` | confirm / dismiss |

  A display-name match on the confirm button (`我知道啦`) proved unreliable
  in practice; the AutomationId match did not.

### Product safety boundary

WinPool manages real storage structures. Automation against it stays
limited to navigation-level operations and read-back verification unless
the user explicitly requests otherwise.
