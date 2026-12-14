# Organize a draft without losing your place

Start with one change you can see in the Outline. Add more detail as the story takes shape.

1. Add a line such as `# Act One` above your first scene. Open **Outline** to see the new section.
2. Add a short recap below a scene heading with `=` followed by the recap. Use a marker for a note you want to come back to.
3. To change the order, drag a scene by its handle in the Outline. Read the scenes around its new position before saving.

## Look up the details

Open a topic below when you need it.

### Mark scenes and track storylines

<a name="scene-highlighting"></a>

<details>
<summary>Scene Highlighting (Color Coding)</summary>

Right-click a scene heading and choose **Highlight Scene** → pick a color (Red, Orange, Yellow, Green, Blue, Purple, Pink) or **Clear Highlight** to remove it. Color is stored as `[[color name]]` on the scene heading line. Hex codes also work: `[[#ff0000]]`

**7 supported named colors:** red, orange, yellow, green, blue, purple, pink.

Highlighted scenes display colored scene tag text in the editor, color-tinted number badges in the Outline Navigator, and color-coded segments in the Timeline. Scene colors are also exported as color-tagged elements in FDX format. The Outline Navigator's filter popover lets you filter by scene color with count badges.

See also [Color Markers & Notes](#notes-markers) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="notes-markers"></a>

<details>
<summary>Color Markers &amp; Notes</summary>

Insert inline notes anywhere using double-bracket syntax: `[[marker color: description]]`

**Example:** `[[marker red: Fix description here]]`

**11 supported marker colors:** blue, brown, cyan, green, magenta, orange (default), pink, purple, red, yellow, none. Hex codes also work: `[[marker #ff6600: Note]]`

Use the right-click menu → **Drop Marker** to insert markers without remembering syntax. View and filter all markers in the Markers sidebar (filter by text or color). Markers are visible in the editor with a colored indicator but are stripped from Fountain exports.

See also [Markers List](Workspace-and-Navigation#markers-list).

</details>

<a name="storylines"></a>

<details>
<summary>Storyline Tags</summary>

Tag scene headings with storyline labels using `[[storyline Label]]` syntax on a heading line. Multiple storylines are comma-separated: `[[storyline Plot A, Romance]]`

Storyline labels appear as tags in the Outline Navigator for each scene. The Outline Navigator lets you filter by storyline to isolate specific narrative threads.

See also [Scene Highlighting (Color Coding)](#scene-highlighting) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

### Build and rearrange the structure

<a name="structure-templates"></a>

<details>
<summary>Structure Templates</summary>

Choose **Templates** on the Welcome screen, or open the Command Palette and choose **Import Structure Template**. Select a template on the left to preview its numbered beats on the right. You can select a focused template with **Enter** or **Space**.

1. **Three-Act Structure** (10 beats) — Classical Western filmmaking.
2. **Save the Cat!** (15 beats) — Blake Snyder's beat sheet.
3. **The Hero's Journey** (11 beats) — Joseph Campbell's monomyth.
4. **The Story Circle** (6 beats) — Dan Harmon's story circle.
5. **Freytag's Pyramid** (5 beats) — Gustav Freytag's dramatic arc.
6. **John Truby's 7 Key Steps** — From "The Anatomy of Story".
7. **Michael Hauge's 6 Stage Journey** (10 beats) — Inner + outer journey.
8. **The Sequence Approach** (8 beats) — Frank Daniel's 8 sequences.

In an empty project, select **Create Script** to start a Fountain draft from the template. In an existing screenplay, choose **Insert at Cursor**, **Append to End**, or **Overwrite Screenplay**. Overwriting asks for confirmation. Templates use `# Beat` section headings and `= Description` synopsis lines.

See also [Sections & Hierarchy](Screenplay-Syntax#sections) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="scene-reorder"></a>

<details>
<summary>Scene Drag-and-Drop Reordering</summary>

In the Outline Navigator, drag scenes by the grab handle to reorder them. A visual insertion indicator shows where the scene will land, and your screenplay text and formatting update automatically.

See also [Outline Navigator](Workspace-and-Navigation#outline-navigator) · [Structure Templates](#structure-templates).

</details>

<a name="structure-lines-and-folding"></a>

<details>
<summary>Structure lines and folding</summary>

Open the Command Palette and choose **Show Structure Lines** to display the act, sequence, and scene lines in the screenplay margin. Hover over a line to see its heading. Click the line to jump to that heading and move the writing cursor there.

Use the **Collapse** control in the margin to fold an act, sequence, or scene while you work on the surrounding pages. Select **Expand** to see its body again. Folding changes what is visible in the editor and keeps the text in the draft. To change scene order, drag the scene in the Outline.

[Sections and hierarchy](Screenplay-Syntax#sections) · [Outline Navigator](Workspace-and-Navigation#outline-navigator)

</details>

[Back to wiki home](Home)
