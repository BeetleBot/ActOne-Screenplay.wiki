# Make the editor comfortable

Press **Ctrl+,** to open Settings. You can change one thing at a time and go back to your draft to see how it feels.

1. To make the writing larger, use **Ctrl+=**. Use **Ctrl+-** to make it smaller and **Ctrl+0** to reset the zoom.
2. If you want spelling suggestions, open **Settings → Spellcheck** and choose a dictionary.
3. If you want changes saved during pauses, enable **Auto-save** in **Settings → General** and save the project once with **Ctrl+S**.

## Look up the details

Open a topic below when you need it.

### Set up ActOne

<a name="spellcheck"></a>

<details>
<summary>Spellcheck</summary>

ActOne includes an optional offline spellcheck engine. It is disabled by default so you can enable it when you want spelling assistance without changing screenplay-specific capitalization.

**Enable it:** Use Settings → Spellcheck, the Command Palette (<kbd>Ctrl+K</kbd>), or the language indicator in the Status Bar.

**Languages:** English is bundled with the application. Other available dictionaries can be downloaded from Settings → Spellcheck and are cached for offline use.

**Corrections:** Right-click a flagged word to choose a suggestion, **Add to Dictionary**, or **Ignore**. Added words persist across sessions; ignored words apply only to the current session.

Screenplay terms, scene headings, character names, transitions, and other Fountain elements are excluded from normal spelling checks.

