# BrowserBee 🐝

Lightweight, privacy-first Chrome extension that lets you control the browser with natural language and LLMs.

> Note (2025-11-05): Active development on BrowserBee has been paused by the original author. The project is archived/maintenance-mode — contributions and forks are welcome.

Summary
- Purpose: Provide an LLM-driven assistant inside the browser to plan and execute sequences of browser actions (navigation, clicks, typing, screenshots) using Playwright-based tooling and provider integrations.
- Platform: Chrome extension (built with TypeScript + React + Vite)
- Status: v0.2.0 (see package.json)

Key features
- Integrates with multiple LLM providers (OpenAI, Anthropic, Google Gemini, Ollama)
- Tracks token usage and estimated cost per task
- Rich browser interaction tools: navigation, DOM inspection, screenshots, mouse/keyboard actions, tab management
- Local memory feature to save and replay useful action sequences
- Uses Playwright adapters for reliable automation

Quick links
- Repository: https://github.com/parsaghaffari/browserbee
- Roadmap: ./ROADMAP.md
- Contributing: ./CONTRIBUTING.md
- License: Apache 2.0 (./LICENSE)

Requirements
- Node.js (tested with Node 22)
- npm (or pnpm)

Install (build from source)
1. Clone the repo
   git clone https://github.com/parsaghaffari/browserbee.git
2. Install dependencies
   npm install
3. Build
   npm run build

Development (local)
- Start development helper and watch build artifacts
  npm run dev
- Serve built artifacts (for quick inspection)
  npm run dev:serve

Useful npm scripts (from package.json)
- build: tsc && vite build && node scripts/copy-static.js
- dev: node scripts/copy-static.js && tsc && node scripts/dev-helper.js && vite build --watch
- dev:serve: vite
- lint: eslint "src/**/*.{ts,tsx,js,jsx}"
- lint:fix: eslint "src/**/*.{ts,tsx,js,jsx}" --fix
- test: jest

Installation: Chrome (load unpacked)
1. Open chrome://extensions/
2. Enable Developer mode
3. Click "Load unpacked" and select the `dist` directory (after running npm run build)
4. Configure your LLM API keys in the extension options (if required)

Usage
- Open the BrowserBee panel via the toolbar icon or press Alt+Shift+B
- Type a natural-language instruction (e.g., "Search Google for climate reports and summarize the first result")
- Authorize any sensitive actions if prompted

Developer notes
- Project is written in TypeScript and uses Vite for bundling
- Playwright adapters are used to provide robust browser tools
- The codebase follows conventional React + TypeScript patterns; run lint and tests before submitting PRs

Contributing
- See CONTRIBUTING.md for contribution guidelines, tests, and code style
- This project welcomes community fixes and forks now that upstream development is paused

Acknowledgements
- Built with ideas and tooling from Playwright, playwright-crx, and various open-source libraries

License
- Apache 2.0 — see LICENSE
