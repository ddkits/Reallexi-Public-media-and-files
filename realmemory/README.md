# Real Memory AI Agent media

Version 1.6.725. [Release guide](https://ddkits.github.io/Ollama-VScode-Free-Agent/wiki/releases.html) · [Changelog](CHANGELOG.md) · [CLI on npm](https://www.npmjs.com/package/@reallexi/rmai) · [CLI guide](cli/README.md) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=ReallexiLLC.real-memory-ai-agent) · [Downloads](https://github.com/ddkits/Reallexi-Public-media-and-files/releases)

## What is new in 1.6.7xx

- **Planner sees file names only.** The planner writes tickets from the folder listing. Each agent reads the files it needs when it takes its ticket.
- **`.rmignore`.** A `.rmignore` file in the project folder (`.gitignore` syntax) keeps files and folders away from RM AI agents and the CLI. They are never read, listed, searched or written, and commands that name them are refused.
- **Private by default.** Installed packages, build output, caches, lockfiles, logs and editor or AI-tool session folders are never shared with a model, and session folders are not named in listings.
- **One board per workspace.** A new request starts a new project on the Scrum / Agile board and closes the earlier ones; their Done tickets stay visible. "Continue" resumes the same project. The board opens on **All projects**.
- **Adaptive harness that learns from outcomes.** When enabled, the harness adds short guidance to each model call. It saves only verified outcomes for this project: a failed check followed by the fix that made it pass, and the checks that passed. Requests and model replies are never saved. See them in the board's **Harness** tab.

## VS Code connected delivery wall

Open **RM AI Agent: Scrum / Agile Board → Delivery map** to follow recorded feature, request, task and subtask links. Ticket colors show their current stage. Red links identify blocked prerequisites, amber links show unfinished prerequisites, and green animated links identify active work. Select a ticket to inspect prerequisites, the work it blocks, design notes, files and evidence. Drag the background to pan, change zoom, or use **Fit wall**. Long request text, epics and agent lists stay collapsed until you open details. The page scrolls, and the Kanban board scrolls vertically and horizontally and preserves its position during refreshes.

A Scrum ticket reaches Done when its assigned work passes its own checks. Open the ticket to see the command and result. Project completion also requires the final validation and acceptance review.

## Local llama.cpp model selection

In the VS Code extension, the selected llama.cpp model identifier is now carried consistently into context preparation, server setup, and the OpenAI-compatible chat request. The extension no longer substitutes the generic `local-model` placeholder when a model is selected. Choose a model that corresponds to the model loaded or exposed by your llama.cpp server; server-side model-name compatibility still depends on that server configuration.

![Connected delivery wall with active and blocked dependencies](https://raw.githubusercontent.com/ddkits/Reallexi-Public-media-and-files/main/realmemory/releases/1.6.338/after-map-1440.png)

![Mobile delivery wall](https://raw.githubusercontent.com/ddkits/Reallexi-Public-media-and-files/main/realmemory/releases/1.6.338/after-map-390.png)

These are actual Chromium renders of the VS Code webview with explicitly labelled sample project data. They demonstrate UI behavior, not a live model run or completed customer project. This map is a VS Code feature; browser and CLI interfaces retain their own views. [Screenshots, before/after evidence and verification notes](https://github.com/ddkits/Reallexi-Public-media-and-files/blob/main/realmemory/releases/1.6.338/README.md).

