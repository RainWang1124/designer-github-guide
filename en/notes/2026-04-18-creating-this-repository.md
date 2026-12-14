> [中文](../../notes/2026-04-18-建立仓库.md) · English

# 2026-04-18 · Creating this repository

## The motive

I had been using GitHub in pieces — browsing, downloading, starring — and had never treated it as everyday infrastructure. I was looking at version control for a popular-science book, *Tianchi of Changbai Mountain*, and the first attempt made one thing obvious: **putting Adobe source files straight into Git is a dead end.**

A conversation with an AI clarified the real entrance. A designer does not come to GitHub to manage design source files. A designer comes to put the **text a designer should already be producing** — documents, specifications, notes, decision records, lecture notes, HTML prototypes — under version control, and to take that seriously.

So this came first: a public repository for a GitHub guide written from a designer's point of view.

## Why this project was a good first practice

- Plain text, no large files, which is exactly what Git is good at
- Almost no maintenance: change the Markdown, make one commit, stop
- The content is worth making public, so it can gather a small community
- Finishing it means you have walked a GitHub workflow once, with your own hands
- It fits a design educator's job without being forced

## The first structure

```
designer-github-guide/
├── README.md                  the front page
├── docs/                      the formal documents
│   ├── 01-核心概念.md
│   ├── 02-使用方式.md
│   └── 03-设计师工作流.md
├── notes/                     notes (this file lives here)
├── resources/                 recommendations
│   └── 优质仓库推荐.md
├── assets/                    images, screenshots, other attachments
└── .gitignore
```

## What I wanted to do next

- Turn on GitHub Pages, so the repository is a page you can open
- Make a simple image for the profile README
- Write a piece on using Git to manage teaching material
- Once there was enough of it, consider a Chinese and English edition

## What the day produced

The first time through, from "create the repository" to "the first commit." I expected it to be more complicated. The real resistance was not technical. It was **psychological**. A designer assumes GitHub is a place that does not belong to them. Once you are past that door, the rest is accumulation.
