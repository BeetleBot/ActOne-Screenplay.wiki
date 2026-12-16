# Choose what to send

Open the document you want to send before exporting. You can keep editing your saved project after you share a copy.

1. For someone who will read your draft, press **Ctrl+P** to open PDF export. Check the preview, then save the PDF.
2. For someone who will edit the screenplay in another app, press **Ctrl+Shift+P** and choose Fountain, Final Draft, or Fade In.
3. For someone who needs the whole project, share the saved `.actone` file. For a board, choose **Export image** in the Command Palette while the Canvas is active.

Use **Export Script…** and select **Fade In (.fadein)** to generate a file for editing in Fade In. With a prose document selected, **Export Script…** offers Markdown instead. Desktop Markdown export writes embedded images to a sibling folder and links to those files from the exported text. Keep the folder next to the Markdown file when moving or sharing it. With a Canvas active, press **Ctrl+P** or choose **Export image** in the Command Palette to share the board as a picture.

## Look up the details

Open a topic below when you need it.

### Export options and file formats

<a name="export-overview"></a>

<details>
<summary>Export Overview</summary>

Press <kbd>Ctrl+P</kbd> to open the separate **Export PDF** window with live preview. The preview opens in **Fit page** so a whole page is visible. Choose **Fit width** for larger text, or use the zoom controls. Pages appear as separate sheets with space between them. Scroll to read more pages. Settings scroll separately, with export buttons always visible. Press <kbd>Ctrl+Shift+P</kbd> (or open the Command Palette → "Export Script…") to open the compact **Export Script** window for script interchange files. Screenplays support PDF, Fountain, Final Draft FDX, and Fade In exports. Prose documents support PDF and Markdown exports. Export is fast, high-quality, and runs completely offline on your device. For production planning, open **Breakdowns** from the Command Palette and choose **Export CSV** to save any breakdown report as a spreadsheet.

When you omit a file extension in a save or export dialog, ActOne appends the default extension automatically and asks for confirmation before overwriting if a file already exists at that path.

After a successful desktop export, choose **Open file** to open the exported document in its default application, **Show in folder** to reveal it in your file manager, or **Done** to return to writing. These actions appear only after a file has been saved. Canceling the save dialog leaves your export options open.

See also [PDF Export](#export-pdf) · [Fountain Export](#export-fountain) · [FDX (Final Draft) Export](#export-fdx).

</details>

<a name="export-pdf"></a>

<details>
<summary>Make a PDF</summary>

Export your screenplay as an industry-standard, professionally formatted PDF. Export opens in its own native window on Windows and Linux, starting maximized and supporting resizing. The editor remains available while you export. The right 60% shows a scrollable preview of the final PDF. Changes to fonts, layout, element formatting, and watermarks update the preview automatically after a brief pause. Recent settings are cached to make switching back faster. Use the preview’s zoom buttons (50–200%) to inspect pages, or **Fit width** to reset. Zoom does not regenerate the PDF. Preview is available in the desktop app for screenplays and prose. Options:

- **Include Title Page** — Export the title page if defined.
- **Bold Scene Headings** — Make scene headings bold.
- **Scene Numbers** — Off, Left Side Only, or Mirror on Both Sides.
- **Font** — Courier Prime or Courier Prime Sans.
- **Include Sections** — Render section headers.
- **Include Synopsis** — Render synopsis lines.
- **Script Fonts** — Language-specific font selection for international scripts.
- **Element Formatting** — Custom bold/italic/underline toggles per element.
- **Watermarks** — Add header, footer, or center text/image watermarks with custom opacity.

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

[Back to wiki home](Home)
