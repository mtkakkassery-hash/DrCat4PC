# DrCat4PC - Privacy Policy

*Last updated: 26 November 2026. Developer: Martin Thomas.*

**Short version: the developer collects nothing.** DrCat4PC has no accounts, no analytics, no tracking, no advertising and no telemetry. The developer never receives your files, scan results, chats or API keys.

## Data that stays on your PC

| Data | Where it is kept |
|---|---|
| Settings (the name the cat calls you, your options) | Your Windows user registry: `HKCU\Software\DrCat4PC` |
| Last checkup results | `%LOCALAPPDATA%\DrCat4PC` |
| Diary (what the cat said and did) | `Documents\DrCat4PC` |
| AI API keys (only if you add one) | Encrypted with Windows DPAPI for your Windows account in `%LOCALAPPDATA%\DrCat4PC`. Never shown again in full. Sent only to the AI provider the key belongs to. |

Checkups read system information (drives, memory, graphics, drivers, event logs, settings) on your PC only. Uninstalling removes the app, its settings, its saved keys and its local data. The diary folder stays in Documents, and you can delete it yourself.

## When the app uses the internet

- **Update check.** Once a day, and you can turn it off in Settings. The app downloads a small public file from GitHub (`github.com/mtkakkassery-hash/DrCat4PC`). GitHub sees an ordinary web request, including your IP address. Nothing about you or your PC is sent. Copies from the Microsoft Store get updates through the Store instead.
- **AI chat.** Off unless you set it up. Your messages go directly from your PC to the AI provider you chose (Anthropic, OpenAI or Google), using your own key, and that provider's privacy policy applies. A short technical checkup summary is sent only if you turn on *Share my checkup summary with the AI*. It contains the Windows version, memory, drives, graphics and findings, and never your name, files or keys. Local models (Ollama, LM Studio) keep everything on your PC.
- **Links you click**, such as Microsoft support pages, open in your web browser.

## Children

The app is not aimed at children and does not knowingly collect personal information from anyone.

## Changes and contact

Updates to this policy are published here with a new date. Questions: open an issue at https://github.com/mtkakkassery-hash/DrCat4PC/issues
