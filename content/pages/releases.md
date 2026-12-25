---
title: "Release notes"
description: "What changed in each build of the Silverpoint beta, newest first."
summary: "What changed in each build of the Silverpoint beta, newest first."
layout: article
---

## 2026.52.4

December 26, 2026.

The tenth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Pages.** A document can now hold several pages, each with its own canvas and view. The new Pages section of the sidebar adds, renames, duplicates, deletes and reorders them. Drag layers onto a page there, or choose Move to Page. View ▸ Next Page (⌥⌘↓), Previous Page (⌥⌘↑) and Go to Page switch between them. Find, Version History, prototype links and comments say which page they are on. Present, the deck, frame PNGs, hand-off and publishing go page by page, and some exports ask whether to export This Page or All Pages. A document with more than one page opens read-only in earlier versions of Silverpoint.
- **The agent knows your pages.** The agent is told which pages a document has and which one you are on, and can read, choose and manage them. MCP clients and the `silverpoint` command can do the same.
- **Figma pages come in as pages.** A Figma file's pages are imported as pages. Updating from Figma finds them again and keeps what you rearranged in Silverpoint.
- **Import a web page.** File ▸ Import ▸ Web Page… brings a live or saved web page in as one frame of editable layers. It keeps the page's text, colors, pictures, icons and divider lines. The agent can import a page too, and asks you first each time.

### Also

- The Design tab fits a narrow sidebar. Theme options that don't fit become a pop-up menu.
- A Claude Code or Codex session is told when a turn is about another page.
- A very large number in a tool call no longer ends an agent session.

## 2026.52.3

December 23, 2026.

The ninth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **A scale tool.** Press K and drag to scale layers whole. Text sizes, stroke widths and spacing scale with them. The agent can scale layers the same way.
- **Crop an image.** Select an image and double-click it, choose Object ▸ Crop Image, or click Crop in the inspector. Drag to show only part of the picture. The crop shows on the canvas and in every export. A design with a crop opens read-only in earlier versions of Silverpoint.
- **Pick a color from the screen.** Every color row in the inspector now has an eyedropper. Choose Object ▸ Pick Color (⇧I) to pick a color for the selection's fill.
- **Skills from your coding agents.** Silverpoint's agent can now use the skills you keep for Claude Code, Codex and other coding agents. Each skill is off until you turn it on in Settings.

### Also

- When you hold ⇧ to move along one axis, the layer no longer drifts on the other axis when it snaps.
- The Skills page on silverpoint.app covers the skills from your coding agents.

## 2026.52.2

December 22, 2026.

The eighth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **A command palette.** Press ⇧⌘P and type part of a command's name to find any menu command. Press Return to run it.
- **Name a layer or a file with @.** Type @ in the agent's composer and pick a layer or an attached file from the list. The agent is told which one you mean.
- **Remove an image's background.** Choose Object ▸ Path ▸ Remove Background to cut out the subject of an image. The work happens on this Mac, so the image is not sent anywhere. The agent can remove a background too.
- **Type or paste a color.** A color field in the inspector now takes a color as hex, as CSS rgb() or hsl(), or as a CSS color name. It takes the opacity too.
- **Comment threads the agent starts.** The agent can now start a comment thread of its own. It can resolve or reopen a thread without adding a reply, and it can see which threads are waiting for it.

### Also

- A value you type in the inspector now goes to the layers you typed it for, even if you select another layer before you leave the field.
- The names of Silverpoint's document types now show in Japanese when the app runs in Japanese.

## 2026.52.1

December 21, 2026.

The seventh beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Clear document targeting over MCP.** When Claude Code, Codex or another MCP client works in Silverpoint, each result now names the document it acted on. With several documents open, an edit that does not say which document it is for is refused, so it cannot land in the wrong one. A read can still leave the document out.
- **A lint check for missing styles.** Lint now flags any place that refers to a style that no style defines. You can turn the check on or off with the other lint rules.

### Also

- Silverpoint no longer accepts a style name wrapped in quote marks.
- The Lint rules page on silverpoint.app covers the missing-style check and quoted style names.

## 2026.49.1

November 30, 2026.

