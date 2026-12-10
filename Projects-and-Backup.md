# Projects and backup

The project is the file you save and move. Documents are the individual screenplays, prose files, and canvases inside it. Open the project before choosing the document you want to edit.

For a complete backup, copy the saved project and its associated snapshot folder. The latter lives under the hidden `.snapshots` directory next to the project. To retrieve a draft safely, use **Open as File** on a snapshot and save the recovered copy under a new name.

- [Snapshots (Version History)](#snapshots)
- [Scripts Manager (Multi-Document Projects)](#scripts-manager)
- [File Tabs](#file-tabs)
- [ActOne Bundle Format (.actone)](#actone-bundle)
- [Saving Projects](#save)
- [Title Page Editor](#title-page-editor)

<a name="snapshots"></a>

## Snapshots (Version History)

The Snapshots panel saves point-in-time copies of your screenplay for easy rollback. Enable via Settings → Snapshots.

**Creating Snapshots:**
- **Manual**: Add an optional comment and tag in the panel header, then click **New Snapshot**.
- **Auto-snapshot**: Enable in Settings to take automatic snapshots at regular intervals (1–60 min). Auto-snapshots preserve your live, unsaved words directly from memory even when Auto-Save is switched off.
- **On save**: Automatically snapshots your screenplay every time you save.

**Managing Snapshots:**
- Each snapshot shows the date/time, file size, comment, and tag (MANUAL, SAVE, AUTO, or custom).
- Filter by tag type using the tag buttons at the top.
- Three-dot menu on each snapshot:
  - **Open as File** — Opens the snapshot as a new unsaved project. Your current project stays open, so you can compare versions and save the recovered copy under a new name.
  - **Delete** — Removes the snapshot permanently.

Click **Open Snapshots Folder** to browse saved versions directly in your system file manager.

If the snapshot list is missing or damaged, ActOne can rebuild it from saved snapshot files. These copies appear as **Recovered snapshot** and are kept until you delete them. Their original comments and tags may be unavailable.

See also [Sidebar Panels Overview](Workspace-and-Navigation#sidebar-panels) · [Settings Overview](Settings-and-Accessibility#settings-overview).

<a name="scripts-manager"></a>

## Scripts Manager (Multi-Document Projects)

Open **Project** in the Activity Bar to manage the screenplays, prose documents, and canvases inside an `.actone` project.

- **Add New File** opens the choices for a screenplay, prose document, or Canvas.
- **Import**: Download menu opens native file dialog to import Screenplays or Markdown Prose files.
- **Rename**: Double-click a document name for inline edit, or select three-dot menu → **Rename**; press <kbd>Enter</kbd> to save, <kbd>Escape</kbd> to cancel. All per-document metadata (todos, notepad, parked items, character genders, and production tags) is automatically preserved and migrated.
- **Duplicate**: Three-dot menu → Duplicate creates a copy with a unique name and auto-selects the name for renaming.
- **Reorder**: Drag-and-drop documents by the left drag handle within the list, or use the three-dot menu → Move Up / Move Down.
- **Delete**: Three-dot menu → Delete (with confirmation). Automatically cleans up document metadata. If all documents in a project are deleted, the project gracefully enters the Landing Pad state.
- Click a document card to open it. A spinning ActOne logo appears in the editor while the document prepares; you can select another document at any time. Your cursor and scroll position are restored when you return. Undo history starts fresh each time you switch documents. The script appears first, then page estimates update. Outline, Timeline, and detailed statistics populate only while their views are open. Snapshot history loads when you open its pane; automatic snapshots still run when enabled. Use PDF preview for exact pagination. The Status Bar shows the active document name — click it to quickly switch.

See also [ActOne Bundle Format (.actone)](#actone-bundle) · [Sidebar Panels Overview](Workspace-and-Navigation#sidebar-panels).

<a name="file-tabs"></a>

## File Tabs

Open multiple projects simultaneously as tabs in the header bar:

- **Project Tabs:** The active project tab is clearly highlighted, with an indicator dot if there are unsaved changes.
- **Close button:** Click the X icon on any tab, or press <kbd>Alt+Q</kbd> to close the active project.
- Right-click a tab for **Close**, **Close Others**, or **Close All** (prompts to save any modified files).
- Scroll horizontally through tabs using the mouse wheel on the tab bar.
- Keyboard navigation: press <kbd>Ctrl+Tab</kbd> / <kbd>Ctrl+PageDown</kbd> (next tab) or <kbd>Ctrl+Shift+Tab</kbd> / <kbd>Ctrl+PageUp</kbd> (previous tab).
- **New tab button (`+`):** Click to create a new project (<kbd>Ctrl+N</kbd>).

See also [Opening Projects](Getting-Started#open-file) · [Creating a New Project](Getting-Started#new-project) · [Scripts Manager (Multi-Document Projects)](#scripts-manager).

<a name="actone-bundle"></a>

## ActOne Bundle Format (.actone)

The **.actone** format packages your entire project into a single portable file:

- **Documents and images** include screenplay text, Markdown text, Canvas drawings, and their bundled pictures.
- **Character Profiles & Genders**: Character notes and tracking data.
- **Task Checklists**: To-do revision items per document.
- **Document Notepad**: Research notes and scratchpads.
- **Parked Snippets**: Cut scenes and parked ideas.
- **Sprint History**: Writing sprint analytics and statistics.
- **Production Tags**: Scene breakdown tags and color coding.
- **Workspace Settings**: Project-specific preferences.

Saving a supported older project can update its storage format. Keep a backup before opening it in a newer version. Current UrAI conversations and remembered editor positions live in local app storage. Snapshots live beside the project under `.snapshots`.

See also [Scripts Manager (Multi-Document Projects)](#scripts-manager) · [Sidebar Panels Overview](Workspace-and-Navigation#sidebar-panels) · [Saving Projects](#save).

<a name="save"></a>

## Saving Projects

<kbd>Ctrl+S</kbd> saves the active project. For .actone projects, this saves all documents, notes, tasks, and settings. For plain .fountain files, it writes the Fountain text directly.

<kbd>Ctrl+Shift+S</kbd> opens Save Project As, allowing you to save as .actone (recommended for all features) or .fountain.

You can keep writing while a save finishes. Changes made during that save remain marked as unsaved until the next successful save. If a save fails, your previous project file is preserved.

When closing the app, ActOne checks all open projects for unsaved changes and prompts you to save, discard, or cancel.

See also [ActOne Bundle Format (.actone)](#actone-bundle) · [File Tabs](#file-tabs) · [Auto-Save](Settings-and-Accessibility#auto-save).

<a name="title-page-editor"></a>

## Title Page Editor

Open the Command Palette → "Edit Title Page" to set your screenplay's metadata. Two views:

**Form View:** Fields for Title, Author, Credit, Source, Contact (multi-line), and Draft Date.

**Fountain View:** Raw Fountain title page syntax in a text area. Changes sync bidirectionally with the Form view.

Fields are stored in standard Fountain title page format (`Title:`, `Author:`, `Credit:`, `Source:`, `Contact:`, `Draft date:`). The title page appears in PDF exports. "Apply to Document" merges the edited title page back into the full screenplay text.

See also [PDF Export](Exporting-and-Sharing#export-pdf) · [ActOne Bundle Format (.actone)](#actone-bundle).

[Back to wiki home](Home)
