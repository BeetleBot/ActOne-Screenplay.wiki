# Choose what to send

Open the document you want to send before exporting. You can keep editing your saved project after you share a copy.

1. For someone who will read your draft, press **Ctrl+P** to open PDF Preview and export. Check the preview, then save the PDF.
2. For someone who will edit the screenplay in another app, press **Ctrl+Shift+P** and choose Fountain, Final Draft, Fade In, or Scrite.
3. For someone who needs the whole project, share the saved `.actone` file. For a board, choose **Export image** in the Command Palette while the Canvas is active.

Use **Export Script…** (<kbd>Ctrl+Shift+P</kbd>) and select **Fade In (.fadein)** or **Scrite (.scrite)** to generate a file for editing in those apps. With a prose document selected, **Export Script…** offers Markdown instead. Desktop Markdown export writes embedded images to a sibling folder and links to those files from the exported text. Keep the folder next to the Markdown file when moving or sharing it. With a Canvas active, press **Ctrl+P** or choose **Export image** in the Command Palette to share the board as a picture.

## Look up the details

Open a topic below when you need it.

### Export options and file formats

<a name="export-overview"></a>

<details>
<summary>Export Overview</summary>

Press <kbd>Ctrl+P</kbd> (or click the Eye button / **Preview** in the Command Palette) to open **PDF Preview** with the **Preview Options** pane on the right. Opening Preview closes any open left sidebar to give your pages more room (you can reopen the sidebar from the Activity Bar at any time). The preview opens in **Fit page** so a whole page is visible, or switch to **Fit width** for larger text. Use the **Grid** icon to browse numbered thumbnails in **Small**, **Medium**, or **Large** sizes and click any thumbnail to jump straight to that page.

Press <kbd>Ctrl+Shift+P</kbd> (or open the Command Palette → "Export Script…") to open the compact **Export Script** window for script interchange files. Screenplays support PDF, Fountain, Final Draft FDX, Fade In, and Scrite exports. Prose documents support PDF and Markdown exports. Export is fast, high-quality, and runs completely offline on your device. For production planning, open **Breakdowns** from the Command Palette and choose **Export CSV** to save any breakdown report as a spreadsheet.

When you omit a file extension in a save or export dialog, ActOne appends the default extension automatically and asks for confirmation before overwriting if a file already exists at that path.

After a successful desktop export, choose **Open file** to open the exported document in its default application, **Show in folder** to reveal it in your file manager, or **Done** to return to writing. These actions appear only after a file has been saved. Canceling the save dialog leaves your export options open.

