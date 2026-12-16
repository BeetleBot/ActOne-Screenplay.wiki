# Make a small revision

Start with the edit you need. The other tools are here when you're ready for them.

1. Press **Ctrl+F** and type a word or phrase from your scene. Use the result controls to move through matches.
2. If you use **Replace All**, check your matches first. For a smaller edit, select the text in the editor and change it directly.
3. Press **Ctrl+S** when you're happy with the changes. Use [keyboard shortcuts](Keyboard-Shortcuts) to look up a command you use often.

## Look up the details

Open a topic below when you need it.

### Help while you type

<a name="tab-cycle"></a>

<details>
<summary>Tab-to-Cycle Line Prefixes</summary>

Press <kbd>Tab</kbd> at the start of a line to cycle through Fountain prefixes: `@` (forced character) → `.` (forced heading) → `>` (forced transition) → back to normal. Each press advances to the next in the cycle. On lines with existing text, the prefix is prepended; on empty lines, the prefix is set directly.

See also [Character Names](Screenplay-Syntax#character-names) · [Scene Headings / Sluglines](Screenplay-Syntax#scene-headings) · [Transitions](Screenplay-Syntax#transitions).

</details>

<a name="smart-newline"></a>

<details>
<summary>Smart Newline Handling</summary>

When you press <kbd>Enter</kbd> after a scene heading, character name, parenthetical, dialogue, transition, or shot line, ActOne automatically inserts the correct blank line spacing required by Fountain syntax. No need to manually add blank lines.

Additionally, pressing `(` on a blank line after a character name automatically converts it into a parenthetical line for you.

See also [Tab-to-Cycle Line Prefixes](#tab-cycle) · [Auto-Match Parentheses](#auto-parentheses).

</details>

<a name="autocomplete"></a>

<details>
<summary>Autocomplete &amp; Ghost Text</summary>

ActOne provides inline ghost text suggestions as you type:

- On **character lines**: suggests character names from previously used characters, with smart contextual prioritization for alternating speakers and recent speakers in the current scene.
- On **heading lines**: suggests location names from previously used scene headings.
- On **character lines with `(`**: suggests 29 character extensions like `(V.O.)`, `(O.S.)`, `(CONT'D)`, `(NARRATOR)`, etc.
- On **action lines**: suggests character names if the text is ALL-CAPS.
- Inside **`[[` notes**: on **scene headings**, suggests scene colors and `storyline `; on **other lines**, suggests `marker ` (followed by marker colors) and production breakdown categories (`cast`, `props`, `costumes`, `hair & makeup`, `extras`, `vehicles`, `animals`, `stunts`, `set design`, `camera`, `vfx`, `special effects`, `sound`, `music`, `other`).

Press <kbd>Tab</kbd> to accept the ghost suggestion, or <kbd>ArrowDown</kbd> to open the full autocomplete dropdown. Toggle in Settings → Editor → Character/Scene Autocomplete.

See also [Smart Quotes](#smart-quotes) · [Smart Newline Handling](#smart-newline) · [Character Names](Screenplay-Syntax#character-names).

</details>

<a name="smart-quotes"></a>

<details>
<summary>Smart Quotes</summary>

Straight quotation marks (`"` and `'`) are automatically converted to smart curly quotes (`"` and `"`) as you type based on the preceding character (open vs. close detection). Toggle in Settings → Editor → Smart Quotes.

See also [Autocomplete & Ghost Text](#autocomplete) · [Auto-Match Parentheses](#auto-parentheses).

</details>

<a name="auto-parentheses"></a>

<details>
<summary>Auto-Match Parentheses</summary>

When enabled, typing `(` inserts `()` and places the cursor between them. If the next character is already `)`, it jumps over it instead. Toggle in Settings → Editor → Auto-Match Parentheses.

See also [Smart Quotes](#smart-quotes) · [Parentheticals (Wrylies)](Screenplay-Syntax#parentheticals).

</details>

### Change how the draft looks

<a name="typewriter-mode"></a>

<details>
<summary>Typewriter Mode</summary>

Line numbers appear at the left edge of the editor. Toggle them in Settings > Editor > Line Numbers or search Show Line Numbers / Hide Line Numbers in the command palette. The current cursor line has a highlighted, bold line number. They count text lines, not scenes, and are not exported.

Keeps your active editing line vertically centered on screen. As you type, the page scrolls smoothly around your active line so your gaze stays comfortably in the center of the display. Toggle via Quick Settings in the Activity Bar, the Command Palette, or Settings → Editor.

See also [Hide Fountain Markup](#hide-syntax) · [Editor Zoom](#editor-zoom) · [Focus Mode (Line Focus)](#focus-mode).

</details>

<a name="hide-syntax"></a>

<details>
<summary>Hide Fountain Markup</summary>

Toggle "Hide Fountain Markup" via Command Palette or Quick Settings to hide syntax prefixes (`.`, `@`, `!`, `>`, `~`, `#`, `=`, `^`, `!!`, `[[…]]`) from view on non-active lines. The active (cursor) line always shows prefixes so you can edit. Gives a clean manuscript-like reading experience.

See also [Typewriter Mode](#typewriter-mode) · [Zen Mode (Distraction-Free)](Workspace-and-Navigation#zen-mode) · [Focus Mode (Line Focus)](#focus-mode).

</details>

<a name="focus-mode"></a>

<details>
<summary>Focus Mode (Line Focus)</summary>

Toggle Focus Mode via Settings or Command Palette to fade out all lines except the one your cursor is on. The active line stays fully visible while every other line is dimmed. Helps you concentrate on one line at a time. Combine with Typewriter Mode and Hide Syntax for a truly distraction-free experience.

See also [Hide Fountain Markup](#hide-syntax) · [Typewriter Mode](#typewriter-mode) · [Zen Mode (Distraction-Free)](Workspace-and-Navigation#zen-mode).

</details>

<a name="fix-formatting"></a>

<details>
<summary>Fix Formatting</summary>

Run **Fix Formatting** via the Command Palette (<kbd>Ctrl+K</kbd>) to instantly clean and reformat your screenplay according to industry standard layout rules.

**What Fix Formatting does:**
- **Compact Dialogue**: Removes extraneous blank lines between Character, Parenthetical, and Dialogue blocks.
- **Element Separation**: Ensures exactly 1 blank line between distinct elements (e.g. Scene Headings, Action, Dialogue) and collapses 2+ consecutive blank lines down to 1.
- **Paragraph Preservation**: Retains multi-line action and lyric paragraphs without forcing them into a single line.
- **Syntax Prefix & Note Trimming**: Trims whitespace after forced syntax symbols (`.`, `#`, `=`, `@`, `!`, `~`) and inside inline note brackets `[[ ]]`.
- **Title Page Cleaning**: Normalizes extra empty lines in title page metadata header block.

Upon execution, a summary modal opens displaying the total number of lines removed, dialogue spaces collapsed, syntax prefixes trimmed, and note spaces cleaned.

See also [Inline Text Formatting](Screenplay-Syntax#inline-formatting) · [Search & Replace](#search-replace).

</details>

### Edit and find text

<a name="editor-zoom"></a>

<details>
<summary>Editor Zoom</summary>

Zoom the editor text from **50% to 400%** using <kbd>Ctrl+=</kbd> (zoom in), <kbd>Ctrl+-</kbd> (zoom out), and <kbd>Ctrl+0</kbd> (reset to 120%). The default is 120%, and the step size is 10%. Also adjustable via Quick Settings slider or Settings → Editor → Editor Zoom. Your preferred zoom level is saved automatically.

See also [Typewriter Mode](#typewriter-mode) · [Interface Scaling & Display DPI](Settings-and-Accessibility#interface-scale).

</details>

<a name="transform-case"></a>

<details>
<summary>Transform Case</summary>

Right-click a selection and choose Transform Case to convert between UPPERCASE, Title Case, or lowercase. Useful for normalizing character names and scene headings.

- **UPPERCASE**: Converts all selected text to capital letters.
- **Title Case**: Capitalizes the first letter of each word.
- **lowercase**: Converts all selected text to lowercase.

See also [Inline Text Formatting](Screenplay-Syntax#inline-formatting).

</details>

<a name="look-up"></a>

<details>
<summary>Look Up Word</summary>

Right-click any selected word and choose "Look Up" to search it on Google in your default browser. Convenient for quickly researching terms, historical context, or locations without breaking your writing flow.

See also [Editor Context Menu](Workspace-and-Navigation#context-menu).

</details>

<a name="search-replace"></a>

<details>
<summary>Search &amp; Replace</summary>

Press <kbd>Ctrl+F</kbd> to open the Find & Replace pane on the right side of the editor. Features:

- **Find input** — auto-populates from selected text when opened
- **Toggles**: **Match Case** (`Aa`) for case-sensitive search, **Whole Word** (`\b`) to match complete words, and **Regex** (`.*`) to treat search as a regular expression.
- **Match counter** — displays `currentMatch/totalMatches` with previous and next navigation arrows
- **Results list** — displays matching occurrences with scene numbers, scene context, and line previews with highlighted hits. Click any result to jump to it in the editor, or use the checkbox on each row for selective replacement.
- **Close** — `×` button in the pane header or <kbd>Esc</kbd>
- **Enter** — jump to next match; <kbd>Shift+Enter</kbd> — jump to previous match

Matches are highlighted inline as you scroll. The full results list updates in the background; **Updating results...** appears while it catches up with edits.

**Replace** (collapsible section):

- **Replace input** — text field for replacement string
- **Preserve Case** (`AB`) toggle — intelligently adapts replacement case (ALL CAPS → ALL CAPS, Capitalized → Capitalized, lowercase → lowercase)
- **Replace** — replaces the currently selected match and moves to next
- **Replace Selected** — replaces only the specific matches selected via checkbox
- **Replace All** — replaces all matches with confirmation before proceeding. If the document or search changes while confirmation is open, review the refreshed results and choose Replace All again.

The pane width is adjustable — drag the left edge to resize. Press <kbd>Ctrl+F</kbd> again or click the close button to dismiss.

See also [Look Up Word](#look-up).

</details>

### Number scenes or lines

<a name="scene-numbers"></a>

<details>
<summary>Scene Numbers</summary>

The Command Palette provides two scene number commands:

- **Renumber Scene Headings** — Appends sequential `#1#`, `#2#`, etc. to every scene heading (removes existing numbers first). Prompts for confirmation.
- **Clear Scene Numbers** — Removes all `#...#` markers from scene headings. Prompts for confirmation.

Scene numbers display in the editor margins and as badges in the Outline Navigator. PDF export can include them on the left side or mirrored on both sides. Scene number markers such as `#1#` are rendered as numbers, including when a scene color tag follows or action starts on the next line.

See also [Scene Headings / Sluglines](Screenplay-Syntax#scene-headings) · [PDF Export](Exporting-and-Sharing#export-pdf).

</details>

<a name="editor-line-numbers"></a>

<details>
<summary>Editor line numbers</summary>

Enable **Line Numbers** in **Settings → Editor**, or search for **Show Line Numbers** in the Command Palette. These numbers refer to lines in the editor. For identifiers printed beside screenplay scene headings in a PDF, use [Scene Numbers](#scene-numbers) and the [PDF export options](Exporting-and-Sharing#export-pdf).

</details>

[Back to wiki home](Home)
