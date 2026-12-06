# ManAI for Windows

ManAI is a local-first desktop app for organizing work with AI. Instead of keeping a task scattered across chats, you can keep its brief, agent roles, outputs, review, and final decision together in one workspace.

[Download Windows x64 Preview v0.8.7-rc.8](https://github.com/HisakitoAkita/ManAI-Releases/releases/tag/v0.8.7-rc.8) · [See the showcase and example workflow](https://hisakitoakita.github.io/manai/)

> Early preview. The installer is unsigned. Automated tests passed, but installation and first launch on a clean Windows profile have not yet been verified. Use separate test data and back up any existing ManAI database before trying an upgrade.

## What you can do

- **Organize tasks:** give a task a concrete goal and keep its status, history, and outputs in one place.
- **Reuse agent profiles:** define roles and model settings once, then use them in other tasks.
- **Review before accepting:** approve a plan, let an executor produce a text artifact, and let a separate reviewer check it. The final decision stays with you.
- **Use your own provider:** configure a compatible endpoint, such as 9Router or an OpenAI- or Anthropic-compatible service. Live calls need your own provider setup; model access is not included with the download.

## What to try first

1. Open the release above and download **ManAI_0.8.7-rc.8_x64-setup.exe** from **Assets**. This build is for Windows x64 and installs for the current Windows user.
2. Open ManAI and create a sample task. If you're exploring orchestration, start with the **05:17 Coffee** plan and inspect the executor, reviewer, and approval steps. The showcase screenshot uses sample data, not a live provider call.
3. Close and reopen ManAI, then check that your sample task is still there. If something breaks, report your Windows version, the step that failed, and the exact error. Don't include API keys, your database, or private project data.

## Storage and limits

SQLite support is included; you do not need to install it separately. ManAI creates its database locally on first launch. API keys saved through the app use the operating system's credential store. Your task records and artifacts are stored locally; a live AI call still sends the task context needed for that call to the provider you chose.

This preview is for text and artifact workflows. ManAI does not yet edit external project files, run arbitrary terminal commands, or publish to GitHub. No application source, user database, or API keys are distributed through this repository. GitHub's automatic Source code archives contain only this public distribution repository.
