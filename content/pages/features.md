---
title: "Features"
description: "A native Mac design canvas, an AI designer that works in your document, and everything around them."
summary: "A native Mac design canvas, an AI designer that works in your document, and everything around them."
layout: article
toc: true
---

<video controls playsinline preload="metadata" poster="/assets/video/silverpoint-beta-poster.jpg" style="width:100%;height:auto;border-radius:12px"><source src="/assets/video/silverpoint-beta.mp4" type="video/mp4"></video>

## An AI designer in your document

Ask in the agent panel and the agent builds frames, components and variables right on your canvas. Let it ask before each change, or just let it work; every turn is one undo step. Before it exports or hands off into a folder, it names every path it will write and waits for you to allow it. It knows which pages a document has and which one you are on, and it can read, choose and manage them. It runs on your Claude Code or Codex, an API key (Claude, OpenAI or any OpenAI-compatible server), Apple's on-device model or a local model, and on Claude it can search the web while it works, on every site or only the ones you choose. **Request timeout**, in Settings ▸ Agent ▸ Model, sets how long the agent waits for each provider: a local model gets 10 minutes by default, so it has time to read a long prompt, and a cloud provider gets 2.

Connect **your own MCP servers** in Settings ▸ MCP and the agent can use their tools on every backend, Claude Code and Codex included, and read the files they offer. Each call shows its card first, and only the agent in that document's window gets them. A server that asks you to sign in shows **Sign In**: Silverpoint opens its sign-in page in your browser and keeps the tokens in your Keychain, and Sign Out removes them.

Type **/** in the agent panel for slash commands. /variants, /critique, /fix-lint and /handoff set up a turn for you; /history, /attach, /export and /new act at once and say what they did. A document can carry its own commands, and you can add your own as command files. **/critique** only looks at the design, on every backend; on Claude Code and Codex, that turn has no tool that can change it. Type **@** in the composer and pick a layer or an attached file from the list, and the agent is told which one you mean.

Click the microphone in the composer for **voice input** and speak. Your words appear as text at the caret, and you can type while you dictate and edit before you send; nothing is sent until you send it yourself. Silverpoint turns speech into text on your Mac, in English or Japanese.

**Comment threads** are open to the agent too. It can start a thread of its own, resolve or reopen one without adding a reply, and see which threads are waiting for it.

Turn on **design review** and a second model reviews each turn that changed the design, in two stages, and checks it against what you asked for; the agent then fixes what the review says must change, on any backend. The review shows its outcome, a fidelity table and the personas it reviewed as, and in a second round which findings were fixed. A finding that is still open keeps blocking.

![Conversation History](/assets/images/agent-history-light.png)

Conversation History keeps every conversation with what it cost, so you can pick one up again later.

## A real canvas

Frames with auto layout and grids (named areas included), components with variants and properties, variables with light and dark themes, text styles, masks, blend modes and vector editing. A document can hold several **pages**, each with its own canvas and view. Add, rename, duplicate, delete and reorder them in the Pages section of the sidebar, drag layers onto a page there, and switch with View ▸ Next Page (⌥⌘↓), Previous Page (⌥⌘↑) and Go to Page. Present, exports, hand-off and publishing go page by page, and some exports ask whether you want This Page or All Pages. Lint checks contrast, spacing and colors as you go, and flags any place that refers to a style that no style defines. **Craft checks** advise on common weak spots: a flat hierarchy, an uneven heading rhythm, long lines, tight line spacing, cards inside cards, gray text on color, gradient text, emoji used as icons and gaps that are all the same. The canvas is composited on the GPU, so panning and zooming stay smooth in large documents, and with a layer selected you can hold ⌥ to measure the distance to any other layer, as in Figma. While you drag, layers snap to equal gaps between their neighbors, with the gaps and distances shown. Press **K** for the **scale tool** and drag to scale layers whole, with their text sizes, stroke widths and spacing, and the agent can scale layers the same way. **Object ▸ Path ▸ Remove Background** cuts out the subject of an image on this Mac, so the image is not sent anywhere, and the agent can do it too. **Crop an image** by selecting it and double-clicking it, choosing Object ▸ Crop Image or clicking Crop in the inspector, then drag to show only part of the picture; the crop shows on the canvas and in every export. A color field in the inspector takes a color as hex, as CSS rgb() or hsl(), or as a CSS color name, with its opacity. Every color row in the inspector has an **eyedropper** to pick a color from the screen, and **Object ▸ Pick Color** (⇧I) picks one for the selection's fill. Press **⇧⌘P** for the command palette, type part of a command's name to find any menu command, and press Return to run it.

