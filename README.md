# CodeLoupe

CodeLoupe is a native macOS app for reviewing pull requests, especially ones written by coding agents, quickly and in depth. Instead of a file-by-file diff, it shows the change as a tree of symbols (module, type, method), maps what each change touches, and pins review-bot findings (Cursor Bugbot first) and people's comments to the code they talk about. It reads your local clone, works fully without AI, and never decides anything for you: approving, requesting changes or merging is always your call.

This repository holds the signed, notarized builds and the update feed. The app's source is not published here.

## Install

1. You need macOS 14 Sonoma or later, and `git` (it comes with Xcode or the Command Line Tools: `xcode-select --install`).
2. Download the latest `CodeLoupe-x.y.z.dmg` from [Releases](https://github.com/orkunozbek/codeloupe-releases/releases/latest).
3. Open the DMG and drag **CodeLoupe** into **Applications**.
4. Launch it. Updates are delivered through Sparkle: CodeLoupe checks automatically (you can turn that off in Settings › General › Updates), or use **CodeLoupe › Check for Updates…**.

### Connect GitHub (optional)

**Local only.** With no GitHub connection, CodeLoupe reviews your local branches straight from each clone and asks GitHub nothing. The branch's commit messages stand in for the description.

**Through GitHub.** Sign in with the GitHub CLI (`gh auth login`) and CodeLoupe uses that login, with nothing else to set up. Instead of gh, you can paste a personal access token in **Settings › General › GitHub**; it is stored in your login Keychain. Connected, you also get:

- Pull requests: open any PR by its URL, and see your repositories' open PRs on the Open screen.
- The PR's own title and description, which the Description and Intent lenses read.
- Review-bot findings (Cursor Bugbot first) and people's comments, pinned to the code they talk about.
- **Send review…**, to post your comments, replies and verdict, and **Merge…**, to see what GitHub says about merging.

Read access is enough to review. Sending a review from the app needs **Pull requests: write**.

## Use

### Open a pull request

1. Paste a GitHub pull request URL on the Open screen and press **Open**.
2. The first time you open a PR from a repository, pick its local clone with **Choose folder…** (or add clones ahead of time with **Add Folder…**). CodeLoupe fetches the PR into the clone and reads both sides from git; your working tree and checked-out branch are never touched.
3. Recent PRs show on the Open screen with how far you got.

### Read the change

The PR screen has a lens column on the left, the content in the middle, and callers and tests on the right. Lenses:

| Lens | What it shows |
| --- | --- |
| **Description** | The PR's title, description, images and videos, and what people wrote. |
| **Impact map** | The whole PR before you read any diff: changed code grouped by module, most logic first, and the code that calls it. Pick something to follow its callers hop by hop. |
| **Change Tree** | The diff as `Module › Type › method`. Pick a node to see its before and after side by side, its callers and callees, and related tests. |
| **Bot findings** | Review-bot comments attached to the symbols they refer to, to triage one by one. |

Turn on **Settings › General › Lenses › Show Read first, Intent and Architecture** for three more:

| Lens | What it shows |
| --- | --- |
| **Read first** | Hunks in reading order by signal: logic up front, low-signal ones folded at the bottom. You can reorder them. |
| **Intent** | What the PR says next to what the diff changed, gaps first. Matching is by name, so a gap is a question for the author, not a finding. |
| **Architecture** | What changed in the shape of the code: new libraries, new dependencies between parts of the code, migrations and code moving between modules. |

Swift, Kotlin, Java and TypeScript are parsed into symbols; other files show as a plain diff.

**Scope** (**View › Edit Scope…**) narrows the whole review to part of the PR; whatever is left out is counted, not hidden silently. Per-repository settings (stack, agent logins, which review bots to parse, ignored and generated paths) are under the gear on the PR screen.

### Act on it

- Right-click a diff line to comment, or reply to and resolve bot findings. Everything queues on your Mac.
- **Send review…** shows the queue and lets you pick a verdict yourself: none (comments only), Approve, or Request changes. Nothing goes to GitHub until you press send.
- **Merge…** shows what GitHub says about merging. Nothing merges until you press the merge button.

### AI assist (optional)

Off by default, and everything works without it. In **Settings › General › AI assist** you can pick the Claude API or a local model (Ollama or LM Studio) to explain a symbol or check what a test guarantees. Only the code and PR text behind a button you click is sent, and answers are cached per commit. With a local model, nothing leaves your Mac.

### Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| ⌥⌘1 … ⌥⌘9 | Go to a lens, then to open tabs |
| ⌃Tab / ⌃⇧Tab | Next / previous lens or tab |
| ⌘1 / ⌘2 / ⌘3 | Show or hide the Lenses, Files, and Callers and Tests panes |
| ⇧⌘O | Open Quickly |
| ⌘F / ⌘G / ⇧⌘G | Find on this page, next, previous |
| ⇧⌘F | Find in diff |
| ⌥⌘F | Filter symbols |
| ⇧⌘M | Impact map full screen |
| ⌘T / ⇧⌘T | Open diff in a new tab / in a background tab |
| ⌥⌘O | Open file in a tab |
| ⌘W | Close tab |
| ⇧⌘D | Unified or split diff |
| ⌥⌘0 | Clear scope |
| ⌘[ / ⌘] | Back / forward |
| ⌘R | Refresh |
| ⌘+ / ⌘− / ⌘0 | Zoom in / out / actual size |

On the Open screen, ⌘1 … ⌘9 jump to your repositories. **Settings › Shortcuts** lists them all.

## Feedback

Report problems or ideas in [Issues](https://github.com/orkunozbek/codeloupe-releases/issues).
