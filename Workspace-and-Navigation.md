# Find your way back to a scene

The writing area stays in the middle. Use the icons on the left to open a tool, and click the same icon again to close it.

1. Open **Outline** and choose a scene heading. In prose, the Outline shows your document headings.
2. To jump without opening the Outline, press **Ctrl+K**, type `sc.` followed by part of a heading, and choose a match.
3. When you want to see the shape of a screenplay, press **Alt+T** to open the Timeline or open **X-Ray Analysis** from the Command Palette.

## Look up the details

Open a topic below when you need it.

### Get around the draft

<a name="activity-bar"></a>

<details>
<summary>Activity Bar</summary>

The Activity Bar is the vertical tool strip on the left edge of the window. Click an icon to open that sidebar panel; click it again to collapse it. The active panel is highlighted with your theme's accent color.

| Panel | Use it to |
| --- | --- |
| Outline | Navigate screenplay scenes and sections, or prose headings. |
| Project | Add, import, or organize documents in an ActOne project. |
| Notepad | Keep notes alongside the active document. |
| Tasks | Track revision items. |
| Markers | Jump to screenplay annotations. |
| Snapshots | Browse saved versions. |
| Sprint | Time a screenplay writing session. |
| Parking | Keep screenplay passages you have cut. |

Standalone Fountain files hide the Project panel. Prose hides Markers, Sprint, and Parking. Canvas also hides Snapshots.

**Bottom dock:** Access **Quick Settings** (gear icon) and toggle **Zen Mode**.

