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

ActOne ships with **15 built-in themes** organized into four sections:

| Section | Theme | Mode | Description |
|---------|-------|------|-------------|
| AUTO | Classic Auto | Auto | Classic Light/Dark by system preference |
| AUTO | Pitch Auto | Auto | Pitch Light/Dark by system preference |
| AUTO | Live Theme | Live | Syncs with Windows Accent, Matugen, Pywal, or an external `.actheme` file |
| CLASSIC | Classic Light | Light | Clean light theme |
| CLASSIC | Classic Dark | Dark | Clean dark theme |
| CLASSIC | Pitch Light | Light | Pure white e-ink style |
| CLASSIC | Pitch Dark | Dark | Pure black background with grey tones |
| EDITORIAL | Parchment | Light | Warm paper with literary tones |
| EDITORIAL | Sage | Light | Soft botanical green |
| EDITORIAL | Porcelain | Light | Crisp, cool light surface |
| EDITORIAL | Espresso | Dark | Deep warm coffee tones |
| EDITORIAL | Midnight | Dark | Deep indigo night palette |
| EDITORIAL | Noir | Dark | High-contrast dark ink |
| SOLARIZED | Solarized Light | Light | Classic warm cream Solarized |
| SOLARIZED | Solarized Dark | Dark | Classic deep teal Solarized |