See also [PDF Export](#export-pdf) · [Fountain Export](#export-fountain) · [FDX (Final Draft) Export](#export-fdx) · [Scrite Export](#export-scrite).

</details>

<a name="export-pdf"></a>

<details>
<summary>Make a PDF</summary>

Export your screenplay or prose document as an industry-standard, professionally formatted PDF directly from **PDF Preview** (<kbd>Ctrl+P</kbd>). Pages render in a continuous, vertically scrollable view beside the **Preview Options** pane on the right. Changes to fonts, layout, element formatting, and watermarks update the preview automatically after a brief pause.

### Preview Controls, Highlighters &amp; Navigation
- **Page View &amp; Grid Overview:** Switch between continuous **Page** view and **Grid Overview** (using the Grid icon) with **Small**, **Medium**, or **Large** thumbnails. Click any thumbnail to jump to that page.
- **Sizing &amp; Zoom:** Defaults to **Fit page**; switch to **Fit width**, or zoom from 50%–200% using <kbd>Ctrl</kbd> + <kbd>Scroll</kbd> without regenerating PDF bytes.
- **Keyboard Navigation:** Use <kbd>Ctrl</kbd> + <kbd>2</kbd> for Fit width, <kbd>Page Down</kbd> / <kbd>Page Up</kbd> to scroll between pages, and <kbd>Home</kbd> / <kbd>End</kbd> to jump to the first or last page.
- **Click-to-Source:** Click a line in the screenplay PDF preview to jump directly to the matching source line in the editor.
- **Preview Highlighters:** Choose from 20 pastel colors (or **More** / **Custom color**) to highlight scene headers, action, all dialogue, or lyrics across both Page and Grid views. Use **Remove Highlighting** to clear a color. Highlights are for preview only and do not appear in the saved PDF.

### Screenplay PDF Options
- **Include Title Page** — Export the title page if defined.
- **Bold Scene Headings** — Make scene headings bold.
- **Scene Numbers** — Off, Left Side Only, or Mirror on Both Sides.
- **Font** — Courier Prime or Courier Prime Sans.
- **Include Sections** — Render section headers.
- **Include Synopsis** — Render synopsis lines.
- **Script Fonts** — Language-specific font selection for international scripts.
- **Element Formatting** — Custom bold/italic/underline toggles per element.
- **Watermarks** — Add header, footer, or center text/image watermarks with custom opacity. Watermark settings are remembered in your document settings when exporting.

### Prose PDF styles
For prose documents, choose **Export Style** in the Export PDF window:
- **Classic — Literata:** Balanced spacing and centered main headings. This is the default.
- **Manuscript — Courier Prime:** Double-spaced body text with plain headings for draft review.
- **Treatment — Source Serif 4:** Left-aligned headings and roomy tables.
- **Modern — Inter:** A wider text area, compact paragraphs, and a large, bold main heading.
- **Literary — EB Garamond:** A narrower text area with relaxed spacing and a traditional book appearance.

Each style includes its own font, heading sizes, and spacing. Each style balances paragraph, heading, image, and table spacing for its purpose. Extra blank lines in the editor do not add extra space. Manuscript uses double-spaced body text, indented continuing paragraphs, and no extra paragraph gaps; tables stay compact. Literary also uses paragraph indents. Images always stay on a single page. Fonts travel with the app and are embedded in the PDF. Selecting a style updates the preview to match the saved PDF. Paper size and watermarks remain available.

The prose page counter uses **Classic**, regardless of the style selected for export. Other styles can produce different page counts; check the export preview. Page jumps go to the source block containing the chosen page. A long paragraph, list, or table that spans several pages can lead multiple page numbers to the same source block.

Paper Size (Letter or A4) is inherited from Settings. PDF includes proper page numbering, dialogue indentation, dual dialogue columns, and smart page breaks with orphan and widow protection.

See also [Export Overview](#export-overview) · [Fountain Export](#export-fountain) · [Theme Manager & Custom Themes](Settings-and-Accessibility#theme-manager).

</details>

<a name="export-fountain"></a>

<details>
<summary>Fountain Export</summary>

Exports a clean .fountain file with all app-specific tags stripped (`[[marker …]]`, `[[color …]]`, `[[storyline …]]`, production breakdown tags such as `[[props: …]]` or `[[cast: …]]`, settings block, etc.).

Scene headings, character names, shots, and transitions are automatically normalized to UPPERCASE during export to ensure standard formatting and compatibility across external screenplay applications, regardless of how they were typed in the script.

Options:
- Include Title Page.
- Include Sections.
- Include Synopsis.

See also [Export Overview](#export-overview) · [ActOne Bundle Format (.actone)](Projects-and-Backup#actone-bundle).

</details>

<a name="export-fdx"></a>

<details>
<summary>Export for Final Draft</summary>

Export your screenplay as Final Draft XML (.fdx) for compatibility with Final Draft, Fade In, and other professional screenwriting applications. Scene colors are preserved using Final Draft's color format. No toggle options — the title page is always included; sections and synopses are stripped.

See also [Export Overview](#export-overview).

</details>

<a name="export-scrite"></a>

<details>
<summary>Export for Scrite (.scrite)</summary>

Export your screenplay as a Scrite archive (`.scrite`) from **Export Script…** (<kbd>Ctrl+Shift+P</kbd>).

ActOne packages your scenes, screenplay elements (scene headings, action, characters, parentheticals, dialogue, shots, and transitions), Act/Episode breaks, and optional title page, section headings (`#`), and synopses (`=`) into a `.scrite` file.

See also [Export Overview](#export-overview) · [Importing Screenplays](Getting-Started#script-import).

</details>

[Back to wiki home](Home)
