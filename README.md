<p align="center">
  <img src="icon.png" width="88" alt="Worktrees icon">
</p>

<h1 align="center">Worktrees for Buzz</h1>

<p align="center">
  See every git worktree on your computer — its branch, status, PR, disk size, and linked Buzz agent. Open it in your editor, hand off external worktrees to Buzz agents, or clean up finished ones safely.
</p>

<p align="center">
  <img src="assets/poster.png" width="760" alt="Worktrees plugin overview">
</p>

## Install in Buzz

1. Open **Buzz → Settings → Plugins → Manage plugins → Add → Git or GitHub repository**.
2. Enter:
   - **Repository:** `pyus13/buzz-worktree-plugin`
   - **Folder:** *(leave blank)*
3. Review the local helper access and click **Install**.
4. Open **Worktrees** and click **Choose folder…** or **Auto-detect** to scan your repositories.

## Features

- **All worktrees at a glance:** grouped by repository or in one list, with branch, uncommitted changes, unpushed commits, GitHub PR/CI status (via `gh`), disk size, and linked Buzz chats.
- **Hand off external worktrees to Buzz:** bring a worktree created in another tool (such as Conductor or your terminal) into Buzz by picking a channel and a team or agent(s) to continue the work.
- **Native folder selection & auto-detect:** pick folders with your OS folder picker or auto-detect git repositories under your home directory.
- **Fast editor & terminal launch:** open any worktree in VS Code, Cursor, Zed, Android Studio, Xcode, IntelliJ, Windsurf, or your preferred terminal.
- **Safe cleanup:** identify merged, idle, and stale worktrees, free git-ignored build folders (`node_modules`, `build`, `target`, `Pods`, etc.), or remove clean worktrees without risking uncommitted work.
- **Local scanning & chat matching:** repository scanning, disk usage, and agent transcript matching run locally at low priority. PR status checks contact GitHub. Fetch and push contact your Git remote. Handing off sends the editable prompt to the Buzz channel you choose.

## Screenshots

| Worktrees list | Hand off to Buzz |
|---|---|
| ![Worktrees list](assets/screenshots/1-worktrees.png) | ![Hand off to Buzz](assets/screenshots/3-hand-off.png) |

| Details & actions | Folders & settings |
|---|---|
| ![Details](assets/screenshots/2-detail.png) | ![Folders & settings](assets/screenshots/5-folders-and-settings.png) |

## Develop

```sh
node build.mjs          # builds manifest.json and plugin.js from src/ and icons-dl/
node test/rules.mjs     # unit tests for status derivation, PRs, scan & discovery
node test/links.mjs     # unit tests for agent session & transcript linking
```

`manifest.json` and `plugin.js` are committed at the repository root so GitHub installs work without a build step. Edit `src/`, not the generated files.

## License

[MIT](LICENSE). Bundled SVG icon attributions are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
