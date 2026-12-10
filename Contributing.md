# Contributing and desktop architecture

ActOne desktop runs a React and TypeScript interface inside Tauri. CodeMirror handles text editing, Material UI provides interface components, and Rust handles native file operations and PDF rendering. The Windows and Linux packages use different system webviews, so verify changes involving native dialogs, filesystem permissions, fonts, and scaling on the affected platform.

## Build and verify

Install Node.js, Rust, Cargo, and the Tauri build prerequisites for your platform. From the desktop repository root, run:

```sh
npm ci
npm run tauri dev
```

Use `npm run dev` for frontend-only iteration. Use the desktop command when testing Tauri events, file permissions, native windows, or the system browser opener.

```sh
npm run typecheck
npm run lint
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
```

## Trace a desktop feature

| Area | Source entry points |
| --- | --- |
| App startup and native windows | `src/main.tsx` selects the frontend for secondary windows. `src/App.tsx` coordinates the main workspace. `src/hooks/useModalWindows.ts` opens native secondary windows. |
| Screenplay and prose editing | `src/components/ScriptEditor.tsx`, `src/components/ProseEditor.tsx`, and `src/editor/` contain the editor integration. Screenplay parsing starts in `src/parser/FountainParser.ts`. |
| Derived document data | `src/document/documentDataStore.ts` coordinates document-derived results. `src/document/` also contains line facts, search results, and statistics. |
| Import, save, and backup | `src/context/FileContext.tsx` coordinates project actions in the UI. `src-tauri/src/file_formats.rs` handles native imports. `src-tauri/src/actone.rs` packs and unpacks projects. `src-tauri/src/snapshots.rs` manages the snapshot files and index. |
| Preview and export | `src/components/ExportPdfWindow.tsx` and `src/components/ExportScriptWindow.tsx` expose the export settings. `src-tauri/src/pdf/` contains the native screenplay and prose rendering paths. |
| AI chat and translation | `src/hooks/useAIChat.ts` and `src/lib/aiTools.ts` connect the writing workspace to UrAI. Native provider, chat, and job handling live in `src-tauri/src/urai/`. |
| Keyboard commands and Wiki | `src/constants/shortcuts.ts` defines the Quick Guide reference. `src/hooks/useKeyboardShortcuts.ts` dispatches global shortcuts. `src/utils/openWiki.ts` opens GitHub in the system browser. |

When changing a writer-facing feature, confirm the UI labels and default behavior in the implementation, then update the relevant wiki chapter and its examples. Keep contributor-facing architecture and API details in the desktop repository. [Developer documentation](https://github.com/BeetleBot/ActOne-Screenplay/blob/main/docs/index.md)

[Back to wiki home](Home)
