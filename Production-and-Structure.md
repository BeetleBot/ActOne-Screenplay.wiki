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

Right-click a scene heading and choose **Highlight Scene** → pick a color or **Clear Highlight**, or type `[[` on a scene heading line to autocomplete any color:

`[[red]]` · `[[orange]]` · `[[yellow]]` · `[[green]]` · `[[blue]]` · `[[purple]]` · `[[pink]]` · `[[#ff0000]]` *(hex)*

```fountain
INT. OFFICE - DAY [[red]]
```

Scene colors tint the heading tag in the editor, number badges in the Outline Navigator (filterable by color), and segments in the Timeline. FDX exports preserve scene colors.

See also [Color Markers & Notes](#notes-markers) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="notes-markers"></a>

<details>
<summary>Color Markers &amp; Notes</summary>

Insert personal bookmarks and revision notes anywhere in your screenplay using double-bracket syntax: `[[marker color: description]]` (or `[[marker: description]]`, which uses `orange` by default).

**Examples for all 11 supported marker colors:**

| Color | Example |
| :--- | :--- |
| `blue` | `[[marker blue: Research police procedure]]` |
| `brown` | `[[marker brown: Check continuity with Scene 4]]` |
| `cyan` | `[[marker cyan: Confirm location name]]` |
| `green` | `[[marker green: Great beat, keep this]]` |
| `magenta` | `[[marker magenta: Alternate dialogue option]]` |
| `orange` *(default)* | `[[marker orange: Add sound effects]]` |
| `pink` | `[[marker pink: Character arc callback]]` |
| `purple` | `[[marker purple: Needs rewrite]]` |
| `red` | `[[marker red: Fix pacing here]]` |
| `yellow` | `[[marker yellow: Trim this monologue]]` |
| `none` | `[[marker none: Uncolored reminder]]` |

Custom hex colors also work: `[[marker #ff6600: Check timing]]`

- **Fast insertion:** Right-click in the editor → **Drop Marker** to pick a color without typing syntax, or type `[[marker ` to trigger inline autocomplete for all colors.
- **Finding markers:** View, search, and filter all markers by text or color in the **Markers** sidebar, jump to them from the Command Palette with `mk.`, or spot colored marker pins directly on the **Timeline**.
- **Clean exports:** Markers are visible in the editor but are stripped from exported screenplays and PDFs.

See also [Markers List](Workspace-and-Navigation#markers-list) · [Production Breakdowns](#production-breakdowns).

</details>

<a name="storylines"></a>

<details>
<summary>Storyline Tags</summary>

Tag scene headings with `[[storyline Label]]` (type `[[` on a heading line to autocomplete `storyline `). Separate multiple threads with commas:

```fountain
EXT. HARBOR - NIGHT [[storyline Plot A, Romance]]
```

Storyline tags appear on scene cards in the Outline Navigator, where you can filter by storyline to isolate narrative threads.

See also [Scene Highlighting (Color Coding)](#scene-highlighting) · [Outline Navigator](Workspace-and-Navigation#outline-navigator).

</details>

<a name="production-breakdowns"></a>

<details>
<summary>Production Breakdowns</summary>

Open the Command Palette (<kbd>Ctrl+K</kbd>) and choose **Open Breakdowns…** while a screenplay is active to open the live Breakdowns window. The window updates automatically as you edit or switch screenplays.

### Built-in Reports

ActOne generates **Scenes**, **Cast**, **Locations**, **Interior / Exterior**, **Time of Day**, and **14 production category reports**:

| Category | Example Tag |
| :--- | :--- |
| **Cast** *(non-speaking)* | `[[cast: Arun, Nithila]]` |
| **Props** | `[[props: Car, Car key, Gun]]` |
| **Costumes** | `[[costumes: Police uniform, Wedding saree]]` |
| **Hair & Makeup** | `[[hair & makeup: Grey wig, Bruised cheek]]` |
| **Extras** | `[[extras: 100 police, 20 common people, 10 dogs]]` |
| **Vehicles** | `[[vehicles: Police jeep, City bus]]` |
| **Animals** | `[[animals: Temple elephant, Stray dog]]` |
| **Stunts** | `[[stunts: Stair fall, Motorcycle skid]]` |
| **Set Design** | `[[set design: Police station signboard, Reception counter]]` |
| **Camera** | `[[camera: Handheld rig, Macro lens]]` |
| **VFX** | `[[vfx: Crowd extension, Wire removal]]` |
| **Special Effects** | `[[special effects: Breakaway glass, Rain rig]]` |
| **Sound** | `[[sound: Temple bell, Distant traffic]]` |
| **Music** | `[[music: Wedding band, Radio song]]` |
| **Other** | `[[other: Tamil sign language interpreter, Choreography rehearsal]]` |

Shorthand keys: `[[prop: ...]]`, `[[costume: ...]]`, `[[makeup: ...]]`, `[[vehicle: ...]]`, `[[animal: ...]]`, `[[stunt: ...]]`, `[[setdesign: ...]]`, `[[sfx: ...]]`.

### How Tagging Works

- **Where to place tags:** Place tags on a scene heading or on any line inside a scene (either on their own line or inline at the end of action/dialogue):
  ```fountain
  INT. POLICE STATION - NIGHT [[set design: Police station signboard]]

  INSPECTOR ARUN inspects the desk. [[props: Car key, Case file]]
  ```
- **Comma-separated items:** List multiple items in one tag with commas (`[[props: Car, Car key, Gun]]`).
- **Autocomplete:** Type `[[` on any body line in the editor to autocomplete `cast` and all 14 production categories.
- **Automatic Cast:** Speaking characters are added to **Cast** automatically (with extensions like `(V.O.)` stripped). Use `[[cast: ...]]` to add non-speaking characters present in the scene.
- **Relative Time of Day:** Cues such as `CONTINUOUS`, `CONTINUOUS ACTION`, `SAME`, `SAME TIME`, `LATER`, `MOMENT LATER`, `A MOMENT LATER`, `MOMENTS LATER`, `SECONDS LATER`, `MINUTES LATER`, `SHORTLY AFTER`, `SHORTLY LATER`, and `IMMEDIATELY AFTER` resolve to the most recent explicit time of day (for example, `INT. CAFE - DAY` followed by `EXT. STREET - CONTINUOUS` groups both under `DAY`). Headings without a time or unresolved relative cues are listed as **Unspecified**.
- **Clean exports & CSV:** Breakdown tags remain in your `.actone` project source, are ignored during pagination, and are stripped from exported screenplays. Click **Export CSV** in the Breakdowns window to save any report as `<scriptname>_<breakdownname>.csv`. Always review generated breakdowns against your screenplay for production accuracy.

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