See also [Settings Overview](#settings-overview) · [Status Bar](Workspace-and-Navigation#status-bar).

</details>

<a name="settings-overview"></a>

<details>
<summary>Settings Overview</summary>

Press <kbd>Ctrl+,</kbd> or use the Command Palette → "Open Settings…" to open the Settings window. It has five tabs: General, Editor, Spellcheck, Snapshots, and UrAI.

**General:** Paper Size (Letter / A4), Icon Style, Auto-Save toggle and interval, and Reset Settings.

**Editor:** Font Style (Courier Prime / Courier Prime Sans), Editor Zoom (50%–400%), Typewriter Mode, Autocomplete, Smart Quotes, Auto-Match Parentheses, Auto (CONT'D), Hide Fountain Markup, Line Focus, and Syntax Colors.

**Spellcheck:** Enable spellcheck, Active Language selection, **Download More Languages**, Installed Languages list, and Personal Dictionary management with custom words.

**Snapshots:** Enable Automated Snapshots, Save Location folder picker, project snapshot management, and **Open Snapshots Folder**.

**UrAI:** Configure AI providers, model selection, translation languages, and custom instructions.

Quick Settings are also available from the Activity Bar gear icon for common adjustments without opening the full window.

After upgrading from an older desktop installation, your settings may start at their defaults because the app's storage location has changed. Previous settings are not automatically transferred.

See also [Theme Manager & Custom Themes](#theme-manager) · [Auto-Save](#auto-save) · [Font & Paper Settings](#font-paper) · [Interface Scaling & Display DPI](#interface-scale) · [Editor Preferences](#editor-settings).

</details>

### Change appearance and layout

<a name="theme-manager"></a>

<details>
<summary>Theme Manager &amp; Custom Themes</summary>

ActOne ships with **17 built-in themes** organized into sections, with per-family adaptive variants. Each section has a shared design language:

| Section | Theme | Mode | Description |
|---------|-------|------|-------------|
| CLASSIC | Adaptive | Auto | Classic Light/Dark by system preference |
| CLASSIC | Classic Light | Light | Clean light theme |
| CLASSIC | Classic Dark | Dark | Clean dark theme |
| CATPPUCCIN | Catppuccin Adaptive | Auto | Catppuccin Latte/Mocha by system preference |
| CATPPUCCIN | Catppuccin Latte | Light | Soft light with purple accents |
| CATPPUCCIN | Catppuccin Mocha | Dark | Rich dark with purple accents |
| PITCH | Pitch Adaptive | Auto | Pitch Light/Dark by system preference |
| PITCH | Pitch Light | Light | Pure white e-ink style |
| PITCH | Pitch Dark | Dark | Pure black background with grey tones |
| PASTEL | Sunrise | Light | Warm cream with coral accents |
| PASTEL | Sunset | Dark | Deep warm brown with coral accents |
| PASTEL | Mint | Light | Pale mint with green accents |
| PASTEL | Forest | Dark | Deep forest green with green accents |
| PASTEL | Rose | Light | Soft blush with rose accents |
| PASTEL | Berry | Dark | Deep berry with rose accents |
| PASTEL | Ocean | Dark | Deep teal blue |
| PASTEL | Honey | Light | Warm golden cream |
| PASTEL | Plum | Dark | Dark plum purple |
| PASTEL | Sky | Light | Light pastel blue |
| PASTEL | Slate | Dark | Dark blue-grey |

**Adaptive** variants automatically switch between their family's light and dark themes based on your system's appearance setting (<code>prefers-color-scheme</code>). Each family (Classic, Catppuccin, Pitch) has its own adaptive option. The transition happens instantly — no refresh needed.

Quick-switch between any theme from the **Quick Settings** menu (gear icon in the Activity Bar) — a theme grid with 2×2 color cubes organized by section. The active theme is highlighted with a primary-colored border.

**Create your own themes** via Quick Settings → "Manage Themes…". Each named preset shows a small palette preview of its interface, paper and accent colours. Choose one, then adjust just **Interface**, **Accent**, and **Writing paper**. Labels and writing text automatically adapt to their own background, so you can pair a dark interface with light paper. Buttons, fields, borders and selections follow your palette. Checkmarks, selected controls and secondary labels automatically adapt for readability, even with a vivid interface colour. The timeline sits above the status bar and shares its background, with contrasting lines and labels. Scene pills use dark gray in light themes and light gray in dark themes. Assigned scene colors appear when enabled, with contrasting scene numbers. Status-bar text and icons adapt to the same background to stay readable. Use **Choose my own text colours** if you want to override UI or writing text; **Use automatic text colours** restores automatic choices. Reset buttons sit beside each colour field. Name your theme and Save.

The window opens at a comfortable size and can be resized. The preview has **Workspace**, **Prose & notes**, and **UI elements** tabs with sample content and real controls. Draft edits stay in the preview until saved. Select a saved theme to apply it across windows. Existing themes and .actheme files still work.

**17 built-in themes** are available as clickable starting points in the creation form. Custom themes appear under a "CUSTOM" section in the Theme Manager.

---

### Warm Craft Aesthetic

ActOne is crafted with a warm, tactile, literary aesthetic designed to keep you focused and inspired:

- **Harmonious Visuals**: Clean cards, floating panels, and modern controls keep your workspace organized and clutter-free.
- **Comfortable Contrast**: Carefully calibrated light and dark themes reduce eye strain during long writing sessions.
- **Adaptive Lighting**: Automatically matches your system appearance or allows instant switching to suit your writing environment.
- **Distraction-Free Focus**: Thoughtful design elements guide your attention directly to your script and story structure.

See also [Settings Overview](#settings-overview) · [Font & Paper Settings](#font-paper).

</details>

<a name="font-paper"></a>

<details>
<summary>Font &amp; Paper Settings</summary>

Two settings available in Settings → General and Editor:

**Font Style:** **Courier Prime** (serif, traditional screenplay look) or **Courier Prime Sans** (sans-serif, clean modern look). Also switchable via Command Palette. Default: Courier Prime Sans.

**Paper Size:** **US Letter** or **A4** (Standard). This affects PDF export formatting (A4: 58 lines/page, Letter: 54 lines/page) and editor page width. Also switchable via Quick Settings. Default: A4.

See also [Settings Overview](#settings-overview) · [PDF Export](Exporting-and-Sharing#export-pdf).

</details>

<a name="interface-scale"></a>

<details>
<summary>Interface Scaling &amp; Display DPI</summary>

Interface scaling is handled automatically by your operating system's native display scaling and DPI settings, ensuring crisp text rendering, flawless caret placement, and artifact-free UI scaling across Windows and Linux.

To scale screenplay text inside the editor canvas independently of the UI chrome, use **Editor Zoom**:
- Press <kbd>Ctrl+=</kbd> to zoom in
- Press <kbd>Ctrl+-</kbd> to zoom out
- Press <kbd>Ctrl+0</kbd> to reset zoom to the 120% default

You can also adjust the Editor Zoom slider in the Quick Settings menu (gear icon in the Activity Bar) or under **Settings → Editor**.

See also [Settings Overview](#settings-overview) · [Editor Zoom](Writing-and-Editing#editor-zoom).

</details>

<a name="auto-save"></a>

<details>
<summary>Auto-Save</summary>

Enable **Auto-save** in **Settings → General**. Save a new project once to give it a file path. ActOne saves pending edits to the active saved project when you pause typing. Use **Ctrl+S** when you need to save immediately, such as before switching to another project.

See also [Saving Projects](Projects-and-Backup#save) · [Settings Overview](#settings-overview).

</details>

### Save while you write

<a name="editor-settings"></a>

<details>
<summary>Editor Preferences</summary>

The Editor tab in Settings controls:

- **Font Style**: Courier Prime (Serif) or Courier Prime Sans.
- **Editor Zoom**: 50%–400% slider (step 10).
- **Typewriter Mode**: Keep active line centered.
- **Character/Scene Autocomplete**: Inline ghost text suggestions.
- **Smart Quotes**: Auto-convert to curly quotes.
- **Auto-Match Parentheses**: Auto-insert closing `)`.
- **Auto (CONT'D)**: Automatically append virtual `(CONT'D)` tags when a character speaks again within the same scene. A new scene heading resets the continuation.
- **Hide Fountain Markup**: Clean reading view (hide prefixes on non-active lines).
- **Focus Mode**: Dim all lines except the active cursor line.

See also [Settings Overview](#settings-overview) · [Autocomplete & Ghost Text](Writing-and-Editing#autocomplete) · [Smart Quotes](Writing-and-Editing#smart-quotes) · [Auto-Match Parentheses](Writing-and-Editing#auto-parentheses) · [Typewriter Mode](Writing-and-Editing#typewriter-mode) · [Hide Fountain Markup](Writing-and-Editing#hide-syntax) · [Focus Mode (Line Focus)](Writing-and-Editing#focus-mode).

</details>

[Back to wiki home](Home)