The sixth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Your MCP servers on Claude Code and Codex turns.** The servers you connect in Settings ▸ MCP now work when the agent runs on Claude Code or Codex, not only on an API model. Each call still shows its card first, and only the agent in that document's window gets them.
- **Sign in to MCP servers.** A connected server that asks you to sign in shows Sign In in Settings ▸ MCP. Silverpoint opens the server's sign-in page in your browser and keeps the tokens in your Keychain. Sign Out removes them. A server that needs a client ID of its own can be given one in the same place.
- **Skills and files from your MCP servers.** When a connected server offers skills, Settings ▸ Skills lists them, each with its own switch, and the agent can read the ones you leave on. It can also read a server's files, and it asks before sending a skill's name to a different server.
- **Silverpoint's skills and images over MCP.** Claude Code, Codex and any other MCP client connected to Silverpoint can now list and read Silverpoint's skills, and they get the images from screenshots and version comparisons, not just the file paths.

### Also

- When you remove a connected server or quit, the helper processes it started end with it.
- A long tool call over MCP, such as an export, no longer loses its answer after 30 seconds.
- Text from a connected server can no longer pass itself off as Silverpoint's own instructions to the agent.

## 2026.47.2

November 19, 2026.

The fifth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Voice input in the agent panel.** Click the microphone in the composer and speak. Your words appear as composer text at the caret, and you can edit them before you send. Nothing is sent until you send it yourself.
- **Speech stays on your Mac.** Silverpoint turns speech into text on your Mac, in English or Japanese. The first time, macOS asks to let Silverpoint use the microphone and speech recognition, and may download its speech model.

### Also

- You can type while you dictate. Text you type before or among the spoken words stays where the caret shows it.
- If microphone or speech recognition access is off, the composer says so and opens the right pane of System Settings.
- If the speech model cannot be downloaded, the composer says the download failed.
- If you stop voice input while macOS is still asking for access, no further prompt appears.
- The tutorial and privacy pages on silverpoint.app now cover voice input.

## 2026.47.1

November 19, 2026.

The fifth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Voice input in the agent panel.** Click the microphone in the composer and speak. Your words appear as composer text at the caret, and you can edit them before you send. Nothing is sent until you send it yourself.
- **Speech stays on your Mac.** Silverpoint turns speech into text on your Mac, in English or Japanese. The first time, macOS asks to let Silverpoint use the microphone and speech recognition, and may download its speech model.

### Also

- You can type while you dictate. Text you type before or among the spoken words stays where the caret shows it.
- If microphone or speech recognition access is off, the composer says so and opens the right pane of System Settings.
- If the speech model cannot be downloaded, the composer says the download failed.
- If you stop voice input while macOS is still asking for access, no further prompt appears.
- The tutorial and privacy pages on silverpoint.app now cover voice input.

## 2026.46.2

November 15, 2026.

The fourth beta build. Installing it starts the beta's 60 days again.

### New in this build

- **A request timeout per provider.** Settings ▸ Agent ▸ Model ▸ Request timeout sets how long the agent waits for a model before giving up. Local servers (LM Studio, Ollama, and any address on your Mac or your network) wait 10 minutes by default, so a local model has time to read a long prompt; cloud providers wait 2. A request that times out now says so.
- **The agent asks before it writes files.** When the agent in Silverpoint wants to export or hand off into a folder, a card first names every path it will write, and waits for you to allow or deny it. On Claude Code and Codex turns, saving a skill, style, font pairing or lint rule to your library shows its Save card.
- **Hooks stay away from what the agent writes.** A hook never runs a script the agent's export just wrote. Any other hook the agent's export starts runs without access to the files the agent wrote, so it cannot run them another way. Run Now and your own exports work as before.
- **Help ▸ Acknowledgements…** lists the licenses of Silverpoint and the software it includes, and **Help ▸ Silverpoint Website** opens silverpoint.app.

### Also

- Links in a prototype, and in the agent's replies, open only web addresses and email links. A link to a file, a network share or another app is refused, and Silverpoint says why.
- An image a design points to on disk loads only from an ordinary file of a reasonable size, and never from a network folder.
- Image downloads, and the images in an imported Figma file, are fetched only from web addresses, and follow a redirect only to another web address.
- The context files attached to a document someone sent you are not read until you allow it.
- A design whose components contain themselves, or repeat thousands of times, opens, imports from Figma and draws without hanging.
- A very deep design no longer crashes the agent's tools.
- A shader whose loop runs an impossible number of times is refused instead of crashing.

## 2026.46.1

November 10, 2026.

