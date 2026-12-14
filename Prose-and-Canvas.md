# Make room for your story notes

Keep your screenplay open in the same project as your treatment, research, or a board of ideas.

1. Open **Project** on the left and use the add button. Choose prose for a document or Canvas for a board.
2. In prose, type `# Treatment` to make a heading, then write a paragraph. On a Canvas, add two text items and try joining them with an arrow.
3. Press **Ctrl+S** to save your project with the new document inside it.

In a prose document, use **Insert Image…**, paste a picture, or drop a PNG, JPEG, or WebP onto the editor. Enter a description and choose whether to keep the image or use a smaller optimized copy. When Markdown export creates an adjacent image folder, send it with the Markdown file so the relative image links continue to work.

## Look up the details

Open a topic below when you need it.

### Work in prose or on a board

<a name="canvas"></a>

<details>
<summary>Canvas</summary>

Canvas is a hand-drawn space for planning your story with text, shapes, arrows, and pictures.

In the project document list, choose **Add → Canvas**, or choose **New Canvas File** in an empty project's main action list.

Use the editor toolbar to select, draw, add text and images, and connect ideas with arrows. Select an item to change its colors, line appearance, and other styles. Drag selection handles to resize or rotate items. Undo and redo work inside Canvas.

After adding a PNG, JPEG, or WebP picture, choose **Keep original** to preserve its quality or **Optimize image** to preview a smaller copy and compare file sizes. Choose **Use optimized** to apply it. Optimization fits within 2400 pixels, preserves transparency, and leaves your source file untouched. Its position and size on the board stay the same. Optimization is final for the project copy: undo and redo keep the optimized picture. If no smaller copy can be made, the original is retained. Other image formats keep their normal import behaviour.

Save your project normally, or press Ctrl/Command+S. Canvas documents and their pictures are stored inside your project, so they travel together. When autosave is enabled, Canvas edits are saved with the project.

With the board active, open the Command Palette (**Ctrl+K**) and choose **Export image**, or press **Ctrl+P** to open the image export dialog. To clear the whole board, choose **Reset the canvas** in the Command Palette and confirm. Existing screenplay and prose projects continue to open. Saving an older project upgrades its storage format. Use the current app version for projects containing Canvas documents.

</details>

<a name="prose-markdown-editor"></a>

<details>
<summary>Prose &amp; Markdown Editing</summary>

ActOne's Prose & Markdown editor provides an intuitive, formatted Markdown editing experience with live inline decorations:

### Always-Visible Syntax Highlighting
Markdown syntax characters remain clearly visible and styled with subtle contrasting colors:
- **Headers**: `# Header 1`, `## Header 2`, `### Header 3`
- **Emphasis**: `**bold**`, `*italic*`, `~~strikethrough~~`
- **Code**: ``inline code``
- **Links**: `[Link Text](https://example.com)`

### Images in PDF Export
Imported PNG, JPEG, and WebP images are embedded in prose PDFs in all five export styles. Images keep their proportions, are centered within the chosen style's margins, and shrink to fit the printable page. Small images retain their size. When an image needs more space, it moves to the next page. The PDF preview includes images, and the Classic page counter includes the space they occupy. Images should be on their own paragraph; image references within running text retain their descriptions.

### Stepped Blockquote Left Rail
- Typing `>`, `>>`, or `>>>` generates a solid stepped colored indicator bar on the left.
- Each nesting level precisely matches the width of the `>` syntax markers (`1ch` per depth level), with the `>` markers embedded cleanly inside the rail.
- **Smart Nesting**: Typing `>` on an empty blockquote line automatically collapses spaces and groups the arrows together (`>> `, `>>> `).
- **Enter Continuation**: Pressing <kbd>Enter</kbd> maintains the current blockquote depth. Pressing <kbd>Enter</kbd> on an empty blockquote line (or double-Enter) clears the prefix and exits to a fresh line.

