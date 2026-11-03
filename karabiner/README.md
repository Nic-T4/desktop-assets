# Set up your Karabiner shortcuts on the work MacBook Pro

This folder contains your personal Mac’s enabled Karabiner rules, captured on 3 November 2026, with duplicates removed.

- [Shortcut reference](work-mac-karabiner-reference.md): actual key mappings, application exceptions and differences from the rule names.
- [Import file](work-mac-complex-modifications.json): 29 distinct enabled rules, preserving their original order and conditions.

## 1. Install and prepare Karabiner

1. On the work Mac, download and install [Karabiner-Elements](https://karabiner-elements.pqrs.org/).
2. Open it and complete its setup prompts for the required macOS permissions and driver approval.
3. If Karabiner is already configured, back up the existing configuration first: in Finder, choose **Go → Go to Folder**, enter `~/.config/karabiner`, and copy `karabiner.json` somewhere safe, if it exists.
4. In Karabiner’s **Profiles** section, create and select a new profile named **Work Mac — personal shortcuts**. Keep your previous profile available so you can switch back easily.
5. In **Devices**, check that modification is enabled for the built-in keyboard and any external keyboard you intend to use.

## 2. Copy the import file onto the work Mac

On the work Mac, open the [Karabiner folder in desktop-assets](https://github.com/Nic-T4/desktop-assets/tree/main/karabiner). Download the [JSON import file](https://github.com/Nic-T4/desktop-assets/raw/refs/heads/main/karabiner/work-mac-complex-modifications.json) using **Download raw file** on GitHub (or save the linked file). Keep its `.json` extension; avoid saving the GitHub HTML page. You can also download the repository ZIP from **Code → Download ZIP** and use its `karabiner` folder.

1. In Finder, choose **Go → Go to Folder** and enter `~/.config/karabiner`.
2. Open or create the `assets` folder, then open or create its `complex_modifications` subfolder.
3. Copy `work-mac-complex-modifications.json` into that subfolder.

The resulting path is:

```text
~/.config/karabiner/assets/complex_modifications/work-mac-complex-modifications.json
```

Keep the filename as supplied. This is an importable rules asset; do not rename it to `karabiner.json` or use it to replace your main configuration.

## 3. Enable the shortcuts

1. Open **Karabiner-Elements Settings → Complex Modifications**.
2. Click **Add predefined rule** (called **Add rule** in some versions).
3. Find **Personal Mac mappings — work Mac reference (3 November 2026)**.
4. Enable the rules you want. Start with copy/paste/cut, undo, redo, select-all and Option+Tab, then add the remaining rules after reviewing the reference.
5. To reproduce the full exported setup, enable all 29 rules in their listed order. If adding them individually changes the displayed order, reorder them to match the import file. Rule precedence can matter when shortcuts overlap.

Copying the file makes the rules available; enabling them activates them in the selected profile. Import each rule once.

## 4. Configure the shortcuts outside Karabiner

**Mission Control:** your left Cmd+Tab rule sends Cmd+Option+0. On the work Mac, open **System Settings → Keyboard → Keyboard Shortcuts → Mission Control** and assign **Mission Control** to **Cmd+Option+0** if you want Cmd+Tab to open it. Test Cmd+Option+0 directly before enabling the Karabiner rule. Option+Tab is your replacement application switcher.

**Finder Return:** the rule named “Return => Cmd+o (Open)” actually sends **Right Cmd+semicolon**. Test **Cmd+semicolon** in Finder. If it does not open the selected item, inspect the personal Mac’s Finder app shortcuts before recreating that dependency on the work Mac. This export does not include macOS app shortcuts.

**Function keys:** F2 and F5 rules require actual function-key events. If those keys control hardware features, hold **Fn/Globe** when pressing them, or adjust the Mac’s function-key settings.

## 5. Use and check the shortcuts

Try these in an ordinary text editor using disposable text:

| Press | Expected result |
|---|---|
| Ctrl+C / Ctrl+V / Ctrl+X | Copy / paste / cut |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+A | Select all |
| Ctrl+Left / Ctrl+Right | Move by word |
| Ctrl+Backspace | Delete the preceding word |
| Shift+Backspace | Send Forward Delete |
| Option+Tab | Switch applications |
| Ctrl+Shift+Esc | Open Activity Monitor |

In Finder, Caps Lock sends Cmd+Up (go to the parent folder), F2 sends Return (rename), and Forward Delete sends Cmd+Backspace (move to Trash). Test deletion only with a disposable file.

On the MacBook keyboard, Backspace is the key labelled Delete; Forward Delete is normally Fn+Delete. Home/End may require an external keyboard or suitable Fn combinations. Use Karabiner-EventViewer if a combination is not recognised.

Most PC-style rules exclude terminals, remote desktop/VM apps, and selected IDEs; some also exclude Emacs. Browser-specific rules apply to Firefox, Edge, Chrome, Brave and Safari. The exact conditions are in the JSON.

## 6. Review these unusual mappings before enabling them

The export preserves what your personal Mac is configured to send. Several labels describe different shortcuts:

| Rule label | Actual mapping |
|---|---|
| End to end of line (Ctrl+E) | End → Ctrl+K; this may delete text to the end of the line |
| Finder Return to Cmd+O | Return → Right Cmd+semicolon |
| PC-Style Save | Ctrl+D → Cmd+D |
| PC-Style New | Ctrl+J → Cmd+J |
| PC-Style Reload | Ctrl+S or F5 → Cmd+S |
| PC-Style New Tab | Ctrl+F → Cmd+F |
| PC-Style Find | Ctrl+E / Ctrl+G → Cmd+E / Cmd+G |
| Browser open location (Ctrl+L) | Ctrl+U → Cmd+U |
| PC-Style Control+K | Ctrl+N → Cmd+N |

The shortcut reference includes all mappings. These differences have not been corrected in the import file.

## 7. Disable or undo

- To return quickly to your previous setup, select your previous profile in **Profiles**.
- To remove an individual mapping, use its remove control under **Complex Modifications** in the work profile.
- Deleting the import JSON only removes it from the available-rule catalogue; rules already enabled in a profile must be removed there separately.
- If a rule does not appear, confirm the file is in `assets/complex_modifications`, close and reopen Settings, and check **Log** for JSON errors.
- If a rule appears but has no effect, confirm the profile and device selection, permissions, app exceptions and physical key events in Karabiner-EventViewer.

## Official documentation

- [Install Karabiner-Elements](https://karabiner-elements.pqrs.org/docs/getting-started/installation/)
- [Import and enable complex modifications](https://karabiner-elements.pqrs.org/docs/manual/configuration/configure-complex-modifications/)
- [Configuration and asset file locations](https://karabiner-elements.pqrs.org/docs/json/location/)

Validation: the import JSON parses successfully and contains 29 distinct rules matching the enabled source manipulators. This package has not been installed or tested on the work Mac.