For character data, statistics, and analysis charts, open the **X-Ray Analysis** window from the Status Bar bar-chart icon or Command Palette — see [X-Ray Screenplay Analyzer](#xray-analysis).

See also [Outline Navigator](#outline-navigator) · [Sidebar Panels Overview](#sidebar-panels) · [Zen Mode (Distraction-Free)](#zen-mode) · [Quick Settings Menu](#quick-settings) · [Command Palette](Getting-Started#command-palette).

</details>

<a name="outline-navigator"></a>

<details>
<summary>Use the Outline</summary>

The Outline sidebar displays your screenplay as a continuous outline tree, with indented sections, readable synopsis text, and scene colours on number badges. Features:

- Click any card to scroll the editor directly to that scene.
- Right-click a scene card and choose **Copy Scene** to copy its original Fountain text.
- **Row anatomy:** scene number badge, heading, synopsis, and compact rectangular storyline tags.
- Collapsible section headers let you organize acts and sequences.
- Keyboard navigation: use <kbd>↑</kbd>/<kbd>↓</kbd> to move, <kbd>←</kbd>/<kbd>→</kbd> to collapse/expand sections, and <kbd>Enter</kbd> to jump to a scene.
- **Search filter** at the top lets you instantly search scenes by keyword, location, or character.
- Filter scenes by color or storyline tags to isolate specific plot threads.
- Customize outline font size (Small, Normal, Large) from the header menu.
- Drag a scene or section using its grip. A line indicates placement before/after an item; a highlighted section means **Move inside**. Moving a section carries all its scenes and subsections.
- Hover over a collapsed section to open it during a drag. Move scenes or groups into or out of sections/subsections. The **Move outside all sections** target appears while dragging. Press <kbd>Escape</kbd> to cancel; scroll near the list edges to reach offscreen destinations.
- Fountain has no closing section marker: direct scenes appear before a section's subsections, and scenes outside all sections appear before the first section. Moving groups updates their hash depth automatically. Undo restores a move in one step.
- The timeline remains under the editor; no scene-number strip sits beneath the Navigator.
- Reordering keeps the Navigator at your current scroll position and preserves the editor selection with its scene. Changing outline filters does not scroll back to the editor's active scene.

For prose documents (`.md`), the panel switches to **Table of Contents** mode listing Markdown headings.

See also [Sections & Hierarchy](Screenplay-Syntax#sections) · [Synopsis Outline Notes](Screenplay-Syntax#synopsis) · [Scene Drag-and-Drop Reordering](Production-and-Structure#scene-reorder) · [Activity Bar](#activity-bar) · [Scene Highlighting (Color Coding)](Production-and-Structure#scene-highlighting) · [Storyline Tags](Production-and-Structure#storylines).

</details>

<a name="scene-jump-palette"></a>

<details>
<summary>Go to Scene &amp; Quick Action Prefixes</summary>

Inside the Command Palette (<kbd>Ctrl+K</kbd>), use quick action prefixes to instantly jump to scenes or browse recent projects without leaving the keyboard.

### Quick Action Prefixes in Command Palette
- **`sc.` (Go to Scene)**: Type `sc.` (or select **"Go to Scene..."**) to filter all scenes in your screenplay.
  - Type `sc. coffee` to find scenes featuring coffee shops or mentions in sluglines.
  - Type `sc. 14` or `sc. #14` to filter directly by scene number.
  - In Markdown documents, `sc.` searches headings and chapters with depth badges (`#`, `##`).
- **`rf.` (Recent Files)**: Type `rf.` (or select **"Open Recent Projects..."**) to filter and reopen previously worked-on screenplays.
  - Type `rf. interstellar` to search project file names and paths.
- **`ch.` (Characters & Dialogue Pass)**: Type `ch.` (or select **"Characters & Dialogue Pass..."**) to audit all speaking characters.
  - Shows each character's total dialogue count and starting line.
  - Type `ch. bob` to instantly find Bob's speech counts and jump directly to his first dialogue.
- **`th.` (Theme Switcher)**: Type `th.` (or select **"Theme Switcher..."**) to browse and switch themes in 1 second.
  - Type `th. midnight` or `th. sepia` and press <kbd>Enter</kbd> to apply instantly.
- **`mk.` (Markers & Notes)**: Type `mk.` (or select **"Markers & Notes..."**) to audit revision notes and margin markers.
  - Type `mk. red` or `mk. fix` to filter notes by color or description and jump directly to their location.

### Fast Fuzzy Search Options in Scene Navigation
- **Scene Number**: Type `14`, `#14`, or `14A` to jump directly to that specific scene.
- **Prefix / Setting**: Type `INT`, `EXT`, or `I/E` to filter interior or exterior scenes.
- **Location**: Type keywords like `COFFEE SHOP`, `APARTMENT`, `HIGHWAY`, or `BEACH`.
- **Time of Day**: Type `DAY`, `NIGHT`, `DAWN`, `EVENING`, or `CONTINUOUS`.
- **Storylines & Synopses**: Search for plot arc tags or synopsis beats (e.g. `ChaseArc` or `informant`).

### Keyboard Navigation
- <kbd>↑</kbd> and <kbd>↓</kbd>: Navigate through matched scenes or recent projects.
- <kbd>Enter</kbd>: Instantly jump to and center the selected scene in the editor (or open the project).
- <kbd>Esc</kbd> or <kbd>Backspace</kbd> (on empty input): Return to the main commands list.
- <kbd>Esc</kbd> (on main list): Close the Command Palette.

See also [Outline Navigator](#outline-navigator) · [Command Palette](Getting-Started#command-palette) · [Scene Headings / Sluglines](Screenplay-Syntax#scene-headings).

</details>

<a name="timeline-view"></a>

<details>
<summary>Timeline View &amp; Track Navigation</summary>

The **Timeline View** is an interactive, multi-track visual overview extending smoothly from the status bar. Toggle it via <kbd>Alt+T</kbd>, the Command Palette, or in Settings → Display.
 
### Synchronized Tracks & Display Options
- Customize visible tracks anytime via **Timeline Options** in the status bar:
  - **Section Lines**: Displays top-level section headers (`# Act I`, `# Act II`, etc.) and second-level sequence headers (`## Sequence 1`, etc.). Hidden by default; turn on via Timeline Options.
  - **Scene Numbers**: Shows or hides scene number indicators across scene blocks.
  - **Scene Colors**: Toggles color-tinted scene blocks matching scene colors.
- **Scenes Track**: Displays every scene sized proportionally to its line length, highlighting the active scene in real-time.

### Interactive Scrubbing & Zooming
- **Click a Scene**: Click a scene block or its number to jump exactly to that scene's heading. Clicking an act or sequence jumps to its header.
- **Drag to Scrub**: Drag across the timeline to navigate to the corresponding script line. Clicks and scrubbing stay aligned when zoomed or horizontally scrolled.
- **Playhead**: A vertical playhead tracks the current script line immediately. All tracks share a line-based coordinate scale; decorative spacing does not change scene positions, even in long scripts.
- **Mouse Wheel Zoom**: Hold <kbd>Ctrl</kbd> (or <kbd>Alt</kbd>) and scroll the mouse wheel over the timeline to zoom horizontally from 1x to 15x.

### Powerful Multi-Track Filtering
From the **Status Bar** (click "Timeline Options" / active filter label), you can filter the scene track by:
- **Markers**: Display colored marker pins on the timeline at the exact lines where `[[marker ...]]` notes exist. Hovering over any marker pin displays a tooltip with its line number and description, and clicking jumps directly to that line.
- **Characters**: Highlight only scenes featuring specific characters (with instant search).
- **Locations**: Highlight scenes set in specific locations (e.g., `CAFE`, `PARK`).
- **Time of Day**: Highlight scenes by time (`DAY`, `NIGHT`, etc.).
- **Setting**: Highlight Interior (`INT.`) or Exterior (`EXT.`) scenes.

Scenes matching your filter remain highlighted while non-matching scenes are subtly dimmed.

See also [Outline Navigator](#outline-navigator) · [Go to Scene & Quick Action Prefixes](#scene-jump-palette) · [Command Palette](Getting-Started#command-palette).

</details>

### Notes and analysis

<a name="sidebar-panels"></a>

<details>
<summary>Sidebar Panels Overview</summary>

ActOne provides several sidebar panels accessible from the **Activity Bar** (vertical icon strip on the left). Click an icon to open the corresponding panel; click again to close the sidebar. Press <kbd>Ctrl+\</kbd> to toggle the sidebar or switch directly into Outline View from any open right pane.

**Mutual Pane Exclusivity:** To keep your writing space focused and uncluttered, only one pane (Left Sidebar or Right Pane) is active at a time. Opening a sidebar panel closes any active right-side panel, and vice versa.

| Panel | Icon | Purpose | Requires .actone? |
|-------|------|---------|-------------------|
| Outline | List | Hierarchical tree of sections, scenes, synopses | No |
| Scripts | Books | Multi-script bundle manager | Yes |
| Notepad | Note+ | Freeform outline and notes | Yes |
| Markers | Bookmark | List of `[[marker …]]` inline notes | No |
| Tasks | Checkbox | To-do checklist for revisions | Yes |
| Snapshots | Camera | Version history with restore | No |
| Sprint | Timer | Countdown writing timer with history | No |
| Parking | Archive | Temporary text clipboard | Yes |

Panels that require the .actone bundle are hidden for plain `.fountain` files. Use <kbd>Ctrl+Shift+S</kbd> to save as a bundle and unlock them. Panel widths are persisted across sessions and animate smoothly via natural deceleration curves.

**Character and statistical analysis** is available through the **X-Ray Analysis** window — open it from the bar-chart icon in the Status Bar or via Command Palette → "Open X-Ray Analysis…". See the `xray-analysis` article for details.

See also [Activity Bar](#activity-bar) · [Outline Navigator](#outline-navigator) · [ActOne Bundle Format (.actone)](Projects-and-Backup#actone-bundle) · [X-Ray Screenplay Analyzer](#xray-analysis).

</details>

<a name="notepad"></a>

<details>
<summary>Document Notepad</summary>

A rich Markdown & Prose text area in the sidebar (Activity Bar → note-with-plus icon) for jotting down outline notes, beat sheets, character ideas, or draft goals. Features real-time Markdown inline preview, stepped blockquote indicator bars, and smart list indentation. Content persists inside `.actone` bundles. The Notepad tab is hidden for plain `.fountain` files — save as a bundle via <kbd>Ctrl+Shift+S</kbd> to unlock it.

See also [Prose & Markdown Editing](Prose-and-Canvas#prose-markdown-editor) · [Sidebar Panels Overview](#sidebar-panels) · [ActOne Bundle Format (.actone)](Projects-and-Backup#actone-bundle).

</details>

<a name="xray-character-data"></a>

<details>
<summary>Character Data</summary>

Open **X-Ray Analysis** from the Status Bar or Command Palette, then choose **Cast**. Select a dialogue bar to see speeches, speaking scenes and the profile editor. The presence heatmap opens scene details; shared-scene matrix cells reveal scene links. **Edit profile** opens the character's description, role, gender, age, backstory, arc, color and relationships. Profiles remain saved with your project. Speaking presence is based on character cues; silent appearances are not inferred.

See also [X-Ray Screenplay Analyzer](#xray-analysis) · [Character Names](Screenplay-Syntax#character-names) · [Script Statistics](#statistics-overview).

</details>

<a name="statistics-overview"></a>

<details>
<summary>Script Statistics</summary>

Script statistics are available in two places:

**1. Status Bar (bottom of the editor):**
- **Scenes** — count of scene headings (hidden on small screens).
- **Words** — total word count, formatted with locale separators (hidden on small screens).
- **Page** — "Page: currentPage of totalPages" (always visible), updated as you move your cursor.

**2. X-Ray Analysis window:**
Resize the window to rearrange chart panels; scroll to see all charts. Chart labels keep a consistent size. The compact **Overview** shows scene rhythm, dialogue balance and leading voices. **Scenes** compares stacked word-count bars. **Cast** shows dialogue bars, a presence heatmap and a shared-scene matrix. **World** charts locations, settings and time of day. Select chart marks for details. The information button contains reading-rate settings. **Export PDF** saves the visual atlas.

See also [X-Ray Screenplay Analyzer](#xray-analysis) · [Status Bar](#status-bar) · [Sidebar Panels Overview](#sidebar-panels).

</details>

<a name="xray-analysis"></a>

<details>
<summary>Explore a screenplay with X-Ray</summary>

Open **Overview** for the script summary, **Scenes** for scene-level data, **Cast** for characters, and **World** for locations, settings, and time of day.

Open X-Ray from the Status Bar or Command Palette.

- **Overview:** Compact stacked scene bars, a dialogue/action ring and leading-voice bars. Blue means dialogue; green means action. Select a scene and choose **Open scene**.
- **Scenes:** Search and sort scene bars. Select one for counts, cast and optional revision prompts.
- **Cast:** Select a dialogue bar to edit its profile. Heatmap cells show speaking presence; brighter cells mean more dialogue. Matrix numbers show shared speaking scenes. Use page controls for large casts and scripts.
- **World:** Interior/exterior and day/night rings, plus location bars that filter the scene list.
- **Information button:** Adjust reading rates and view measurement notes.
- **Export PDF:** A light-background visual atlas using the same charts. Scene, cast, presence, location and connection charts are paginated independently of current search filters. The PDF uses high-resolution chart images. Native saving reports errors and supports cancellation.

Counts exclude headings, cues, parentheticals, notes and title pages. Reading estimates are not screen runtime. Speaking presence includes voiceovers and does not infer silent appearances. Shared scenes do not prove direct interaction.

See also [Script Statistics](#statistics-overview) · [Character Data](#xray-character-data) · [Character Names](Screenplay-Syntax#character-names).

</details>

### Keep track of your work

<a name="tasks"></a>

<details>
<summary>To-Do Tasks</summary>

The Tasks panel helps you track screenplay revisions, polish passes, and to-do items:

- Type a task in the input field and press <kbd>Enter</kbd> or click the add button.
- Click the circle icon or press <kbd>Space</kbd>/<kbd>Enter</kbd> to toggle completion (moves completed items to a collapsible section).
- Keyboard navigation: use <kbd>↑</kbd>/<kbd>↓</kbd> to select, <kbd>Enter</kbd>/<kbd>Space</kbd> to toggle, and <kbd>Delete</kbd>/<kbd>Backspace</kbd> to remove.
- Right-click selected text in the editor → **Create Task** to add it directly as a new task.
- Tasks are saved automatically with your project.

See also [Sidebar Panels Overview](#sidebar-panels) · [Writing Sprint Timer](#sprint-timer).

</details>

<a name="sprint-timer"></a>

<details>
<summary>Writing Sprint Timer</summary>

The Sprint panel provides a focused countdown timer to motivate writing sessions:

- **Preset durations**: Choose from **5, 15, 25, 45, or 60 minutes**, or type any custom duration in minutes.
- **Start Sprint**: Click to begin your timed writing sprint.
- **Live tracking**: Displays a progress ring, remaining time, words written, and live words-per-minute (WPM), with options to finish or cancel.
- The Status Bar shows a live countdown and speed tracker while a sprint is active.

**History tab:** Review past sprint sessions with word count, date, duration, WPM, and script name.

**Leaderboard tab:** Top 10 sprints ranked by word count with Gold, Silver, and Bronze badges.

**Stats banner:** Highlights your Personal Best WPM and Total Words Sprinted across sessions.

See also [To-Do Tasks](#tasks) · [Sidebar Panels Overview](#sidebar-panels) · [Script Statistics](#statistics-overview).

</details>

<a name="parking"></a>

<details>
<summary>Text Parking</summary>

The Parking panel works as a temporary clipboard for storing dialogue snippets, cut scenes, and stray ideas:

- Select text in the editor and click "Park Selection" to store it (cuts from editor).
- Click a parked card to re-insert the text at the cursor position and remove it from parking.
- Right-click → **Park Selection** stores text and removes it from the editor in one step.
- Keyboard navigation: <kbd>↑</kbd>/<kbd>↓</kbd> to select, <kbd>Enter</kbd> to insert.
- Individual delete (X) button on each parked item.

Parked text is saved automatically with your project.

See also [Sidebar Panels Overview](#sidebar-panels) · [Editor Context Menu](#context-menu).

</details>

<a name="markers-list"></a>

<details>
<summary>Markers List</summary>

The Markers sidebar displays all inline `[[marker …]]` notes from your screenplay:

- **Search field** — filter notes by text across descriptions and scene context.
- **Filter by Color** — filter notes by color category to isolate specific revision passes.
- Each item displays the line number, scene heading, description, and scene context.
- Click any card to jump the editor directly to that note.
- Keyboard navigation: <kbd>↑</kbd>/<kbd>↓</kbd> to move, <kbd>Enter</kbd> to jump.

See also [Color Markers & Notes](Production-and-Structure#notes-markers) · [Production Breakdowns](Production-and-Structure#production-breakdowns) · [Sidebar Panels Overview](#sidebar-panels).

</details>

### Make space to write

<a name="zen-mode"></a>

<details>
<summary>Zen Mode (Distraction-Free)</summary>

Press <kbd>Ctrl+Alt+Enter</kbd> to toggle Zen Mode. This hides all toolbars, sidebars, and status indicators, expanding the editor into a completely distraction-free full-screen writing view. Zoom shortcuts (<kbd>Ctrl+=</kbd>, <kbd>Ctrl+-</kbd>) and Search (<kbd>Ctrl+F</kbd>) remain fully functional in Zen Mode.

See also [Activity Bar](#activity-bar) · [Hide Fountain Markup](Writing-and-Editing#hide-syntax) · [Typewriter Mode](Writing-and-Editing#typewriter-mode) · [Focus Mode (Line Focus)](Writing-and-Editing#focus-mode).

</details>

<a name="context-menu"></a>

<details>
<summary>Editor Context Menu</summary>

Right-click anywhere in the editor for quick access:

- **Selection Stats** (if text selected): word count and character count.
- **Cut / Copy / Paste** — standard clipboard operations.
- **Highlight Scene** → 7 colors: Red, Orange, Yellow, Green, Blue, Purple, Pink, plus Clear.
- **Drop Marker** → submenu with 11 colors (Blue, Brown, Cyan, Green, Magenta, Orange, Pink, Purple, Red, Yellow, Default Orange). Prompts for a description.
- **Format** → Bold, Italic, Underline, Highlight.
- **Transform Case** → UPPERCASE, Title Case, lowercase.
- **Look Up Word** → Google search selection in default browser.
- **Create Task** → adds selected text as a to-do item.
- **Park Selection** → cuts selected text and stores in Parking sidebar.

See also [Scene Highlighting (Color Coding)](Production-and-Structure#scene-highlighting) · [Transform Case](Writing-and-Editing#transform-case) · [Text Parking](#parking) · [Color Markers & Notes](Production-and-Structure#notes-markers).

</details>

<a name="status-bar"></a>

<details>
<summary>Status Bar</summary>

The Status Bar at the bottom of the window displays essential manuscript and project indicators:

**Left group (Metrics):**
- **Words** — Total word count of the active document.
- **Page** — "Page: currentPage of totalPages", updated continuously as you move your cursor. Click the counter to open a page-number box, type a page number, and press <kbd>Enter</kbd> to jump there. Press <kbd>Escape</kbd> to dismiss it. In the desktop app, screenplay pages use the same page-break rules as PDF export and update shortly after typing. Estimates remain available while the page count is updating or if it cannot be calculated. Export-only choices, such as including outline notes or starting each scene on a new page, can change the final page count; check the export preview. Prose page counts use the Classic export style.
- When text is selected, the count of selected words appears.

**Center group (Document Selector):**
- Displays the active script name — click to quickly switch between documents in your project.

**Right group (Utilities & Status):**
- **UrAI AI indicator** — displays AI status and provides one-click access.
- **Active Sprint** — displays a live countdown timer and current words-per-minute when a sprint is running.
- **Save Indicator** — shows whether changes are saved.
- **Scenes** — total scene heading count.

See also [Script Statistics](#statistics-overview) · [Writing Sprint Timer](#sprint-timer) · [Scripts Manager (Multi-Document Projects)](Projects-and-Backup#scripts-manager).

</details>

<a name="quick-settings"></a>

<details>
<summary>Quick Settings Menu</summary>

The gear icon at the bottom of the Activity Bar opens the Quick Settings menu for immediate adjustments:

**View & Scale**
- Editor Zoom slider (50%–400%).
- "Reset Zoom" button (resets editor zoom to 120%).

**Editor Preferences**
- Typewriter Mode toggle.
- Hide Fountain Markup toggle.

**Theme**
- Theme color swatches showing editor, sidebar, and accent colors. Click any swatch to switch themes instantly.
- "Manage Themes…" link to open the Theme Manager.

**Layout & Page**
- Paper Size toggle: Letter / A4.

**Full Settings** opens the complete Settings window.

See also [Activity Bar](#activity-bar) · [Settings Overview](Settings-and-Accessibility#settings-overview) · [Interface Scaling & Display DPI](Settings-and-Accessibility#interface-scale) · [Editor Zoom](Writing-and-Editing#editor-zoom) · [Theme Manager & Custom Themes](Settings-and-Accessibility#theme-manager).

</details>

<a name="window-state"></a>

<details>
<summary>Window Size and Position</summary>

The desktop application remembers the main editor window's size, position, and maximized state. The previous geometry is restored when ActOne starts. This is managed by the native desktop shell and does not require a project file or account.

See also [Welcome Screen](Getting-Started#welcome-screen) · [Settings Overview](Settings-and-Accessibility#settings-overview).

</details>

[Back to wiki home](Home)
