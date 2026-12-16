> [中文](../../docs/01-核心概念.md) · English

# Core concepts

GitHub's vocabulary is not hard for designers. It is unfamiliar. The words were made for software engineering, and they sit awkwardly on design work. This table translates them into concepts designers already use.

## The basic terms

| Term | How a designer can hear it |
|---|---|
| Repository | The project folder, with every file and the full history |
| Branch | A parallel version of the same project, like Save As for a trial in Sketch |
| Commit | A meaningful snapshot, saved with one sentence about what changed |
| Push | Upload local changes to the remote repository |
| Pull | Download the latest remote version |
| Fork | Copy someone else's project into your account and make your own version |
| Clone | Download a remote repository onto your computer |
| Pull Request | Ask to merge your changes back into the original project. Short name: PR |
| Issue | A board for bug reports and feature requests |
| Star | Save a project. The Dribbble like, roughly |
| README | The project's front page, written in Markdown |
| Release | A published version, usually with a downloadable package |

## Ideas that matter in design work

### Commit message

Every commit needs one sentence about what changed. Treat it as a note to your future self. Three months later, that sentence should bring the change back accurately.

Weak: `update` / `fix` / `tweaked it`

Better: `Rewrite the homepage introduction` / `Add weight information to the type recommendations` / `Fix a dead link in the contents`

### .gitignore

A list of files Git should ignore. For designers, the useful cases are macOS `.DS_Store`, Adobe's temporary lock files, and source files that are simply too large.

### GitHub Pages

GitHub's free hosting for static sites. Markdown or HTML in a repository becomes a page you can open. The URL is usually `username.github.io/repository`. **This is the easiest first time a designer puts work online.**

## The mental model: what Git is actually doing

In one sentence, Git is a **time machine for files**. It takes a snapshot of every meaningful save, lines those snapshots up in time, and lets you jump back to any of them.

It has one important limit: **it is good at text, and bad at large binary files.**

- `.md` / `.txt` / `.html` / `.css` / `.svg` — a diff down to the character
- `.docx` / `.psd` / `.ai` / `.indd` — Git can only record that the file was replaced. It cannot show what changed inside
- `.tiff` / `.mp4` / `.raw` — the repository swells. In practice, leave them out

Once that is clear, it is also clear why a designer cannot simply copy an engineer's Git workflow. The physical basis is different.

For the no-command-line path through an AI coding client — change a file, commit, push, deploy — see the [beginner field guide](04-grok-build-and-ai-clients.md).