**Auto** variants automatically follow your system appearance (`Classic Auto`, `Pitch Auto`) or your live wallpaper/system palette ([Live Theme](#live-theme)).

Quick-switch between any theme from the **Welcome screen** Theme dropdown or the **Quick Settings** menu (gear icon in the Activity Bar) using unified **Theme Swatches**. Live Theme is identified by its multicolour spectrum swatch with a sparkle symbol.

**Create your own themes** via Quick Settings → **Manage Themes…**. The Theme Manager opens in a resizable window (`1000 × 700`) with your theme library and editor on the left and a live preview on the right:

- **Three-Seed Palette Compiler:** Pick a named palette preset as a starting point, then adjust just **Interface**, **Accent**, and **Writing paper**. Supporting colors (borders, fields, selections, buttons, muted labels, timeline, and status bar) are derived automatically.
- **Automatic Contrast:** UI text, writing ink, button text, and selection text are calculated independently to maintain at least **4.5:1 contrast** against their backgrounds, so you can pair a dark interface with light paper (or vice versa).
- **Optional Text Overrides:** Toggle **Choose my own text colours** to override UI or writing ink manually, or **Use automatic text colours** to restore automatic contrast. Reset buttons sit beside each color field.
- **Live Preview Tabs:** Switch between **Workspace**, **Prose & notes**, and **UI elements** to test sample content and real controls before saving. Draft edits stay in the preview until you click Save/Update.
- **Portable `.actheme` Files:** Import and export custom `.actheme` JSON files. Existing themes and legacy `.actheme` files remain supported.

---

### ActOne Motion &amp; Warm Craft Aesthetic

ActOne pairs its Warm Craft surface design with **ActOne Motion** — restrained, responsive transitions across side panes, Timeline, Zen Mode, dialogs, menus, Theme Manager, and the Welcome screen. If your operating system has **Reduce Motion** enabled, ActOne automatically honors it across all surfaces.

See also [Live Theme (Matugen, Pywal &amp; Windows Accent)](#live-theme) · [Settings Overview](#settings-overview) · [Font &amp; Paper Settings](#font-paper).

</details>

<a name="live-theme"></a>

<details>
<summary>Live Theme (Matugen, Pywal &amp; Windows Accent)</summary>

**Live Theme** dynamically updates ActOne’s workspace colors whenever your desktop wallpaper, system accent, or external palette file changes—across all open ActOne windows, with no restart required.

Look for the **multicolour spectrum swatch with a sparkle symbol** in the Welcome screen Theme dropdown, Quick Settings, or Theme Manager.

### 1. Enable Live Theme

1. Select **Auto → Live Theme** from the Welcome screen **Theme** dropdown, **Quick Settings**, or **Theme Manager**.
2. Open **Theme Manager** (Quick Settings → **Manage Themes…**).
3. Above the preview on the right, choose your **colour source** (**Windows Accent**, **External file**, or **Pywal / Pywal16**).
4. Choose how much of ActOne follows the live source:
   - **Entire workspace** — Updates the interface, writing paper, and accent colors.
   - **Interface only** — Updates the interface and accent while keeping your previous theme’s writing paper and writing ink.
   - **Accent only** — Updates only the accent color while keeping your previous theme’s interface, paper, and ink.

**Status &amp; Controls:** Theme Manager shows whether your source is **Connected**, **Waiting**, or **Invalid**. Use **Reload** to request an immediate read, **Open theme folder** to open the external palette directory, or **Integration guide** to view setup snippets inside the app. If a watched file is temporarily missing or malformed, ActOne keeps the last valid palette until the next successful write.

---

### 2. Windows Accent (Default on Windows)

Live Theme defaults to **Windows Accent** on Windows (and remembers your choice if you switch sources).

1. Select **Auto → Live Theme** and ensure **Windows Accent** is chosen in Theme Manager.
2. Open **Windows Settings → Personalization → Colors**.
3. Choose Light or Dark mode and either pick a manual accent color or enable **Automatic** accent color from your desktop background.
4. ActOne listens for Windows color changes (with periodic fallback checks) and updates all open windows automatically. The interface is subtly tinted by your accent color.
5. *Tip:* Choose **Interface only** if you want Windows to theme the app chrome while keeping a classic light or dark writing paper, or **Accent only** to keep both your preferred interface and paper.

---

### 3. Matugen (Default on Linux — External File)

On Linux, Live Theme defaults to **External file**, which works seamlessly with [Matugen](https://github.com/InioX/matugen).

#### Step 1: Select External file in ActOne
1. Select **Auto → Live Theme**.
2. Open **Theme Manager** and choose **External file** as the colour source.
   - ActOne creates a starter `live.actheme` file automatically if one does not exist yet:
     - **Linux:** `~/.config/actone/live.actheme`
     - **Windows:** `%APPDATA%/actone/live.actheme`

#### Step 2: Create the Matugen template
Create `~/.config/matugen/templates/actone.actheme` (on Windows, place it in your Matugen configuration directory):

```json
{
  "version": 1,
  "name": "Matugen",
  "colors": {
    "interface": "{{colors.surface_container.default.hex}}",
    "paper": "{{colors.surface.default.hex}}",
    "accent": "{{colors.primary.default.hex}}"
  }
}
```

#### Step 3: Register the template in Matugen’s `config.toml`
On **Linux**, add:

```toml
[templates.actone]
input_path = "~/.config/matugen/templates/actone.actheme"
output_path = "~/.config/actone/live.actheme"
```

On **Windows**, use absolute paths to your template and your expanded `%APPDATA%/actone/live.actheme` path (for example `C:/Users/<you>/AppData/Roaming/actone/live.actheme`). Use forward slashes `/` or escaped backslashes `\\` in TOML paths.

#### Step 4: Generate a palette from your wallpaper
Run Matugen whenever your wallpaper changes:

```bash
matugen image ~/Pictures/wallpaper.jpg
```

ActOne watches the palette directory natively, debounces file events, handles atomic file replacements, and refreshes all open windows automatically after each write.

---

### 4. Pywal &amp; Pywal16

ActOne natively reads Pywal and Pywal16 color output without requiring any Pywal hook scripts.

1. Select **Auto → Live Theme**.
2. Open **Theme Manager** and choose **Pywal / Pywal16** as the colour source.
3. Run Pywal as usual:
   ```bash
   wal -i ~/Pictures/wallpaper.jpg
   ```
4. ActOne automatically watches `$XDG_CACHE_HOME/wal/colors.json`, falling back to `~/.cache/wal/colors.json`.
   - **Custom cache location:** If you store Pywal’s cache in a non-standard directory, enter the absolute path to `colors.json` in Theme Manager.
5. **Color mapping:** Pywal’s `background` maps to ActOne’s interface (with a subtly separated writing paper), and `color4` maps to the accent color. Foreground text colors are calculated automatically by ActOne’s palette compiler for 4.5:1 contrast.

---

### 5. Custom External Scripts (`.actheme` Schema)

Any wallpaper daemon, script, or theme switcher can drive Live Theme by writing a JSON file to:
- **Linux:** `~/.config/actone/live.actheme`
- **Windows:** `%APPDATA%/actone/live.actheme`

#### Required JSON Format (`version: 1`)

```json
{
  "version": 1,
  "name": "Live Theme",
  "colors": {
    "interface": "#1c1b1f",
    "paper": "#242328",
    "accent": "#d0bcff"
  }
}
```

You can also include optional foreground overrides inside `colors` if you don't want automatic contrast calculation:
- `"text"`: Hex color for UI text.
- `"editorText"`: Hex color for writing text on the paper.

Write the file atomically (or save directly) and ActOne will hot-reload all open windows. Selecting any non-Live theme stops watching the external source.

See also [Theme Manager &amp; Custom Themes](#theme-manager) · [Settings Overview](#settings-overview).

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