The third beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Slash commands in the composer.** Type / in the agent panel to see the commands. /variants, /critique, /fix-lint and /handoff set up a turn for you. /history, /attach, /export and /new act at once and say what they did. A document can carry its own commands, and you can add your own as command files.
- **Critique without changes.** /critique only looks at the design, with every backend. On Claude Code and Codex, that turn has no tool that can change the design.
- **A closer design review.** The review now judges in two stages and checks the design against what you asked for. Its item in the agent panel shows the outcome, a fidelity table and the personas it reviewed as. In a second round, it shows which findings were fixed. A finding that is still open keeps blocking.
- **Craft checks.** Nine new lint rules point out common weak spots: a flat hierarchy, an uneven heading rhythm, long lines, tight line spacing, cards inside cards, gray text on color, gradient text, emoji used as icons and gaps that are all the same. They only advise, and Fix Lint leaves them alone. Settings lists them in their own group, in English and Japanese.

### Also

- The agent steers away from generic looks, and plans color, surfaces and interactive states more carefully.
- A design with nested components no longer crashes Silverpoint while the agent edits it.
- If a reply reaches the model's output limit before the agent acts, the agent carries on instead of stopping silently.
- The design review has room to finish with reasoning models that think at length.

## 2026.45.2

November 8, 2026.

The second beta build. Installing it starts the beta's 60 days again.

### New in this build

- **Design review.** Turn it on in Settings ▸ Agent, or for one turn with **Review this turn** in the composer. After a turn that changed the design, a second model reviews it. The agent then fixes whatever the review says must change, in up to two rounds. It works with every backend, including Claude Code and Codex.
- **Ask first on Claude Code and Codex.** Those backends now ask questions and offer directions as cards too, and can report a problem with Silverpoint.
- **Web search on chosen sites.** Settings ▸ Agent can limit the agent's web search to a list of sites, or block a list.
- **Spacing guides.** While you drag, layers snap to equal gaps between their neighbors, with markers and distances shown.
- **Shortcuts, Siri and Spotlight.** Export a frame, save a version, check a design, ask the agent, open a document or insert a component from Shortcuts. Spotlight finds your documents and components.
- **Images from your own service.** An image provider plugin, or custom headers and an optional key for an OpenAI-compatible image endpoint. The ✨ button shows what an image cost.
- **Your font pairings and palettes in Settings**, with each palette checked for WCAG AA contrast. The agent can save a font pairing for you.
- **Code import reads more.** iOS storyboards and XIBs come in as frames, with segues as prototype links. SwiftUI lists and `ForEach` come in as rows.
- **Devices.** A landscape iPhone Duo frame can put its system strip on either side, and the prototype player can fold and unfold a closed and open pair.
- **A tidier toolbar** with Shape and Drawing menus, and a collapsed sidebar you can drag back out.

### Also

- Export Code no longer blocks the app, and a slow plugin can be cancelled.
- Passwords and tokens for connected MCP servers are kept in the Keychain.
- Image tracing, region detection and large first layouts no longer hold up the window.
- A hook that times out, or is still running when you quit, ends together with anything it started.
- Early: on macOS 27, the canvas takes direct touch (select, move, resize, draw, scroll and pinch).

## 2026.45.1, the first beta

November 5, 2026.

Silverpoint is a native Mac design canvas with an AI designer built in. Describe a screen and the agent builds it on the canvas; edit it by hand or keep talking to it. It is free while it is in beta.

### In this build

- **The design agent.** It builds frames, components and variables in your document, asks first or just works, and every turn is one undo step. It runs on what you bring: your Claude Code or Codex, an API key, Apple's on-device model or a local server.
- **A real canvas.** Auto layout, components and variants, text styles and variables, vector editing, comments and prototyping.
- **Every version kept.** Name a checkpoint, compare any version with your design side by side or as an overlay, and restore all of it or only some frames.
- **An MCP server for your own agent.** Claude Code, Codex or any MCP client can design in your open documents with the same tools (Settings ▸ MCP).
- **Design systems as packages**, **skills and lint rules** that teach and check the agent, **hooks** after saves and exports, and **command plugins**.
- **Publish a website** from a design as an Inkwell theme, in more than one language.
- **Export** frames as PNG, PDF or SVG. Code export and import (SwiftUI, UIKit, Compose, React, HTML) and Figma import work too, but are less tested: expect rough edges.

### Good to know

- Each beta build works for 60 days after it is built. Installing a newer one starts the 60 days again; after that, designs open read-only until you update. Your files never change because of it.
- The app checks for updates once a day; **Silverpoint ▸ Check for Updates…** checks now.
- English and Japanese only. Only the fonts installed on your Mac are available. No sync or collaboration yet.
