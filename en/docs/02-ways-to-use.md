> [中文](../../docs/02-使用方式.md) · English

# Three ways to use it

A designer can enter GitHub along three paths, shallow to deep. You do not need the command line on day one. For most daily work, the first two are enough.

## Way 1: the browser alone

This one is underestimated. With a browser and the GitHub website you can:

- Browse every file in any public project
- Download a whole project (Code → Download ZIP)
- Download a release
- Star, Fork, and open an Issue
- Edit a file in the browser and commit it

### Search

- Useful queries for design resources: `icon set free`, `design system open source`, `variable font`, `figma plugin`
- Filter by language: open Languages and choose HTML, CSS, TypeScript, and so on
- Filter by activity: Sort by recently updated, so you skip projects that have gone quiet

### Trending

`github.com/trending` shows what is hot today, this week, or this month. Design systems, UI frameworks, and icon sets show up often. It is the simplest way to watch the field.

## Way 2: GitHub Desktop

The official free graphical client. Download it at `desktop.github.com`. It runs on Mac and Windows.

### What it does

- Clone any repository locally in one step
- Sync local changes to the cloud in one step
- Show a visual diff of every change
- Switch branches the way you switch folders
- No commands to remember

### When it fits

- Maintaining your own design documents or a knowledge base
- Cloning an open-source project so you can keep pulling updates, which a ZIP download cannot do
- Joining a collaboration without learning the command line
- For most independent designers, this is the **everyday tool**

## Way 3: the command line

The steepest curve, and the most flexible. Use it when the first two ways cannot do the job.

```bash
# Clone a remote repository
git clone https://github.com/username/project

# Enter the project
cd project

# See what changed and what is not committed yet
git status

# Get the latest remote updates
git pull

# Save local changes
git add .
git commit -m "What this change is"
git push
```

### When it is worth learning

For most designers, **you can skip it for now**. It becomes worth it when:

- You maintain more than about three repositories, and the graphical app gets slow to switch
- You use AI coding tools such as Claude Code or Cursor, which sit on the command line
- You want automation: scheduled backups, batch jobs
- You work with programmers who expect the standard workflow

## How to choose

Do not start by chasing a "proper engineering workflow." Begin with way 1, move to way 2, and consider way 3 only when way 2 actually fails you.

**The tool serves the work. Not the other way around.**

If your main tool is the Grok Build desktop app (formerly Cursor), you can stay out of the command line: open the project, ask in conversation, review the changes, and sync to GitHub with a button. The steps are in the [beginner field guide](04-grok-build-and-ai-clients.md).
