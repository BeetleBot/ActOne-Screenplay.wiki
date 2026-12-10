# UrAI

UrAI is optional. Choose a provider before starting a conversation or translation. If your endpoint is remote, the provider receives the content required for the request. Check its data policy before sending a private draft.

- [UrAI AI Feature Overview](#urai-overview)
- [Configuring UrAI (AI Providers)](#urai-configure)
- [Using UrAI Chat](#urai-chat)
- [Whole Document Translation](#urai-translate)
- [Quick AI Model Switcher](#urai-quick-model-switcher)

<a name="urai-overview"></a>

## UrAI AI Feature Overview

**UrAI** is ActOne's integrated AI feature suite. The right sidebar companion, **UrAI**, provides an intelligent conversational assistant for discussing, exploring, and analyzing your screenplay.

**How to open UrAI:**
- Press `Alt+M`.
- Open Command Palette (`Ctrl+K`) → select **"Show UrAI"** (visible when UrAI is configured).
- The UrAI panel opens on the right side of your workspace.

**Key features:**
- **Conversation**: Brainstorm story ideas, character arcs, scene flow, and dialogue. Ask about a scene or request a read of the whole screenplay.
- **Look up & Synonyms**: Right-click words in the editor to look up definitions and synonyms in UrAI.
- **Per-script history** keeps conversations in ActOne’s local app data on this computer.
- **Real-time streaming**: Watch responses generate smoothly in real time.

See also [Configuring UrAI (AI Providers)](#urai-configure) · [Using UrAI Chat](#urai-chat).

<a name="urai-configure"></a>

## Configuring UrAI (AI Providers)

Before using UrAI, you can configure an AI provider in **Settings** (`Ctrl+,`) → **UrAI** tab.

**Supported Providers:**

**1. OpenAI-compatible API** — Use any compatible chat-completion endpoint (OpenAI, OpenRouter, Groq, DeepSeek, LocalAI, vLLM).
  - **Provider**: Select "OpenAI API".
  - **Configure Providers**: Click "Configure Providers" to manage multiple API endpoints.
    - Click **"Add API"** to add endpoints with custom Name, Endpoint URL, API Key, and Model name.
    - Select your preferred active API.

**2. Ollama (Local)** — Run local models entirely on your device.
  - **Provider**: Select "Ollama (Local)".
  - **Ollama URL**: Defaults to `http://localhost:11434`.
  - **Model**: Select from models detected on your local Ollama server.

**Privacy & Workspace Integration:**
- When UrAI is disabled ("None"), all UrAI indicators and buttons remain completely hidden from your interface.

See also [UrAI AI Feature Overview](#urai-overview) · [Settings Overview](Settings-and-Accessibility#settings-overview).

<a name="urai-chat"></a>

## Using UrAI Chat

Use UrAI to brainstorm and discuss your writing. Set up your provider in Settings → UrAI.

- Enter a message and select **Send**. Use **Stop** to interrupt a reply or **Retry** when a request fails.
- Use **New chat** to start another conversation and **History** to return to a conversation for the active script.
- To remove a conversation, open **History**, select the trash button next to its name, and confirm **Delete chat**.
- Use the model dropdown below the message box to switch between available Ollama models and providers configured in Settings. Replies display Markdown formatting such as headings, lists, bold, and italics.
- Ask **“Read the 16th scene”** to show the printed scene 16, including unsaved edits. Select a scene button in the reply to jump to its heading.
- Ask **“Read my whole screenplay”** to index the draft in parts. UrAI shows its progress and displays the saved overview when it finishes. You can stop and repeat the request to reuse completed scenes. Follow-up questions use the overview and retrieve specific scenes as needed.
- Ask UrAI to find a line of dialogue or check where a character appears. You can also ask questions such as **“Which scene spans the most pages?”** or **“Who has the longest speech?”**.
- UrAI asks for access before reading your screenplay. Your configured provider receives the messages and screenplay material needed for the request.
- Conversation history is stored locally by document. Sharing the project bundle does not share this history.

See also [UrAI AI Feature Overview](#urai-overview) · [Configuring UrAI (AI Providers)](#urai-configure).

<a name="urai-translate"></a>

## Whole Document Translation

ActOne allows you to translate an entire screenplay or prose document to any supported language without disrupting your writing workflow.

### Translate a copy
1. Right-click or use the document menu → select **Translate Whole Document**.
2. Configure your options in the modal:
   - **Target Language:** Choose from 18 supported languages including English, Spanish, French, German, Italian, Portuguese, Hindi, Tamil, Telugu, Kannada, Malayalam, Japanese, Chinese, Korean, Arabic (RTL), Russian, Turkish, and Thai.
   - **Elements & Tone:** Choose which screenplay elements to translate (Dialogue, Action, Scene Headings, Parentheticals, Transitions) and pick custom phrasing tones (Natural/Conversational, Literal, or Casual).
   - **Custom Instructions:** Provide optional per-document translation guidance (e.g., dialect registers, character idioms, cultural context).
   - **Character Names:** Option to keep character names unchanged to prevent proper noun mistranslation.
   - **AI Model:** Select your preferred local (Ollama) or remote API model.
3. ActOne duplicates your document into a target script (e.g., `MyScript-Tamil`) and runs a pre-flight connection check before starting.
**Start translation:** Choose your language, model and preferences, then select Start Translation. Use custom instructions for preferred names, recurring terms or speech traits. Your instructions are saved for resume and retry.

4. **Scene-by-Scene Engine:** ActOne processes small batches within each scene. Completed batches are saved so interrupted work can resume. Failed elements retain their original text and can be retried.
5. The progress window displays the active scene heading, part count for long scenes, real-time status (including provider rate-limit wait countdowns), percentage bar, time remaining estimates, and a live streaming preview.
6. Click **"Run in Background"** to dismiss the progress window anytime and keep writing in other scripts.
7. If any scenes fail after automatic retries, the completion screen gives you a **Resume / Retry Remaining Text** button to re-run them with one click.
8. Once complete, click **"Open Translated Script"** to view your translated screenplay.

See also [UrAI AI Feature Overview](#urai-overview) · [Configuring UrAI (AI Providers)](#urai-configure).

<a name="urai-quick-model-switcher"></a>

## Quick AI Model Switcher

You can instantly switch active AI models without navigating through the full Settings window.

### Switch models from the keyboard
1. Press <kbd>Alt+Shift+M</kbd> or open the Command Palette (<kbd>Ctrl+K</kbd>) and choose **"Switch AI Model"**.
2. A streamlined, fast model chooser popup appears showing:
   - All configured OpenAI-compatible custom API models.
   - Locally detected Ollama models.
   - Quick options to **Disable AI** or open **Configure Models** in Settings.
3. Use your keyboard arrow keys (<kbd>↑</kbd> / <kbd>↓</kbd>), <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>PageUp</kbd>, or <kbd>PageDown</kbd> to navigate, and press <kbd>Enter</kbd> to select your desired model immediately.
4. When closed with <kbd>Esc</kbd> or upon model selection, editor focus and cursor viewport position are automatically restored.

See also [Configuring UrAI (AI Providers)](#urai-configure) · [UrAI AI Feature Overview](#urai-overview).

[Back to wiki home](Home)
