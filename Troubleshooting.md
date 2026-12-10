# Troubleshooting

| Symptom | What to check |
| --- | --- |
| A new project has disappeared from the recent files list | Save the project once with **Ctrl+S** to give it a file path. Reopen that file from disk. If you moved a project outside ActOne, use **Open Project** and select its new location. |
| A Flatpak project opens but saving or snapshots fail | Open the project again and choose its containing folder if ActOne asks for access. The project folder must also be writable. See [opening projects](Getting-Started#open-file). |
| A PDF import has mixed-up dialogue, headings, or line breaks | Compare the converted text with the original PDF. Where possible, import the original Fountain, FDX, or Fade In file. Check blank lines, character cues, and page headers before working on the converted copy. |
| A line is styled as the wrong screenplay element | Check surrounding blank lines and the line prefix. Use `@` to force a character cue or `!` to force action. See [screenplay syntax](Screenplay-Syntax). |
| The Outline shows an unexpected scene number | Check for a printed Fountain number such as `#12A#` at the end of the heading. Use scene-numbering commands only if you intend to change printed numbers in the draft. |
| The PDF has a different page count than prose in the editor | The editor counts prose pages in the **Classic** layout. Other export styles use different typography and spacing. Check the final count in the PDF preview. |
| Pictures are missing from shared Markdown | Copy the image folder created by the desktop export along with the Markdown file and keep their relative locations. PDF offers a single-file reading copy. |
| A project has changed and you need an earlier draft | Open **Snapshots** and use **Open as File** on the version you want to inspect. Save the recovered copy under a different name if you want to keep it. |
| Spellcheck is missing or uses the wrong language | Open **Settings → Spellcheck**, enable it, and install or select the dictionary you need. |
| UrAI cannot load models or complete a reply | Check the configured endpoint, the selected model, and the API key if required. For Ollama, verify that the service is running and the model is installed. With a remote provider, check network access and account limits. |
| The Wiki button does not open the manual | Check that a default browser is set and that GitHub is reachable. The in-app Quick Guide still opens with **F1**. |

For a reproducible bug, include your operating system, desktop app version, the steps you took, and what you expected. If the issue depends on a project, share a small sample that reproduces it and review any diagnostics or attachments for private content. You can start from **Report a Bug** in the Command Palette. [Desktop issues](https://github.com/BeetleBot/ActOne-Screenplay/issues) · [ActOne support](https://iyal.ink/actone/support/)

[Back to wiki home](Home)
