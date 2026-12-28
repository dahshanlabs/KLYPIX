<div align="center">

<img src="assets/logo.png" alt="KLYPIX" width="96" height="96">

# KLYPIX

### Save. Find. Ask AI.

KLYPIX is an app for saving reels, links, photos and files from your phone, then asking ChatGPT, Claude or another AI you connect about them. What you save goes into spaces, one for each idea or project, and you can share a space with other people.

**[Get the iPhone app](https://klypix.com/ios)** · **[Get the Android app](https://play.google.com/store/apps/details?id=com.klypix.android)** · **[Download for Windows](https://github.com/dahshanlabs/KLYPIX/releases/latest)** · **[Sign in to Drive](https://drive.klypix.com/)**

[English](https://klypix.com/) · [العربية](https://klypix.com/ar) · [Instagram](https://www.instagram.com/klypixai/)

</div>

## From a saved reel to an answer

1. On iPhone or Android, tap **Share** on an Instagram reel, a link, a photo or a PDF. Choose **KLYPIX**, then pick a space. You can create one on your phone without a PC.
2. Open the space to see your saves. Invite a teammate to contribute in the space chat. Switch to the board to see the same items together. In your browser, KLYPIX Drive opens available spaces and lets you manage uploads.
3. To ask about a save, enable AI access for a space you own and [connect ChatGPT, Claude, Gemini, Grok, Muse or Mistral](https://klypix.com/connect). Ask in that assistant’s chat. Google does not offer this connection to every Gemini account yet.

For example, ask “Which perfume reel shows the light behind the bottle?” When a visual reading is available, ChatGPT can use KLYPIX’s description and Claude can inspect available still frames. Some saves have only a transcript, caption or link. [See the reel example](https://klypix.com/guides/save-instagram-reels).

## Continue in another assistant

You worked out a checkout page in ChatGPT on your laptop. Later you open Claude on your phone. Connect both assistants to the same eligible space, with permission for ChatGPT to save and Claude to read.

- In ChatGPT, ask “Save the checkout decisions and next steps in Hand-offs.”
- In Claude, ask “Open the checkout brief in Hand-offs. What should I build next?”

Hand-offs is a space you create. Only the result you ask to save passes through it. Your chat history stays in the original assistant. Enabling AI access keeps a readable copy of that space on KLYPIX servers. [How access works](https://klypix.com/guides/connect-klypix-to-chatgpt-and-claude).

## Windows releases and developer tools

This repository distributes KLYPIX for Windows, the desktop app for arranging a space on a board: files, folders, links, notes and the arrows between them.

<img src="assets/klypix-workspace.gif" alt="A KLYPIX workspace builds on Windows: the project folder, a link, a decision, an open question, an audio file and a video sit side by side in one space. The film ends on the KLYPIX mark and One project. One shared understanding." width="880">

**For developers:** [klypix-mcp](https://github.com/dahshanlabs/klypix-mcp), the open MCP server and hooks · [KLYPIX for Claude](https://github.com/dahshanlabs/klypix-plugin), the Claude plugin · [KLYPIX network](https://github.com/dahshanlabs/klypix-network), for teammates on other computers · [klypix.com/developers](https://klypix.com/developers)

### The project workspace

A `.klypix` workspace can carry the actual bytes of files, images, and whole folder trees alongside notes, links, typed relationships, and the layout of the space. Move the original files and the workspace still works.

- Drop files or a complete nested folder into a space.
- Work with notes, images, file previews, URL cards, `[[wikilinks]]`, and eight typed arrow relationships.
- Open Obsidian `.canvas` files directly.
- Export to Markdown or JSON Canvas 1.0 with embedded assets extracted alongside.

Embedded folder cards have deliberate limits: 200 MB per file and 1 GB per folder card. Cloud sharing has a separate 50 MB limit per space.

### The repository project brain

A software repository can keep its source in Git and carry project understanding in a versioned `brain.klypix` beside the code. Coding-agent sessions can read task-relevant context at task start and record durable decisions, findings, corrections, and open questions back into the same inspectable file.

KLYPIX coordinates independently running agents; it does **not** create, launch, supervise, route, or execute them.

On one machine, `brain_sync` can also show active connected sessions, their declared intent, and exact file paths that overlap. These are advisory warnings: KLYPIX surfaces the overlap but never blocks an edit. The committed `brain.klypix` file is what travels between machines through Git.

**New: teammates on other computers.** With [KLYPIX network](https://klypix.com/network) installed on each computer (klypix-mcp 1.106.0 or later), `brain_sync` also lists agent sessions on teammates' computers in the same project and gives the same overlap warning, and `brain_message` can send them a note. Without it, live presence and overlap warnings stay on one machine and OS user.

<img src="https://klypix.com/network/klypix-network.gif" alt="KLYPIX network: agent sessions on two computers declare the same file, the project brain warns before either edits it, and a note from one session lands in the other" width="720">

## Open brain infrastructure

The `.klypix` format parser, MCP server, and hooks are Apache-2.0 and work without the proprietary desktop app.

Run this inside a repository to install the engine, wire Claude Code's lifecycle hooks, and connect Codex for that project:

```bash
npx klypix-mcp install
```

For project-native MCP/rules files used by additional supported hosts:

```bash
npx klypix-mcp link
```

Host capabilities differ. Claude Code has automatic lifecycle injection and capture; Codex gets native MCP and the Context Gateway, with optional approved lifecycle hooks; other MCP hosts depend on their rules and explicit tool calls. The complete compatibility matrix and commands live in [klypix-mcp](https://github.com/dahshanlabs/klypix-mcp).

For Git repositories, an optional merge driver can be registered once per machine:

```bash
npx klypix-mcp git-driver install
```

Once registered, Git hands `.klypix` merges to the KLYPIX engine. An unregistered machine falls back to a normal Git conflict rather than silently pretending the binary merged.

## Windows features

- **Spatial project workspace** — files, folders, previews, notes, links, typed relationships, and project-brain lenses.
- **Local document AI** — local indexing and optional on-device answer models; cloud AI in a space through your own Gemini key or the included allowance.
- **KLYPIX Drive and Share-to-Self** — a Drive portal plus encrypted phone-to-PC delivery for paired devices.
- **Cloud sharing and collaboration** — spaces encrypted on the device before upload, web viewing, live presence, cursors, chat, and collaborator controls, with the privacy boundaries below.
- **English and Arabic** — Arabic includes RTL layout; a few newer panels remain English-only.

## Privacy, honestly stated

- The Windows app encrypts a shared space file on the device before upload. Phone-created spaces, invitations and optional AI access have different privacy boundaries. See the [privacy policy](https://klypix.com/privacy).
- This is not a blanket end-to-end-encryption claim: space titles are stored unencrypted, the live operation log is readable by the service, and the server holds the key for email-invited collaborators.
- For private phone-to-PC delivery, the phone encrypts the item before upload and the key stays on your devices. The server keeps what it needs to deliver it (account, item type, destination space, times, sending device) and keyed word fingerprints for phone search, which it can match but not read. Items sent to a space shared by email invitation are readable to KLYPIX, because KLYPIX holds that space's key.
- The local file index and local answer path run on the device. Requests sent to a configured cloud model go to that provider. From version 1.3.207, the Windows app takes a screenshot only when you press a capture button in a space.

## Install on Windows

Download the current installer from [GitHub Releases](https://github.com/dahshanlabs/KLYPIX/releases/latest). The desktop app runs on Windows 10/11 x64 as a per-user application and updates through staged releases from this repository.

## Boundaries worth knowing

- The desktop app is Windows-only today.
- This repository is release-only. The desktop application source is proprietary; the format, MCP server, and hooks are open at [dahshanlabs/klypix-mcp](https://github.com/dahshanlabs/klypix-mcp).
- Live agent presence, one-time session messages, and overlap warnings cross machines only with [KLYPIX network](https://klypix.com/network) installed on each computer; without it they stay on one machine. Read receipts and result reconciliation stay local either way.
- Overlap detection matches the exact paths sessions declare and is advisory.
- For developer workflows, KLYPIX is a coordination and shared-understanding layer, not an agent launcher, runtime, workflow engine, model router, or replacement for Git.

---

<div align="center">

© Dahshan Labs · [klypix.com](https://klypix.com) · [hello@klypix.com](mailto:hello@klypix.com) · [open brain infrastructure](https://github.com/dahshanlabs/klypix-mcp)

</div>
