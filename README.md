<p align="center">
  <a href="https://quillide.com"><img src="assets/logo.png" width="72" height="72" alt="Quill IDE logo"></a>
</p>

<h1 align="center">Quill IDE</h1>

<p align="center">
  <b>The AI code editor that works with every model.</b><br>
  Claude, GPT, Gemini and local models in one editor and one plan.
</p>

<p align="center">
  <a href="https://quillide.com"><img src="https://img.shields.io/badge/website-quillide.com-111?style=flat-square" alt="Website"></a>
  <a href="https://quillide.com/download"><img src="https://img.shields.io/badge/download-Windows%20%7C%20macOS%20%7C%20Linux-2563eb?style=flat-square" alt="Download"></a>
  <a href="https://quillide.com/docs"><img src="https://img.shields.io/badge/docs-read-555?style=flat-square" alt="Docs"></a>
  <a href="https://quillide.com/changelog"><img src="https://img.shields.io/badge/changelog-latest-555?style=flat-square" alt="Changelog"></a>
</p>

<p align="center">
  <a href="https://quillide.com/download"><b>Download</b></a> ·
  <a href="https://quillide.com/features">Features</a> ·
  <a href="https://quillide.com/pricing">Pricing</a> ·
  <a href="https://quillide.com/docs">Docs</a> ·
  <a href="https://quillide.com/forum">Forum</a>
</p>

<p align="center">
  <img src="assets/hero.webp" alt="Quill IDE: the editor with the AI chat panel and an agent working on a task" width="900">
</p>

## What is Quill IDE?

Quill IDE is an AI code editor built on VS Code, for Windows, macOS and Linux. It gives you completions as you type, chat that knows your codebase, and an agent that edits across files and runs your terminal.

With Claude or ChatGPT you only get that company's models. **With Quill you get every model in one plan:** Claude, GPT and Gemini hosted by Quill, your own API keys, your Claude Code plan, or local models through Ollama and LM Studio. Pick a different model for each job.

Your VS Code extensions, themes, settings and keybindings import on first launch.

## Features

### Agent mode
Give the agent a task. It reads and searches your repo, edits across files, runs builds and tests in your terminal, and checks its own work with your verify command before it reports back. Every change is a diff you review, and risky commands ask first.

<img src="assets/terminal-approval.webp" alt="Quill asks for approval before running a terminal command" width="700">

### Multi-Agent
For a big task, a lead agent writes a shared contract (routes, field names, error codes) and splits the work into parts. Child agents build the parts in parallel, each in its own git worktree. The lead reviews every part against the contract, merges them and runs your tests. You can edit the plan and pick the model for each part before it runs.

<img src="assets/multi-agent-run.webp" alt="A Multi-Agent run in Quill: the API, checkout UI and tests agents working at the same time, each on a different model" width="900">

### Parallel run
Send one prompt to several models at once. Each works in its own copy of the repo; compare the results and keep the best one.

### App Map
A map of your product by feature (modules, pages, actions) kept in `.quill/app-map.yaml`. The agent reads it, says which part it is working on, and proposes map updates for you to approve.

<img src="assets/feature-tree.webp" alt="The App Map in Quill: modules, pages and actions with their status" width="700">

### Testing in a real browser
Describe a test in plain words. Quill opens your app in its own browser, clicks and types like a user on desktop, tablet or phone screens, reads console errors and failed requests, and reports each step with screenshots. Save the check as a test that runs again without AI.

<img src="assets/qa-mode.webp" alt="Quill Test mode: each step of a browser test marked pass or fail" width="700">

### And more
- **Tab completions** and **Quick edit** (Ctrl K) with inline diffs
- **Design mode**: a whole website from one message, with AI pictures and scroll animations
- **Deploy by asking**: Staging and Live over SSH or FTP, Live only when you say so
- **Database**: browse tables and run read-only SQL, also over SSH
- **MCP servers**, project rules (`.quill/rules.md`) and skills
- **Chat folders and labels** to find any chat again

## Every model, one editor

| Option | What you get | Cost |
|---|---|---|
| Hosted by Quill | Claude, GPT and Gemini, with Auto to pick for you | Included in paid plans |
| Your own API keys | Anthropic, OpenAI or Gemini, straight to the provider | No extra cost |
| Your Claude Code plan | Sign in with your own account and use it in Quill | No extra cost |
| Local models | Llama and more through Ollama or LM Studio, fully offline | No extra cost |

<img src="assets/model-menu.webp" alt="The Quill model menu with Claude, GPT and Gemini models and Add your own key" width="700">

## Privacy

- Your API keys stay on your computer, in your system keychain.
- Quill logs usage, never your code or your messages.
- Local models keep everything on your machine, even offline.

## Install

1. Download Quill IDE for your system from **[quillide.com/download](https://quillide.com/download)**.
2. Open it. Your VS Code setup is imported on first launch.
3. Sign in for the free trial, or add your own API key.

See **[the docs](https://quillide.com/docs)** for setup, models and every feature, and **[pricing](https://quillide.com/pricing)** for the plans.

## Help and feedback

- **Bugs and feature requests:** [open an issue](../../issues) in this repository.
- **Questions:** the [Quill forum](https://quillide.com/forum) or support@quillide.com.
- **What's new:** the [changelog](https://quillide.com/changelog).

---

<p align="center">
  Quill IDE is built on <a href="https://github.com/microsoft/vscode">Code - OSS</a>.<br>
  <a href="https://quillide.com">quillide.com</a>
</p>