### Lists & Smart Indentation
- **Unordered Lists**: Type `- `, `* `, or `+ ` to start a bulleted list.
- **Ordered Lists**: Type `1. ` to start a numbered list.
- **Tab to Sub-Item**: Pressing <kbd>Tab</kbd> indents the list item by 2 spaces and starts a sub-item (automatically resetting numbered sub-items to start at `1.`).
- **Shift-Tab / Enter to Parent Item**: Pressing <kbd>Shift-Tab</kbd> or pressing <kbd>Enter</kbd> on an empty sub-item un-indents back to the parent level and restores sequential numbering (e.g. continuing from `2. Second item` to `3. Third item`).
- **Blockquote Nesting via Tab**: Pressing <kbd>Tab</kbd> inside a blockquote increases depth (`>` → `>>`), while <kbd>Shift-Tab</kbd> decreases depth.

See also [Markdown & Prose Overview](#markdown-overview) · [Lists & Interactive Task Checkboxes](#markdown-lists) · [Blockquotes & Stepped Rails](#markdown-blockquotes) · [Tables & Grid Formatting](#markdown-tables) · [Document Notepad](Workspace-and-Navigation#notepad).

</details>

<a name="markdown-overview"></a>

<details>
<summary>Get started with Markdown</summary>

ActOne features first-class multi-document workspace support. In addition to industry-standard Fountain screenplays, you can create and edit **Prose Documents (`.md`)** directly inside your `.actone` project bundles.

### Why Use Prose in ActOne?
- **Treatment & Beat Sheets**: Write comprehensive story treatments and narrative overviews alongside your screenplay drafts.
- **Character Bibles & World-Building**: Maintain rich lore, locations, character biographies, and production notes.
- **Director's Pitch & Synopses**: Craft polished pitch decks, series bibles, and episode breakdowns.

### Live Inline Formatting
ActOne's Prose editor renders Markdown elements with live inline visual styling while keeping the underlying markdown syntax characters clean, readable, and fully editable.

### Quick Syntax Summary
| Element | Syntax Example | Rendered Style |
| :--- | :--- | :--- |
| **Heading 1** | `# Title` | Large bold title |
| **Heading 2** | `## Section` | Subsection title |
| **Bold** | `**bold text**` | **bold text** |
| **Italic** | `*italic text*` | *italic text* |
| **Highlight** | `==highlighted==` | highlighted |
| **Strikethrough** | `~~deleted~~` | ~~deleted~~ |
| **Inline Code** | `` `code` `` | Monospace tag |
| **Bulleted List** | `- Item` or `* Item` | Clean bullet list |
| **Numbered List** | `1. Item` | Sequential list |
| **Task Checkbox** | `- [ ] To-do` | Interactive checkbox |
| **Blockquote** | `> Quote` | Stepped colored rail |
| **Table** | `| Col 1 | Col 2 |` | Interactive table |

See also [Headings & Section Dividers](#markdown-headings) · [Text Formatting & Emphasis](#markdown-formatting) · [Lists & Interactive Task Checkboxes](#markdown-lists) · [Blockquotes & Stepped Rails](#markdown-blockquotes) · [Prose & Markdown Editing](#prose-markdown-editor).

</details>

### Format your prose

<a name="markdown-headings"></a>

<details>
<summary>Headings &amp; Section Dividers</summary>

Structure your prose documents into hierarchical sections using Markdown heading prefixes:

### Heading Levels
Prefix any line with one to six hash (`#`) characters followed by a space:
- `# Heading 1` — Document Title or Major Chapter
- `## Heading 2` — Act or Main Section
- `### Heading 3` — Subsection or Beat
- `#### Heading 4` — Sub-beat or Detailed Note
- `##### Heading 5` — Minor Header
- `###### Heading 6` — Sub-header

> [!TIP]
> Headings automatically populate the **Outline View** in the sidebar, allowing you to jump instantly between chapters and sections.

### Horizontal Rules (Dividers)
Create a clean horizontal dividing line between scenes or sections by typing three or more hyphens, asterisks, or underscores on their own line:
```markdown
---
```
or
```markdown
***
```

See also [Markdown & Prose Overview](#markdown-overview) · [Text Formatting & Emphasis](#markdown-formatting) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="markdown-formatting"></a>

<details>
<summary>Text Formatting &amp; Emphasis</summary>

Style inline words and phrases with standard Markdown emphasis:

### Bold & Italic
- **Bold**: Wrap text with double asterisks or double underscores:
  `**important beat**` or `__important beat__`
- **Italic**: Wrap text with single asterisks or single underscores:
  `*whispering voice*` or `_whispering voice_`
- **Bold + Italic**: Wrap text with triple asterisks:
  `***crucial plot twist***`

### Highlight
Wrap text with double equals to mark it with a theme-adaptive solid yellow highlight box (Ctrl+Shift+H):
`==highlighted note==`
Highlighting can safely be applied across any screenplay element (character cues, scene headings, dialogue, transitions, action) without altering line classifications.

### Strikethrough
Wrap text with double tildes to mark deleted or revised ideas:
`~~discarded scene concept~~`

### Inline Code & Monospace
Wrap text in single backticks for technical terms, timecodes, or cues:
```markdown
Set lighting cue to `CUE_NIGHT_04` at `01:24:10`.
```

### Hyperlinks
Create clickable external links using standard Markdown link syntax:
`[ActOne Website](https://iyal.ink)`
ActOne displays an external link affordance icon next to the link so you can open it in your default web browser with a single click.

See also [Markdown & Prose Overview](#markdown-overview) · [Headings & Section Dividers](#markdown-headings) · [Lists & Interactive Task Checkboxes](#markdown-lists).

</details>

<a name="markdown-lists"></a>

<details>
<summary>Lists &amp; Interactive Task Checkboxes</summary>

Create bulleted lists, sequential numbered steps, and interactive to-do checklists in your notes and prose documents.

### Bulleted (Unordered) Lists
Start a line with a dash (`-`), asterisk (`*`), or plus (`+`) followed by a space:
```markdown
- Character motivations
* Key story beats
+ Unresolved conflicts
```
ActOne replaces the raw prefix with clean, aligned bullet indicators with comfortable spacing.

### Numbered (Ordered) Lists
Start a line with a number followed by a period and space:
```markdown
1. Setup and Inciting Incident
2. Rising Action and Midpoint Climax
3. Climax and Resolution
```
- **Automatic Re-numbering**: Pressing <kbd>Enter</kbd> automatically generates the next sequential number (e.g. `2.`, `3.`).
- If you delete or reorder items, ActOne maintains smooth sequential order.

### Interactive Task Checklists
Create task checkboxes for production to-do lists and revision trackers:
```markdown
- [ ] Research period costumes
- [x] Finalize dialogue polish for Act II
```
> [!NOTE]
> Checkboxes are **interactive**! You can click the checkbox directly inside the editor to toggle between completed (`[x]`) and pending (`[ ]`). Completed task lines receive a clean subtle strikethrough.

### Smart List Navigation
- **Indent Sub-item**: Press <kbd>Tab</kbd> to indent a list item into a nested sub-list.
- **Un-indent**: Press <kbd>Shift+Tab</kbd> to un-indent back to the parent level.
- **Exit List**: Press <kbd>Enter</kbd> on an empty list item to immediately clear the marker and resume standard paragraph writing.

See also [Markdown & Prose Overview](#markdown-overview) · [Blockquotes & Stepped Rails](#markdown-blockquotes) · [To-Do Tasks](Workspace-and-Navigation#tasks).

</details>

<a name="markdown-blockquotes"></a>

<details>
<summary>Blockquotes &amp; Stepped Rails</summary>

Highlight important quotes, voice-over transcripts, or script citations using blockquotes.

### Creating Blockquotes
Start a line with a greater-than symbol (`>`) followed by a space:
```markdown
> "Every great story is born from a single moment of genuine vulnerability."
```

### Visual Stepped Indicator Rails
- ActOne renders blockquotes with vertical colored indicator rails on the left margin.
- Each nesting depth adds a distinct stepped indentation level.

### Multi-Level Nesting
Nest blockquotes for character back-and-forths or threaded notes:
```markdown
> Producer Notes:
>> Director Response: We will adjust the lighting for this scene.
```

### Smart Keyboard Shortcuts
- **Increase Depth**: Press <kbd>Tab</kbd> on a blockquote line to increase nesting depth (`>` → `>>`).
- **Decrease Depth**: Press <kbd>Shift+Tab</kbd> to decrease nesting depth (`>>` → `>`).
- **Continue on Enter**: Pressing <kbd>Enter</kbd> preserves the active blockquote depth on the new line.
- **Exit Blockquote**: Pressing <kbd>Enter</kbd> on an empty blockquote line clears the quote rail and returns to standard text.

See also [Markdown & Prose Overview](#markdown-overview) · [Lists & Interactive Task Checkboxes](#markdown-lists) · [Prose & Markdown Editing](#prose-markdown-editor).

</details>

<a name="markdown-tables"></a>

<details>
<summary>Tables &amp; Grid Formatting</summary>

Create structured tables for character grids, schedule timelines, scene breakdowns, or budget summaries.

### Table Syntax
Separate column values using pipe (`|`) characters, and define the header separator with hyphens (`---`):

```markdown
| Scene | Location | Characters | Mood |
| :--- | :--- | :--- | :--- |
| 1 | Int. Detective Office | Nirmal, Kasi | Tense |
| 2 | Ext. Waterfront | Nirmal | Melancholic |
```

### Column Alignment
- **Left Align**: `:---` (default)
- **Center Align**: `:---:`
- **Right Align**: `---:`

### Visual tables
Right-click in prose and choose **Insert Table** to choose the number of body rows and columns. Existing Markdown tables also appear as a grid with a shaded header, clear borders, and wrapping text.

- Click or double-click a cell to edit it. Double-click selects the cell text. Changes are saved as you type.
- Press <kbd>Tab</kbd> or <kbd>Shift+Tab</kbd> to move between cells. Tab in the final cell adds a row.
- Right-click a cell to insert or delete rows and columns, or align a column left, centre, or right. The header row and final column are protected.
- Press <kbd>Escape</kbd> to return to the document. Undo and redo work with cell edits.

### Images in prose
Right-click and choose **Insert Image…**, paste a picture, or drop one into the document. PNG, JPEG, and WebP are supported, up to 40 MB and 40 million pixels per image.

Choose **Keep original** for unchanged quality. **Optimize image** prepares a smaller copy and shows its size before you choose **Insert optimized**. Large pictures fit within 2400 pixels; transparency is preserved. Your original file is never changed. Once an optimized copy is inserted, undo and redo keep that optimized version; they do not restore the pre-optimization image.

Images use short names such as `image1`, `image2`, and `image3` in your document. The picture data is kept separately, so editing the description never exposes a long block of image text. Existing embedded pictures are converted to these short references when opened in prose.

Deleting a prose image removes its stored picture from the project on the next save, unless another prose document still uses it. Undo remains available during the current editing session; saving again after Undo includes the restored picture.

Images fit the writing area. Use the controls below a picture to edit its description, replace it, or remove it. Images are included inside your saved ActOne project, so you can move or share the project without carrying the originals separately. Use the current version of ActOne to open projects containing prose images.

PDF exports include imported pictures. Markdown exports place pictures in a folder beside the document; browser downloads include the document and pictures together in a ZIP. Keep those files together when sharing.

See also [Markdown & Prose Overview](#markdown-overview) · [Prose & Markdown Editing](#prose-markdown-editor) · [Fenced Code Blocks & Preformatted Text](#markdown-codeblocks).

</details>

<a name="markdown-codeblocks"></a>

<details>
<summary>Fenced Code Blocks &amp; Preformatted Text</summary>

Embed multi-line technical snippets, camera rig setups, or preformatted text blocks using fenced code blocks.

### Creating Code Blocks
Wrap the content in triple backticks:

````markdown
```json
{
  "scene": "Opening Teaser",
  "camera": "Arri Alexa Mini LF",
  "lens": "Signature Prime 35mm"
}
```
````

Code blocks render in a high-contrast monospace container with distinct background tinting and preserved whitespace formatting.

See also [Markdown & Prose Overview](#markdown-overview) · [Text Formatting & Emphasis](#markdown-formatting) · [Tables & Grid Formatting](#markdown-tables).

</details>

[Back to wiki home](Home)
