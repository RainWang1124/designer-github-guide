> [中文](../../notes/2026-04-18-设计师GitHub项目管理探索笔记.md) · English

# A designer's notes on trying GitHub for project management

> A record of thinking through whether a designer can use GitHub as everyday work infrastructure.  
> Written up: 2026-04-18

---

## The core question

Can a designer use GitHub as everyday work infrastructure, the way an engineer does?

It looks like a tool choice. It is really about **a real difference in what the two fields produce**. Get that difference clear, and a workflow that actually fits a designer becomes possible.

---

## Where it started: the plain wish for "version control"

The original ask was simple. A publishing / design project was in progress, the files were piling up, and Git looked like a way to stop "the files getting into a mess." That produced a chain of ideas that each seemed to follow:

1. Make a Git repository and put the whole project folder under it
2. Use the GitHub Desktop interface, and stay away from the command line
3. Sync the writing, the design source files, and the assets together

Each step hit a new obstacle, and the plan had to change. That sequence of changes is itself a useful path of understanding.

---

## Attempt A: put the whole project folder in Git

### What I tried
Treat the project root as a Git repository. Every subfolder — manuscript, design source files, assets, references, finished delivery — goes under version control.

### Why it does not fit

**Git is built for text, not for binary files.**

| File type | How Git handles it |
|---|---|
| Book text (Markdown / Word) | ⭐⭐⭐⭐⭐ Perfect |
| Outline, references (plain text) | ⭐⭐⭐⭐⭐ Perfect |
| Design source files (AI / PSD) | ⭐⭐ It can only record that "something changed" |
| High-resolution exports (TIFF / PDF) | ⭐ The repository swells fast |
| Video, audio | ❌ Do not put these in |

Four concrete limits:

1. **No word-level diff.** Two PSD files do not show you what changed. You compare them by eye.
2. **Size runs away.** A professional publishing project starts in the tens or hundreds of gigabytes.
3. **No merge.** Two designers edit one PSD at the same time, and Git can only keep one of them.
4. **No compressed storage of the history.** Change the same large file 10 times, and the repository grows about 10 times.

### Conclusion
It does not work. The obstacle is physical. It is not a problem of how you study the tool.

---

## Attempt B: a mix (Git for text, a cloud drive for large files)

### What I tried
- Text, data, metadata → a Git repository
- Design source files, assets, finished files → a cloud drive such as Adobe Creative Cloud, iCloud, or 坚果云 (Nutstore)
- Each system does its own job. A clear folder-naming rule is how they meet.

### It looks right
On paper this is reasonable: let each tool do what it is good at. Three layers:

- **Git area:** manuscript, research notes, data
- **Reference area:** leave it as it is, outside Git
- **Design source area:** sync through a cloud drive

### Why it does not fit: **you have to copy the files**

If the "Git area" sits outside the project folder, **the existing files have to be copied to a new place**. For a project of hundreds of gigabytes, that means:

- Disk use doubles
- Two file systems, which fall out of sync quickly
- Work continues in the original folder, and the new folder gets sidelined

### Conclusion
It fits a new project that starts from zero. It does not fit a project already in the middle or late stages.

---

## Attempt C: a metadata / index repository

### What I tried
**The Git repository does not store the files. It stores information about the files** — a file list, a change log, the path where a file lives, a short description, notes you write yourself. The real large files stay where they are. The Git repository is only an index on top.

```
project-index-repo/               ← under Git (tens of MB)
├── manuscript/                   book text, as Markdown
├── project-log/                  work log
├── asset-index/                  asset index (describes the large files, and where they actually are)
└── references/                   notes on the references (not the PDFs themselves)

real-project-folder/              ← leave it as it is
├── 设计源文件/
├── 图片资源/
└── 素材库/
```

The Git repository and the real project folder are loosely coupled by **path strings**. Neither one gets in the other's way.

### It looks clever
Industry already does this. It is called a metadata repository. Film finishing and game art, and other fields that have to manage large binary assets, have mature versions of it.

### Why it does not fit: **it turns into ongoing manual labor**

It looks like a storage problem solved. In practice **the storage problem becomes a standing duty to maintain the index**. Every time a design file changes, the matching Markdown index has to be updated.

The real failure looks like this:

- Week one, the index is written carefully → week two, sometimes → week three, forgotten → week four, the index no longer matches the files → the whole system is abandoned

This is **using a predictable chore to pretend a storage problem has been solved**. On a project that is still moving, and changing every day, the pace of the work wears this practice down fast.

### Conclusion
Elegant in theory, fragile in practice. It fits a project that is built once and rarely updated (an archived portfolio, for example). It does not fit an active project.

---

## The useful realization: **the need was defined wrong**

At this point, step back and look again at the original need. "Stop the files getting into a mess" splits into several needs that are not the same thing, and the tools are not the same either:

| The real need | The best tool | Does Git fit? |
|---|---|---|
| Version rollback (get the previous version back after a bad edit) | **Time Machine** / Adobe version history | No (large files) |
| Automatic backup (recover if the computer dies) | **Time Machine** / cloud backup | No |
| Sync across devices | **iCloud** / Dropbox | No |
| A tidy file structure | Your own naming rules | Unrelated |
| A collaboration record (who changed what) | **Notion** / a shared document | Partly |
| Writing history (the text record) | **Git** | ⭐ Perfect |

