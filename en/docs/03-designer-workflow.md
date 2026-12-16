> [中文](../../docs/03-设计师工作流.md) · English

# How a designer should think about a GitHub workflow

This is the center of the guide, and the part most open to argument.

Most "GitHub for designers" articles try to answer one question: **how do you manage design files the way an engineer manages code?** That question is the wrong one.

## Why an engineer's Git works

An engineer's product is **text**: code, configuration, documents. Text has a few properties that make Git feel like magic:

1. **A diff, character by character.** You can see that line 42 changed from A to B.
2. **It stays light.** A large codebase is often only tens of megabytes.
3. **It can merge.** When two people edit the same file, Git can usually combine the edits.
4. **It compresses history.** Change a file a thousand times and the repository grows only a little.

## What a designer actually produces

A designer's product is mostly **binary and visual**: PSD, AI, INDD, large images, video. Those files:

1. **Cannot be diffed.** Two PSD files do not show you the difference. You compare them with your eyes.
2. **Are extremely heavy.** A full publishing project starts in the hundreds of gigabytes.
3. **Cannot be merged.** Two designers editing one PSD means one version wins.
4. **Do not compress across versions.** Ten revisions make the repository about ten times larger.

So **copying an engineer's Git workflow straight onto design files does not work.** That is not a failure to learn. The physics decide it.

## Three paths that do work

### Path 1: showing the work

GitHub as a portfolio platform:

- **GitHub Pages** — a static portfolio, hosted free, on `username.github.io`
- **Profile README** — a personal page you can design with the same care as a LinkedIn profile: images, video, a project list
- **Releases as a publishing channel** — a finished typeface, icon set, or design system, packaged for other people to download

The value here is **being searched, found, and cited.** Among independent designers who make systems, type, and plugins, GitHub is the home field.

### Path 2: the work of making (the underestimated one)

The insight: **a designer's output is much more than the visual source file.**

A lot of the high-value output is already friendly to text:

| Design output | Usual medium | Git-friendly form |
|---|---|---|
| Specification | PDF / Word | Markdown |
| Component-library notes | Comments inside Figma | Markdown + HTML |
| Design decisions | Often unwritten | Markdown (an ADR) |
| Syllabus and lecture notes | Slides | Markdown |
| User-research notes | Word / Notion | Markdown |
| Project log and retrospective | A chat thread | Markdown |
| Palettes and design tokens | Inside Sketch | JSON / CSS |
| Icon library | An AI file | SVG (text already) |
| Interaction notes for a prototype | Figma comments | Markdown |
| Interactive information graphics | — | HTML |

These are what a designer should put in Git. They are not a side effect of design work. **They are the core of the work.** The older habit is simply not to treat them as design artifacts.

### Path 3: the artifact itself (accept the limit)

This is "manage PSD, AI, and INDD in Git." Under Git's current architecture, it does not work. The compromises:

- **Git LFS** stores large files, but really on another server. The free allowance runs out, and then it costs money.
- **DVC** is large-file version control from the machine-learning community. Almost nobody in design uses it.
- **Perforce / Plastic SCM** are the professional systems in games and film. They handle large binaries. They are expensive and complicated.

For most designers: **do not force Git to do this layer. Time Machine or a cloud drive's version history fits better.** One tool does not have to solve every problem.

## The documentary turn in design

Look at IBM Carbon, Material Design, Shopify Polaris. A top design system is **a document**, not a Sketch file. The center of the job is quietly moving from "making pictures" to "defining a system and writing the rules."

That gives GitHub a different meaning for designers. It is not a place that forces you to learn an engineer's tools. It is **infrastructure that lets design thinking be organized, searched, handed on, and worked on together.**

## AI is what makes the path continuous

Writing documents used to hurt. Designers want to draw, not type. AI tools (Claude, Cursor, note-taking plugins) cut the friction of turning thought into structured text.

A spoken design critique can be turned into a structured decision record. A sketched icon can be helped into an SVG description. A lecture can take shape in conversation with a model.

**The technical barrier to "working the way an engineer works" is being removed by AI.** This has only just started.

## The social value of GitHub for designers

Behance and Dribbble are the fashion magazines. GitHub is closer to a journal. The first runs on visual impact. The second runs on **reuse and technical depth.**

A carefully made icon library with thorough documentation builds a longer reputation than a hundred speculative shots on Dribbble. GitHub's standard is not "it looks good." It is "it is useful." That is what a mature designer should be after.

## A conclusion

Joining GitHub is not a one-time technical course. It is a **redefinition of how you produce work.**

Take the text that has always been part of the job and has never been treated seriously — decisions, specifications, project logs, teaching material, prototype notes — and put it in a version-control system. Give it the same standing as the visual output.

Stay with that, and the professional record starts to grow in a way it did not before.
