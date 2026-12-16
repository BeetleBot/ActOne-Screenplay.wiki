# Save a draft and keep a copy

Think of an `.actone` project as one file that holds your drafts, notes, and boards. Save the project whenever you want to keep changes to any of them.

1. Press **Ctrl+S** to save the project. If this is your first save, choose a folder you'll remember.
2. Open **Project** on the left to switch drafts. To try a big rewrite, open the draft's three-dot menu and choose **Duplicate**.
3. To check an earlier version, open **Snapshots** and choose **Open as File** on the copy you want to read.

For a complete backup, copy the saved project and its associated snapshot folder. The latter lives under the hidden `.snapshots` directory next to the project. To retrieve a draft safely, use **Open as File** on a snapshot and save the recovered copy under a new name.

## Look up the details

Open a topic below when you need it.

### Recover an earlier draft

<a name="snapshots"></a>

<details>
<summary>Snapshots (Version History)</summary>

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

</details>

### Organize and save your projects

<a name="project-settings"></a>

#### Edit project details and cover image

With a saved `.actone` project open, press **Ctrl+K** and choose **Project Settings**. Enter a genre and logline, or add, change, or remove the project image. Choose **Compressed** for a smaller thumbnail or **High quality** for a sharper image and larger project file. Select the quality before choosing a JPEG, PNG, or WebP image. To use a new quality setting for an existing cover, select the image again.

Select **Apply** to save the details while keeping Project Settings open. The details travel with the project and appear on its card in **Recent files**. [Welcome screen](Getting-Started#welcome-screen)

<a name="scripts-manager"></a>

<details>
<summary>Manage drafts in the Project panel</summary>

Open **Project** in the Activity Bar to manage the screenplays, prose documents, and canvases inside an `.actone` project.

- **Add New File** opens the choices for a screenplay, prose document, or Canvas.
- **Import**: Download menu opens native file dialog to import Screenplays or Markdown Prose files.
- **Rename**: Double-click a document name for inline edit, or select three-dot menu → **Rename**; press <kbd>Enter</kbd> to save, <kbd>Escape</kbd> to cancel. All per-document metadata (todos, notepad, parked items, character genders, and production tags) is automatically preserved and migrated.
- **Duplicate**: Three-dot menu → Duplicate creates a copy with a unique name and auto-selects the name for renaming.
- **Reorder**: Drag-and-drop documents by the left drag handle within the list, or use the three-dot menu → Move Up / Move Down.
- Open the three-dot menu on a screenplay, prose document, or canvas and choose **Delete**. After you confirm, you can reuse the name immediately. Press **Ctrl+S** to save the removal. Deleting the last document returns you to the Landing Pad, where you can save the empty project.
- **Recover a deleted document** only from an earlier project file or a snapshot that contains it. Deletion cannot be undone. To open a snapshot, go to **Snapshots** and select **Open as File** from its three-dot menu.
- Click a document card to open it. A spinning ActOne logo appears in the editor while the document prepares; you can select another document at any time. Your cursor and scroll position are restored when you return. Undo history starts fresh each time you switch documents. The script appears first, then page estimates update. Outline, Timeline, and detailed statistics populate only while their views are open. Snapshot history loads when you open its pane; automatic snapshots still run when enabled. Use PDF preview for exact pagination. The Status Bar shows the active document name — click it to quickly switch.

See also [ActOne Bundle Format (.actone)](#actone-bundle) · [Sidebar Panels Overview](Workspace-and-Navigation#sidebar-panels).

</details>

<a name="file-tabs"></a>

<details>
<summary>File Tabs</summary>

Open multiple projects simultaneously as tabs in the header bar:

- **Project Tabs:** The active project tab is clearly highlighted, with an indicator dot if there are unsaved changes.
- **Close button:** Click the X icon on any tab, or press <kbd>Alt+Q</kbd> to close the active project.
- Right-click a tab for **Close**, **Close Others**, or **Close All** (prompts to save any modified files).
- Scroll horizontally through tabs using the mouse wheel on the tab bar.
- Keyboard navigation: press <kbd>Ctrl+Tab</kbd> / <kbd>Ctrl+PageDown</kbd> (next tab) or <kbd>Ctrl+Shift+Tab</kbd> / <kbd>Ctrl+PageUp</kbd> (previous tab).
- **New tab button (`+`):** Click to create a new project (<kbd>Ctrl+N</kbd>).

See also [Opening Projects](Getting-Started#open-file) · [Creating a New Project](Getting-Started#new-project) · [Scripts Manager (Multi-Document Projects)](#scripts-manager).

</details>

<a name="actone-bundle"></a>

<details>
<summary>What is inside an .actone file?</summary>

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

</details>

<a name="save"></a>

<details>
<summary>Saving Projects</summary>

<kbd>Ctrl+S</kbd> saves the active project. For .actone projects, this saves all documents, notes, tasks, and settings. For plain .fountain files, it writes the Fountain text directly.

<kbd>Ctrl+Shift+S</kbd> opens Save Project As, allowing you to save as .actone (recommended for all features) or .fountain. If you omit an extension, ActOne adds it automatically and asks for confirmation before replacing an existing file at that path.

You can keep writing while a save finishes. Changes made during that save remain marked as unsaved until the next successful save. If a save fails, your previous project file is preserved.

When closing the app, ActOne checks all open projects for unsaved changes and prompts you to save, discard, or cancel.

See also [ActOne Bundle Format (.actone)](#actone-bundle) · [File Tabs](#file-tabs) · [Auto-Save](Settings-and-Accessibility#auto-save).

</details>

<a name="title-page-editor"></a>

<details>
<summary>Title Page Editor</summary>

Open the Command Palette → "Edit Title Page" to set your screenplay's metadata. Two views:

**Form View:** Fields for Title, Author, Credit, Source, Contact (multi-line), and Draft Date.

**Fountain View:** Raw Fountain title page syntax in a text area. Changes sync bidirectionally with the Form view.

Fields are stored in standard Fountain title page format (`Title:`, `Author:`, `Credit:`, `Source:`, `Contact:`, `Draft date:`). The title page appears in PDF exports. "Apply to Document" merges the edited title page back into the full screenplay text.

See also [PDF Export](Exporting-and-Sharing#export-pdf) · [ActOne Bundle Format (.actone)](#actone-bundle).

</details>

[Back to wiki home](Home)