![The main window with Aurora, a weather app designed in Silverpoint](/assets/images/aurora-canvas-light.png)

Aurora, a weather app designed in Silverpoint: its screens, components and website hero on one canvas.

## iPhone Duo, closed and open

Set a frame's **Device** to iPhone Duo closed, open or half open, and the canvas shows where the system goes: the side strip with the time, status icons and the tab bar's icons, the home indicator, and the fold when it is half open. Lint warns about text or a control on them. **Add Other Posture** makes the matching screen beside it, and the SwiftUI and UIKit exports turn a closed and open pair into one screen that switches by size class, with two-pane layouts split around the fold.

![Aurora's home screen on iPhone Duo, open, with the side strip and home indicator shown as guides](/assets/images/aurora-duo-light.png)

## Shader fills and effects

Fill a shape, a stroke or text with a fragment shader, or run a shader effect over a whole layer. Shaders are written in a subset of GLSL (the WebGL 1 dialect) and live in the document, so undo, version history and the agent all see them. Start from twenty-five presets in the gallery (gradients, noise, patterns, glow, grain, glass and distortion), and tune each one with the sliders, color wells and switches Silverpoint builds from the shader's own annotations. Glass shaders read what is behind a layer and its outline. A shader that animates plays live on the canvas while it is selected and in the prototype player, and image exports draw the frame you choose. The agent writes and edits shader source for you, with errors at their line and column.

![Aurora's website hero, its sky drawn with the aurora shader](/assets/images/aurora-site-hero.png)

Aurora's sky is one shader fill, on the website hero and on every screen of the app.

## Diagrams and charts

Connectors stay attached to the layers they join. Place boxes roughly and **Object ▸ Layout Diagram** arranges them as a layered graph, a tree or a grid in one undo step, and sequence diagrams and swimlanes are one insert away. Bar, line and pie charts draw from data you type or a CSV file, in your document's colors. Mermaid (flowchart, sequence, class, state, ER, Gantt, pie and XY charts), Excalidraw and draw.io files import as editable frames, and diagrams export back to Mermaid, Excalidraw and draw.io.

## Every version, with a visual diff

Name a checkpoint before a big change. Compare any version with your current design side by side, as an outlined overlay or with a swipe divider, then restore the whole document or only the frames you want, as one undo step.

![Version History](/assets/images/version-history-light.png)

## An MCP server for your own agent

Claude Code, Codex or any MCP client can design in your open documents with the same tools the built-in agent uses. **Help ▸ Connect Claude Code or Codex…** shows the line to add. Each result names the document it acted on. With several documents open, an edit that does not say which document it is for is refused, so it cannot land in the wrong one. They can read, choose and manage a document's pages, and so can the `silverpoint` command. They can also list and read Silverpoint's skills, and they get the images from screenshots and version comparisons, not just the file paths.

## Shortcuts, Siri and Spotlight

Export a frame, save a version, check a design, ask the agent, open a document or insert a component from Shortcuts or Siri, and find your documents and components in Spotlight.

## Design systems as packages

Variables, text styles and components in one linkable package. Link it to any document, and change a token once for every screen that uses it.

## Publish a website

**File ▸ Publish Website…** turns a design into an Inkwell website theme, in more than one language. This site is one: drawn in Silverpoint and published from it.

## Skills, lint rules, hooks and plugins

Teach the agent your conventions with skills, check them with lint rules, run a command after a save or an export with hooks, and add importers, code targets and image providers with plugins. Skills that a connected MCP server offers appear in Settings ▸ Skills, each with its own switch, and the agent reads the ones you leave on. **Skills from your coding agents** work too: the agent can use the skills you keep for Claude Code, Codex and other coding agents, and each one is off until you turn it on in Settings.

## Early: code and Figma

Silverpoint can export SwiftUI, UIKit, Jetpack Compose, React and HTML, read edited code back into the design (iOS storyboards and XIBs too), and bring in Figma files, with their pages as pages. Updating from Figma keeps what you rearranged in Silverpoint. **File ▸ Import ▸ Web Page…** brings in a live or saved web page as one frame of editable layers, with its text, colors, pictures, icons and divider lines. The agent can import a page too, and asks you first each time. These work, but they are less tested than the rest of the beta, so expect rough edges.
