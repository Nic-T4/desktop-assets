# Karabiner modifications — work MacBook Pro reference

Extracted 3 November 2026 from the selected “Default profile” on your personal Mac. These are configured mappings; they have not been tested on the work Mac.

55 enabled rule entries consolidate to 29 distinct rules. There are no simple modifications or function-key mappings in this profile.

Option is the Mac equivalent of Alt. “Forward Delete” means the separate Delete key on an external keyboard; on a MacBook keyboard it is normally Fn + Backspace.

## Enabled mappings

| Rule name in Karabiner | Press | Sends | Scope |
|---|---|---|---|
| Map Shift + Backspace to Forward Delete | Shift + Backspace | Forward Delete | All apps |
| Map = and Backspace to Forward Delete | = + Backspace | Forward Delete | All apps |
| CapsLock => Cmd+up (Go back) (Only in Finder) | Caps Lock | Cmd + ↑ | Finder only |
| Return => Cmd+o (Open) (Only in Finder) | Return | Right Cmd + ; | Finder only |
| F2 => Return (Rename) (Only in Finder) | F2 | Return | Finder only |
| Delete => Cmd+backspace (Delete) (Only in Finder) | Forward Delete | Cmd + Backspace | Finder only |
| Cmd+Tab => Cmd+Alt+0 (Reassigned command for opening Mission control) | Cmd + Tab | Cmd + Option + 0 | All apps |
| PC-Style Control+CapsLock | Ctrl + Caps Lock | Option + Caps Lock | Except IDEs, remote/VM apps and terminals |
| End key to the end of the line (Control + e) | End | Ctrl + K | Except JetBrains / Android Studio |
| Home key to the beginning of the line (Control + a) | Home | Ctrl + A | Except JetBrains / Android Studio |
| Option(Alt)+Tab as Switch Application (Command+Tab) | Option + Tab | Cmd + Tab | All apps |
| PC-Style Control+Up/Down/Left/Right | Ctrl + ← | Option + ← | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Control+Up/Down/Left/Right | Ctrl + → | Option + → | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Control+Up/Down/Left/Right | Ctrl + ↑ | Cmd + ↑ | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Control+Up/Down/Left/Right | Ctrl + ↓ | Cmd + ↓ | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Copy/Paste/Cut | Ctrl + C | Cmd + C | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Copy/Paste/Cut | Ctrl + V | Cmd + V | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Copy/Paste/Cut | Ctrl + X | Cmd + X | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Undo | Ctrl + Z | Cmd + Z | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Redo | Ctrl + Y | Cmd + Shift + Z | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Select-All | Ctrl + A | Cmd + A | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Save | Ctrl + D | Cmd + D | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style New | Ctrl + J | Cmd + J | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Reload(F5, Ctrl+R) | Ctrl + S | Cmd + S | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Reload(F5, Ctrl+R) | F5 | Cmd + S | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style New Tab | Ctrl + F | Cmd + F | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Find | Ctrl + E | Cmd + E | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Find | Ctrl + G | Cmd + G | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Close Window | Ctrl + W | Cmd + W | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Quit Application (Alt+F4 to Command+Q) | Option + F4 | Cmd + Q | Except IDEs and remote/VM apps |
| Control+Shift+Esc Opens Activity Monitor | Ctrl + Shift + Esc | Open Activity Monitor | Except remote/VM apps |
| PC-Style Browser open location (Ctrl+L) | Ctrl + U | Cmd + U | Firefox, Edge, Chrome, Brave and Safari |
| PC-Style Back/Forward (Alt+Left Arrow/Alt+Right Arrow) | Option + ← | Cmd + ← | Firefox, Edge, Chrome, Brave and Safari |
| PC-Style Back/Forward (Alt+Left Arrow/Alt+Right Arrow) | Option + → | Cmd + → | Firefox, Edge, Chrome, Brave and Safari |
| PC-Style Control+Delete/Backspace | Ctrl + Backspace | Option + Backspace | Except IDEs, remote/VM apps, terminals and Emacs |
| PC-Style Control+Delete | Ctrl + Forward Delete | Option + Forward Delete | Except IDEs, remote/VM apps and terminals |
| PC-Style Control+K | Ctrl + N | Cmd + N | Except IDEs, remote/VM apps, terminals and Emacs |

## Differences between labels and actual mappings

- The Finder Return rule says Cmd + O but sends Right Cmd + semicolon.
- The End rule says Ctrl + E but sends Ctrl + K. Depending on the app, Ctrl + K may delete text to the end of the line.
- “PC-Style Save” actually maps Ctrl + D → Cmd + D.
- “PC-Style New” actually maps Ctrl + J → Cmd + J.
- “PC-Style Reload” actually maps Ctrl + S and F5 → Cmd + S.
- “PC-Style New Tab” actually maps Ctrl + F → Cmd + F.
- “PC-Style Find” actually maps Ctrl + E / G → Cmd + E / G.
- “PC-Style Browser open location (Ctrl+L)” actually maps Ctrl + U → Cmd + U.
- “PC-Style Control+K” actually maps Ctrl + N → Cmd + N.

## Work Mac setup considerations

- Cmd + Tab sends Cmd + Option + 0. The rule label identifies this as your custom Mission Control shortcut; that macOS shortcut must also be set on the work Mac for the intended effect.
- The Finder Return mapping may rely on a separate custom app shortcut; its intended Open behavior cannot be established from Karabiner alone.
- Most PC-style shortcuts deliberately exclude terminals, virtual machines, remote desktop apps and certain IDEs. Exact application patterns are preserved in the companion JSON.
- Disabled rules: Backspace → Cmd + Up in Finder (two copies), and one duplicate Forward Delete → Cmd + Backspace rule. Another copy of the latter is enabled.

## Optional import file

`work-mac-complex-modifications.json` contains the 29 distinct enabled rules with their original conditions and actual mappings. It is a Karabiner complex-modification asset, not a full replacement configuration. It preserves the label differences above. No changes have been made to either Mac’s Karabiner settings.
