# Fedor Revin

I build custom infrastructure for working with AI agents. No abstract buzzwords — everything is shown through real cases and logs.

**[f9922.dev](https://f9922.dev)** · **[Engineering notes](https://f9922.dev/cases)** · **[Telegram @f9922](https://t.me/f9922)**

## Flagship

- **[Noted Terminal (`custom-terminal`)](https://github.com/RevinFedor/custom-terminal)** ([overview](https://f9922.dev/noted-terminal)) — desktop workspace for parallel Claude Code, Codex, Antigravity, and Pi sessions where tabs talk to each other, delegate tasks to different roles and models, customize behavior through injected prompts and rules, and run `Run After` queues.

## Standalone Tools

- **[Docs Search MCP](https://github.com/RevinFedor/docs_search_mcp)** ([write-up](https://f9922.dev/cases/docs-search)) — hybrid semantic + lexical MCP router that helps agents find the exact lines they need in project documentation.
- **[Live Browser MCP](https://github.com/RevinFedor/live-browser-mcp)** ([npm](https://www.npmjs.com/package/live-browser-mcp)) — standalone MCP server + unpacked Chromium extension (`npx -y live-browser-mcp`) that lets AI agents work inside your live logged-in browser tabs instead of a fresh headless Chrome.

## Engineering Notes

- [How to Make AI Agents Find the Right Rules in Large Project Docs](https://f9922.dev/cases/docs-search)
- [How Automated Checks on My AI Agents Missed Real-World Breakage](https://f9922.dev/cases/who-checks-agents)
- [Where a Cheap AI Model Is Enough and Where You Need a Stronger One](https://f9922.dev/cases/ai-models-2026-11)

## Rest of the Local Stack

- **[main-ios-app](https://github.com/RevinFedor/main-ios-app)** — native iPhone control surface for Mac-side AI sessions and voice workflows.
- **[ai-mac-electron](https://github.com/RevinFedor/ai-mac-electron)** — Mac desktop AI assistant with voice dictation, overlay chat, and prompt workflows.
- **[gt-editor](https://github.com/RevinFedor/gt-editor)** — local Markdown workspace with inline rendering, semantic search, and project memory.
- **[sc-desktop](https://github.com/RevinFedor/sc-desktop)** — Electron + MCP hub for parsing, semantic indexing, and browser-based research orchestration.

## Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-191970?style=flat-square&logo=electron&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Local%20Agents-111827?style=flat-square)