**One core observation:** for most designers, "I want version control" really means "I want what Time Machine does," not "I want what Git does." Git's real advantage is a fine-grained history of text. That is not where most designers hurt.

Do not let the thought "I ought to learn Git" take over. **Tools serve the need. It does not run the other way.**

---

## A clearer picture: **three layers of a designer and GitHub**

The useful question is not "how do I manage PSD files with Git." It is **how to redefine the relationship between a designer and GitHub**. Three layers:

### Layer 1: showing the work (a mature path)

GitHub as a portfolio platform. The forms include:

- **GitHub Pages** — the portfolio as a static site, hosted for free
- **Profile README** — a personal page with the role LinkedIn usually plays
- **Releases** — a finished typeface, icon set, or design system, packaged and published

The value of this layer: **being searched, being found, being cited**. This is home ground for independent designers, type designers, and people who make design systems.

### Layer 2: the process of making (the most underrated)

The observation here: **what a designer produces is much more than the visual source file.**

A lot of the high-value output is already friendly to text:

| Design output | Usual medium | Git-friendly form |
|---|---|---|
| Design specification | PDF / Word | Markdown |
| Component-library notes | Comments inside Figma | Markdown + HTML |
| Design decision records | Usually not written down | Markdown (ADR) |
| Course outline and lecture notes | PPT | Markdown |
| User-research notes | Word / Notion | Markdown |
| Project log and retrospective | Chat history | Markdown |
| Palettes and design tokens | Inside Sketch | JSON / CSS |
| Icon library | An AI file | SVG (text already) |
| Interaction notes for a prototype | Figma comments | Markdown |
| Interactive information visualization | — | HTML |

**These are the things a designer should put in Git.** They are not "a byproduct of design work." They are core design output. The old habit is simply not to treat them as "the design."

### Layer 3: the work itself (accept the physical limit)

This is "use Git to manage PSD, AI, and INDD source files." **Under Git's current architecture, this path does not work.** The compromises are:

- **Git LFS** (Large File Storage) — Git tracks large files, but the free quota is small
- **DVC** (Data Version Control) — large-file version control, invented by the machine-learning community
- **Perforce / Plastic SCM** — professional version control from games and film, built for large binaries, expensive and complicated

Advice for most designers: **do not force Git at this layer. Time Machine, or a cloud drive's version history, fits better.** Do not ask one tool to solve every problem.

---

## A deeper look at the field

### "Design is turning toward documentation"

Look at IBM Carbon, Material Design, and Shopify Polaris. **The substance of a top design system is the documentation**, not the Sketch file. **The center of what this profession produces is quietly moving from "making pictures" to "defining a system and writing down the rules."**

That shift gives **GitHub** a new meaning for designers: it is not a place that forces you to learn an engineer's tools, but **the infrastructure that lets your design thinking be organized, retrieved, passed on, and worked on together.**

### The AI period makes this path actually passable

"Writing documentation" used to be painful for designers — they would rather draw than type. AI tools cut a lot of the friction of "turning thinking into structured text":

- A spoken design review can be turned, by AI, into a structured decision record
- A hand sketch can be turned, with AI's help, into a description file for an SVG icon
- A lecture can take shape while you talk with AI

**The technical barrier to a designer working the way an engineer works is being removed by AI.** This has only just started.

### GitHub's social value for a designer

Behance / Dribbble are a designer's "fashion magazine." GitHub is a designer's "journal." The first runs on visual impact. The second runs on **reuse and technical depth**.

A designer who publishes a carefully made icon library on GitHub, with thorough documentation, builds a longer professional reputation than one who posts 100 spec shots on Dribbble. GitHub's standard is not "it looks good." It is "it is useful." That is what a mature designer should be after.

---

## Conclusions and what to do with them

This round of thinking ends in a few judgments:

### 1. Do not put Adobe source files in Git

The physical basis means this path does not work. Accepting that matters more than forcing a technical plan through. Large files go to Time Machine, a cloud drive's version history, or a professional version-control tool.

### 2. Git's real home ground is "the designer's text"

Specifications, project logs, research notes, course materials, HTML prototypes, SVG icons. These are what Git fits, and **they are exactly the kinds of design output growing fastest in the AI period**.

### 3. Start small. Do not try to arrive in one step

A better start than the large move of "migrating the whole project into Git" is a **plain-text, low-risk, publicly useful** small project:

- A set of study notes
- An index of resources
- A method document
- One lecture, written up

Run the whole flow once. Get a real feel for it. Then expand.

### 4. Tools serve the work. Do not reverse that

Do not let the sentence "a designer should know Git" take over. Rollback, automatic backup, sync across devices — in 2026 there are plenty of mature ways to do these, and they do not all have to be Git. Put Git where it has a value nothing else quite has: **a fine-grained history of text output**.

---

## A side effect that is easy to miss

Once you actually start managing text output with Git, something unexpected happens. **You start to take your own writing seriously.**

Ideas that used to sit scattered in chat logs, drafts, and cloud notes get drawn toward a system that is "formal, has a history, and can be searched." Over time, your professional accumulation grows in a way it did not before: **one-off sparks become assets that compound.**

That may be worth more, over a long span, than "solving version control" itself.

---

*These notes were written up from an exploratory conversation. Specific project details were removed. The method and the judgments stay.*
