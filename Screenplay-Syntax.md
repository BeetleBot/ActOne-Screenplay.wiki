# Type a scene

ActOne formats your screenplay as you type. Start with a scene heading, a line of action, and someone speaking.

1. Type `INT. KITCHEN - NIGHT`, then leave a blank line.
2. Type an action line such as `The kettle clicks off.` Leave another blank line.
3. Type the speaker's name in capitals, then put the dialogue directly underneath it. Try the full scene in [your first project](First-Project).

## Look up the details

Open a topic below when you need it.

### The basics

<a name="scene-headings"></a>

<details>
<summary>Scene headings</summary>

Scene headings indicate time and location changes. Start a line with `INT`, `EXT`, `INT/EXT`, `EXT/INT`, `I/E`, or `E/I` followed by a location and time of day separated by a dash.

Example: `INT. WRITING STUDIO - DAY`

To force any line to be a scene heading, begin it with a period: `.SECRET HIDEOUT`

The parser extracts the shooting location (e.g., "WRITING STUDIO") and time of day automatically. Scene numbers can be added with `#1#` syntax at the end of the heading. Use the Command Palette to auto-renumber or clear scene numbers.

See also [Character Names](#character-names) · [Action & Scene Descriptions](#action) · [Sections & Hierarchy](#sections) · [Scene Numbers](Writing-and-Editing#scene-numbers).

</details>

<a name="character-names"></a>

<details>
<summary>Name the speaker</summary>

Introduce a character by typing their name in ALL CAPS on a line preceded by a blank line. Names with lowercase letters can be forced with the `@` prefix: `@McQueen`

Character names with parenthetical extensions like `JOHN (V.O.)` are supported — 29 built-in extensions including `(V.O.)`, `(O.S.)`, `(O.C.)`, `(CONT'D)`, `(PHONE)`, `(NARRATOR)`, and more.

ActOne automatically recognizes character lines and formats the following text as dialogue. Character names are tracked in the **X-Ray Analysis** window (Status Bar bar-chart icon or Command Palette) with dialogue line counts, gender assignments, and connection data. See `xray-character-data`.

See also [Dialogue](#dialogue) · [Parentheticals (Wrylies)](#parentheticals) · [Character Data](Workspace-and-Navigation#xray-character-data) · [Autocomplete & Ghost Text](Writing-and-Editing#autocomplete).

</details>

<a name="dialogue"></a>

<details>
<summary>Dialogue</summary>

Place dialogue text directly underneath a character name line, with no blank lines between them. Dialogue automatically gets the correct screenplay indentation (roughly 2 inches from the left margin). Lines following a parenthetical also render as dialogue.

See also [Character Names](#character-names) · [Parentheticals (Wrylies)](#parentheticals) · [Dual Dialogue](#dual-dialogue).

</details>

<a name="parentheticals"></a>

<details>
<summary>Add a delivery direction</summary>

Add actor directions by wrapping text in parentheses on a line between the character name and dialogue: `(whispering)`

Pressing `(` on a blank line after a character name automatically creates a parenthetical line (removes the blank line). If Auto-Match Parentheses is enabled, typing `(` inserts `()` and places the cursor between them.

See also [Character Names](#character-names) · [Dialogue](#dialogue).

</details>

<a name="action"></a>

<details>
<summary>Action &amp; Scene Descriptions</summary>

Write action in standard mixed-case paragraphs. Any line that doesn't trigger another Fountain rule is treated as action. Force a line as action by starting it with `!`: `!He exits through the window.`

See also [Scene Headings / Sluglines](#scene-headings) · [Transitions](#transitions).

</details>

### Special elements and layout

<a name="transitions"></a>

<details>
<summary>Transitions</summary>

Write transitions like `CUT TO:` or `FADE OUT.` in ALL CAPS ending with `TO:`. Force a transition on any line by starting with `>`: `> FADE IN:`

Transitions render right-aligned in PDF exports.

See also [Action & Scene Descriptions](#action).

</details>

<a name="centered-lyrics"></a>

<details>
<summary>Center text or write lyrics</summary>

Center text by wrapping it in `>` and `<`: `> THE END <`. Start a line with `~` for lyrics (rendered in italics): `~ Sing a song`

See also [Action & Scene Descriptions](#action).

</details>

<a name="shot-lines"></a>

<details>
<summary>Shot Lines (Camera Directions)</summary>

Force a line as a camera direction by starting it with `!!`: `!!CLOSE UP ON THE LETTER`. Shot lines render in bold uppercase in exports.

See also [Action & Scene Descriptions](#action) · [Transitions](#transitions).

</details>

<a name="page-breaks"></a>

<details>
<summary>Page Breaks</summary>

Force a page break in PDF exports by typing exactly `===` on a line by itself. The editor shows a visual page break indicator. Explicit page breaks take priority over automatic page layout.

Screenplay PDF exports keep scene headings, shots, and included section headings with the text that follows. Character names and parentheticals stay with their spoken dialogue. Action and dialogue splits leave at least two text lines on each page; a complete one-line paragraph or speech can still fit normally. Split dialogue uses (MORE) and repeats the character name with (CONT'D) on the next page. Complete sentence endings are preferred; an oversized speech can split at a line boundary to keep export moving.

Dual dialogue stays together when it fits on a fresh page. Blocks longer than a page continue in their own columns. Closing transitions stay with preceding content, and some pages may end early to preserve these groups. The desktop editor's page count and page jumps use these screenplay page-break rules too. Check the export preview when changing fonts, paper size, or export-only options.

See also [PDF Export](Exporting-and-Sharing#export-pdf).

</details>

<a name="dual-dialogue"></a>

<details>
<summary>Dual Dialogue</summary>

Create side-by-side dialogue by appending `^` (carat) to the second character's name: `BOB ^`. Both characters' dialogue renders in parallel columns in PDF exports. The pair moves to the next page together when it fits there. Longer pairs continue across pages with character names and continuation markers.

See also [Dialogue](#dialogue) · [Character Names](#character-names).

</details>

### Planning notes and emphasis

<a name="synopsis"></a>

<details>
<summary>Synopsis Outline Notes</summary>

Add outline summaries by starting a line with `=`: `= Introduce the villain`. Synopsis lines appear in the Outline Navigator and are invisible in exported PDFs (unless toggled on in export settings).

See also [Sections & Hierarchy](#sections) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="sections"></a>

<details>
<summary>Sections &amp; Hierarchy</summary>

Organize your script with Fountain section headers. Use `#` for major blocks (e.g., `# Act I`), `##` for sub-sequences, and additional hashes for deeper nesting.

### Collapsing in the Editor
Click the chevron icon beside any Section (`# Act I`), Sub-section (`## Sequence 1`), or Scene heading to collapse and expand its contents directly in the script editor. Collapsing an Act hides its sequences and scenes, collapsing a sequence hides its child scenes, and collapsing a scene hides its action and dialogue. When collapsed, an inline badge displays the hidden line count. Click the badge to expand again. Expanding an Act keeps any sequences you previously collapsed closed. Folding controls sit to the left of scene numbers so your scene headings stay aligned.

### Structure Lines & Outdents
Toggle **Show / Hide Structure Lines** in the Command Palette (<kbd>Ctrl+K</kbd>) to reveal colored vertical scope rails running down the left margin. Hover over a rail to see its act or sequence name, or its scene number and heading. The pointer changes and that rail becomes slightly wider while hovered. Click a rail to jump to the first line of its act, sequence, or scene and place the writing cursor there. Acts and sequences hang into the left margin while all scene headings, action, and dialogue remain strictly aligned to standard screenplay margins. When Structure Lines are hidden, all sections, sequences, and scenes align evenly on the same line as normal.

See also [Synopsis Outline Notes](#synopsis) · [Outline Navigator](Workspace-and-Navigation#outline-navigator) · [Structure Templates](Production-and-Structure#structure-templates).

</details>

<a name="inline-formatting"></a>

<details>
<summary>Inline Text Formatting</summary>

Select text and use <kbd>Ctrl+B</kbd> for bold (`**text**`), <kbd>Ctrl+I</kbd> for italic (`*text*`), <kbd>Ctrl+U</kbd> for underline (`_text_`). Press the same shortcut again to remove formatting. Also accessible via right-click → Format.

See also [Transform Case](Writing-and-Editing#transform-case).

</details>

<a name="boneyard-comments"></a>

<details>
<summary>Boneyard Comments</summary>

Wrap text in `/*` and `*/` to create boneyard comments — sections that are completely ignored by the parser and invisible in exports. Useful for hiding alternate lines or notes.

See also [Color Markers & Notes](Production-and-Structure#notes-markers) · [Production Breakdowns](Production-and-Structure#production-breakdowns).

</details>

[Back to wiki home](Home)
