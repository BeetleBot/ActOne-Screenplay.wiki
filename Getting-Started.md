# Install ActOne or open a draft

If you need the app first, choose a [Windows or Linux download](https://iyal.ink/actone/downloads/). Once ActOne opens, choose the option that fits what you have.

- For a blank page, choose **New Project → New Screenplay**. Follow [your first project](First-Project) if you'd like a scene to try.
- For an ActOne project you already saved, choose **Open Project** and pick the `.actone` file.
- For a draft from another app, choose **Import Script** on the Welcome screen. Check the imported text, then press **Ctrl+S** to save your ActOne project.

## Look up the details

Open a topic below when you need it.

### Install and open ActOne

<a name="linux-installation"></a>

<details>
<summary>Linux Installation and Updates</summary>

ActOne provides a Flatpak repository for Linux. Install from it with:

```bash
flatpak install --user https://flatpak.iyal.ink/actone.flatpakref
```

Accept the repository and runtime prompts to complete installation. Updates are then available through a software manager that supports Flatpak, or with:

```bash
flatpak update --user ink.iyal.actone
```

If you previously installed a standalone Flatpak download, it may still use its original update source. Installing from the repository link may ask you to replace or switch the existing installation. Back up your screenplay files before changing installations.

See also [Command Line Interface (CLI)](#cli-commands).

</details>

<a name="welcome-screen"></a>

<details>
<summary>Welcome Screen</summary>

When you launch ActOne with no files open, the Welcome screen appears. From here you can:

- **New Project** — Create a new project.
- **Open Project** — Browse for an existing `.actone` project file (or legacy `.fountain` / `.txt` file) via the file dialog.
- **Import Script** converts an existing screenplay into an ActOne project.
- **Templates** — Import a screenplay structure template (Three-Act, Save the Cat, Hero's Journey, etc.).
- **Tutorials** open guided lessons for using the workspace and writing in Fountain.
- **Recent files** shows up to six entries and highlights the latest under **Continue Writing**. Project cards show the folder, last-opened time, and any saved cover image, genre, or logline.

**Header & footer actions:**
- **Theme** dropdown lets you switch themes (including **Live Theme**) directly from the Welcome screen.
- **Settings** opens ActOne's Settings window.
- **Wiki** opens the desktop manual in your browser.
- **Discord** — Opens the ActOne Discord invite in your default browser.
- **Support Us** links to ways you can support ActOne's development.
- **iyal.ink** opens the publisher's website.
- **App version** shows the installed version and release channel.

The Welcome screen alerts you when a new update is available.

See also [Creating a New Project](#new-project) · [Opening Projects](#open-file) · [Recent Files](#recent-files).

</details>

<a name="new-project"></a>

<details>
<summary>Creating a New Project</summary>

Press <kbd>Ctrl+N</kbd> or open the Command Palette (<kbd>Ctrl+K</kbd>) and choose "New Project" to create a new untitled project tab. Each project is saved as an `.actone` project file, which can contain multiple screenplay drafts and revisions in the Scripts pane. When a new project is created with no scripts, the Landing Pad allows you to create your first script with a single click.

See also [Welcome Screen](#welcome-screen) · [Project Landing Pad](#landing-pad) · [Opening Projects](#open-file) · [File Tabs](Projects-and-Backup#file-tabs).

</details>

<a name="landing-pad"></a>

<details>
<summary>Project Landing Pad</summary>

When you create a new project with no documents, or delete all existing documents from a project, ActOne displays the **Project Workspace** Landing Pad. You can save an empty project with **Ctrl+S**. It opens on the Landing Pad until you add a document.

- **New Screenplay (`.fountain`)**: Create and initialize an industry-standard screenplay with automatic pagination and formatting.
- **New Prose Document (`.md`)**: Create a Markdown document for treatments, story beat sheets, character bibles, and notes.
- **New Canvas File** opens a board for sketches, reference images, and diagrams.
- **Import or Structure Template**: Import existing files (`.fountain`, `.pdf`, `.fdx`, `.fadein`, `.scrite`, `.docx`, `.md`, `.markdown`) or start with a Three-Act, Hero's Journey, or Save the Cat structure template.
- **Sidebar Integration**: The sidebar automatically switches to the **Project & Scripts** pane where you can organize, reorder, or rename all documents in your project.

See also [Creating a New Project](#new-project) · [Scripts Manager (Multi-Document Projects)](Projects-and-Backup#scripts-manager) · [Welcome Screen](#welcome-screen).

</details>

<a name="open-file"></a>

<details>
<summary>Opening Projects</summary>

Press <kbd>Ctrl+O</kbd> or use the Command Palette (<kbd>Ctrl+K</kbd>) → "Open Project…" to open an `.actone` project (or `.fountain` / `.txt` file) via the native file dialog.

Existing project paths retain their original filename and extension case. Linux filenames differing only by case identify separate projects. Flatpak may ask you to select the project folder to grant access for reliable saving and snapshots. Canceling leaves the project unchanged.

When launched from the command line on Linux, ActOne accepts file paths as arguments (see the **Command Line Interface (CLI)** article for complete details). The app also listens for OS-level file-open events (e.g., double-clicking a .actone or .fountain file).

Importing other screenplay formats is separate from opening an existing project. Use **Import Screenplay...** for <code>.pdf</code>, <code>.fdx</code>, <code>.fadein</code>, <code>.docx</code>, <code>.fountain</code>, <code>.txt</code>, or Markdown (<code>.md</code>, <code>.markdown</code>) files. ActOne converts screenplay files into an ActOne <code>.actone</code> project and opens Markdown files as Prose documents.

See also [Welcome Screen](#welcome-screen) · [Creating a New Project](#new-project) · [File Tabs](Projects-and-Backup#file-tabs) · [Recent Files](#recent-files) · [Command Line Interface (CLI)](#cli-commands).

</details>

<a name="recent-files"></a>

<details>
<summary>Recent Files</summary>

Select a card to reopen a recent file. The Welcome screen shows the six most recent entries. To search the recent list, open the Command Palette and type `rf.`. Use the remove button on a card to remove its entry from the list. Your project file stays on disk. [Add a cover image and project details](Projects-and-Backup#project-settings)

When you reopen a saved project, ActOne returns to the document you last used, including prose documents, and restores its cursor, selection, and scroll position. Each document keeps its own position, even after working on other projects or restarting the app. This memory stays in local app storage on this computer; it is never added to the .actone bundle and does not mark your project as edited. Moving or renaming a project outside ActOne gives it a new location, so its previous position is not restored.

See also [Opening Projects](#open-file) · [Welcome Screen](#welcome-screen).

</details>

### Find commands and bring in a draft

<a name="command-palette"></a>

<details>
<summary>Command Palette</summary>

Press <kbd>Ctrl+K</kbd> to open the Command Palette. Type to filter commands across six categories:

**File:** New Project, Open Project, **Open Recent Projects**, Import Screenplay, Save Project, Save Project As, Close Active Project, Export, and [Project Settings](Projects-and-Backup#project-settings) for saved ActOne projects.

**Edit:** Undo, Redo, Cut, Copy, Paste, **Copy Current Scene**, Find/Search, and Enable/Disable Spellcheck. Copy Current Scene copies the Fountain text for the scene where the editor cursor is located.

**View:** Toggle Sidebar, Switch Sidebar Tab (Outline / Notepad), Toggle Timeline View (Alt+T), Typewriter Mode, Zen Mode, Focus Mode, Zoom In / Zoom Out / Reset Editor Scale, Show/Hide Fountain Markup, Open X-Ray Analysis, Open Breakdowns, Show Snapshots.

**Format:** Edit Title Page, Import Structure Template, Renumber Scene Headings, Clear Scene Numbers.

**Settings:** Open Settings, Open Spellcheck Settings, Set Font (Courier Prime / Courier Prime Sans), Set Paper Size (Letter / A4), Theme Manager.

**Help** includes Wiki, Interactive Tutorial, About ActOne, and Report a Bug. The syntax command opens the Fountain guide for screenplays or the Markdown guide for prose. Canvas mode offers **Export image** and **Reset the canvas**, along with shared commands such as recent files and themes. [Canvas commands](Prose-and-Canvas#canvas)

**About ActOne** opens a separate, resizable window with the installed version and release channel, release notes, and searchable credits. Select **Copy support details** to copy the version, release channel, operating system, and architecture for a bug report.

Each command shows its keyboard shortcut when available. Navigate with arrow keys and press Enter to execute. Press Escape to close. Available even when modals are open.

See also [Keyboard Shortcuts Reference](Keyboard-Shortcuts#keyboard-shortcuts).

</details>

<a name="script-import"></a>

<details>
<summary>Importing Screenplays</summary>

Use **Import Screenplay...** from the Welcome screen, editor, or Command Palette (<kbd>Ctrl+K</kbd>) to convert an existing screenplay into an ActOne project.

Supported formats are:
- PDF Screenplay (<code>.pdf</code>)
- Final Draft XML (<code>.fdx</code>)
- Fade In project files (<code>.fadein</code>)
- Scrite archives (<code>.scrite</code>)
- Microsoft Word (<code>.docx</code>)
- Fountain (<code>.fountain</code>)
- Plain text (<code>.txt</code>)
- Markdown documents (<code>.md</code>, <code>.markdown</code> — imported as Prose)

ActOne opens the **All Supported Scripts** picker directly (with per-format filters also available), converts the source, and immediately opens it as an unsaved <code>Untitled.actone</code> project ready for editing, without interrupting you with an immediate save dialog. You can save whenever you are ready (<kbd>Ctrl+S</kbd>).

### Drag-and-Drop
You can drag and drop any supported file directly into ActOne:
- **Dropping into the main window**: Opens the file as a new <code>Untitled.actone</code> project.
- **Dropping into the Project & Scripts pane**: Adds the file directly into your current project as an additional script (or prose document for Markdown).

*Note: When importing PDF or Microsoft Word (`.docx`) files, a brief notice will remind you to review the title page, scene headings, character cues, and dialogue, as formatting varies across applications. When importing Scrite (`.scrite`) files, ActOne imports title page metadata, ActBreak, Episode Break, synopses, scene headings, action, characters, parentheticals, dialogue, shots, and transitions; Scrite-specific features such as the structure canvas, notes, attachments, and character relationships are not imported.*

See also [Opening Projects](#open-file) · [Creating a New Project](#new-project) · [ActOne Bundle Format (.actone)](Projects-and-Backup#actone-bundle).

</details>

### Learn inside the app

<a name="interactive-tutorial"></a>

<details>
<summary>Interactive Tutorial</summary>

You can launch the **Interactive Tutorials** from the Welcome screen or by searching for it in the Command Palette (<kbd>Ctrl+K</kbd>).

Choose from three interactive learning paths:
- **Basic UI:** An end-to-end guided walkthrough of the workspace: the Landing Pad (screenplays, prose, and visual canvas), Activity Bar side panels, document tabs, Timeline View (interactive playhead scrubbing & zooming), Timeline Options, and the Status Bar, concluding with power-user Command Palette navigation.
- **Basic Fountain Syntax:** A hands-on typing sandbox where you practice standard screenplay elements (scene headings, characters, dialogue, parentheticals, transitions, and camera shots) with real-time feedback as you type.
- **Advanced Syntax:** Master professional screenplay markup — act and sequence sections, scene synopses, color tags, storylines, and production breakdown markers — followed by hands-on navigation in a sample multi-scene project.

See also [Welcome Screen](#welcome-screen) · [Command Palette](#command-palette).

</details>

<a name="cli-commands"></a>

<details>
<summary>Command Line Interface (CLI)</summary>

ActOne can be launched directly from the terminal on **Linux**.

### Basic Usage
```bash
actone [file_path]
```

When launched without arguments, ActOne displays the Welcome screen.

### Supported File Arguments
Passing a file path opens or imports the document directly:

- **Native Projects & Screenplays**:
  - `actone screenplay.actone` — Opens the `.actone` project bundle directly into the editor.
  - `actone script.fountain` — Opens the Fountain screenplay directly with live formatting.
  - `actone notes.txt` — Opens a plain text file.

- **Instant Imports**:
  - `actone draft.pdf` — Automatically converts the PDF screenplay and opens it as a project ready for editing.
  - `actone draft.docx` — Converts a Microsoft Word screenplay into an unsaved project.
  - `actone draft.fdx` — Converts Final Draft XML into an unsaved project.
  - `actone draft.fadein` — Converts Fade In project files into an unsaved project.
  - `actone treatment.md` — Converts Markdown as a prose document in an unsaved project.

See also [Opening Projects](#open-file) · [Importing Screenplays](#script-import) · [Welcome Screen](#welcome-screen).

</details>

<a name="quick-guide"></a>

<details>
<summary>Open the Quick Guide with F1</summary>

Press <kbd>F1</kbd> to open the Quick Guide. Use the search box in the relevant tab.

- **Shortcuts:** The current keyboard shortcut registry, including file actions, navigation, editor commands, and zoom controls.
- **Quick Actions** lists Command Palette prefixes that jump to scenes, recent projects, and other results.
- **Syntax Reference:** The current Fountain syntax registry, including scene headings, characters, transitions, actions, shots, lyrics, centered text, dual dialogue, sections, synopses, markers, storylines, and scene colors.

Select **Wiki** in the footer to open the full manual in your browser.

See also [Keyboard Shortcuts Reference](Keyboard-Shortcuts#keyboard-shortcuts) · [Command Palette](#command-palette).

</details>

[Back to wiki home](Home)
