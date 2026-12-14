> [中文](../../notes/2026-04-18-GitHub-Pages和GitHub网页的差异.md) · English

# GitHub Pages and the GitHub website are different systems

> A 404 on a folder, and the larger picture it forced into view.  
> 2026-04-18

## What happened

After the repository was set up, GitHub Pages was turned on, and `notes/README.md` was deleted, this URL:

```
https://pemiamos.github.io/designer-github-guide/notes/
```

returned a large **404 File not found**, not the file list I expected.

The same folder on the GitHub website:

```
https://github.com/pemiamos/designer-github-guide/tree/main/notes
```

worked. Every Markdown file was listed.

Two URLs that look alike. One works, one 404s. What is going on?

## The conclusion

**The GitHub website (github.com) and GitHub Pages (github.io) are two different systems.** They are for different jobs, and they treat a folder with no index file in completely different ways:

| How you visit | Shape of the URL | A folder with no index |
|---|---|---|
| GitHub website | `github.com/username/repository/...` | Lists every file in the folder |
| GitHub Pages | `username.github.io/repository/...` | **Needs `index.html` or `README.md`. Otherwise 404** |

## Why

### What the GitHub website is

The GitHub website is a **browser for a code host.** It is built so a developer can:

- See the file structure
- Read each file
- Follow the history of changes
- Review code and collaborate

In that setting, listing a folder is a **required feature**, as ordinary as Finder. Visit any folder and GitHub lists what is inside.

### What GitHub Pages is

GitHub Pages is **static website hosting.** The point is to take the HTML, CSS, and JavaScript in a repository and publish them as a site.

A site follows the rules of ordinary websites. When you open `example.com/folder/`, the server looks for `index.html` (or whatever default file is configured) and returns it. If it cannot find one, it returns 404.

GitHub Pages is a little more forgiving. It looks, in order, for:

1. `index.html`
2. `index.md`
3. `README.md`

If it finds one, that file becomes the folder's front page. **If it finds none of the three, the result is 404.**

That is not a bug in GitHub Pages. It is the rule of static websites in general.

## Why this is easy to mix up

Two things make the difference slippery:

**1. The URLs look almost the same.**

`github.com/pemiamos/xxx` and `pemiamos.github.io/xxx` differ by where the name sits. Behind them are different services.

**2. While you are browsing inside the repository, the automatic file list feels like "how GitHub works."**

It is only a feature of **the GitHub website, the browsing tool.** Once the content is published as a site, it follows site rules and loses that convenience.

Put another way: **the GitHub website is a file manager for developers. GitHub Pages is a website for visitors.** The first can live without a front page. The second cannot.

## What to do

### Option 1: give every folder you want on Pages a README.md

The simplest. The README can:

- Say what the folder is for
- Link the important files (maintained by hand, which is rare)
- Or send the visitor to the GitHub repository for the full list

This matches how the GitHub ecosystem already works. A lot of open-source projects do it.

### Option 2: write a real index.html

If you care how the Pages folder looks, put an `index.html` in it and style the directory page yourself.

Visitors get a better page. You have to write HTML and CSS, and you give up the convenience of Markdown.

### Option 3: keep the folder off Pages

If a folder **does not need to be published** (it is only an archive for you), Jekyll can exclude it from the Pages build. Then there is no 404, and visitors cannot open it through Pages either.

Put a `_config.yml` at the repository root:

```yaml
exclude:
  - notes/
```

Pages will not process `notes/`. Pages visitors cannot see it. Browsing the repository on GitHub still works.

This fits "Pages should show the main material, and the rest can stay in the repository."

## What a designer should pick

For most designers, **option 1 (a short README)** is the right one:

1. You write it once
2. It matches what visitors already expect on GitHub
3. You do not have to learn HTML or Jekyll configuration
4. The README can be a welcome page, not only a table of contents

## A further observation: automation has an edge

This mistake made one thing clear. In the pursuit of "no manual maintenance," it is easy to go too far.

"A folder should list its files automatically" feels like a natural request. On Pages, which is a real website, **it is not a given.** Sometimes **a short fixed README is more practical than full automation.** You write it once, you do not update it, and it is kinder to the visitor.

Real automation is not the removal of every manual step. It is **making the necessary manual steps few, and not repeated.** A README you write once and never touch is a kind of automation.

## For other designers

If you host design work or a portfolio on GitHub Pages:

| Suggestion | Why |
|---|---|
| Give every publicly visited folder a README | Avoid the 404, and give the visitor somewhere to land |
| Separate "what the GitHub website can do" from "what Pages can do" | One is a browser. One is a real site. The rules differ |
| Do not chase "zero READMEs" | A short fixed README is the cheapest solution |
| The repository-root README matters most | It is the front page of the GitHub view and of the Pages site |

## In short

| | GitHub website | GitHub Pages |
|---|---|---|
| What it is | A browser for a code host | Static website hosting |
| A folder with no index | Lists the files | Needs `index.html` or `README.md` |
| Who it is for | Developers and collaborators | Visitors and readers |
| URL | github.com/... | username.github.io/... |
| A file list | Built in | You have to make it |

Once that is clear, most Pages 404s are avoidable.

---

*This note comes from a real mistake. The hope is that another designer can skip it.*
