> [中文](../../showcase2026/教师指南_项目展示墙搭建教程.md) · English

# Building the project showcase wall (teacher's edition)

> Add the 2026 class showcase wall to `designer-github-guide`. After a student forks the repository, they hand the [student guide](./student-guide.md) to an AI agent. The AI writes that student's own file and opens a pull request. You review it, merge it, and GitHub Pages updates.

Wall address:

https://pemiamos.github.io/designer-github-guide/showcase2026/

This time the images live in the repository. Aliyun OSS is not connected.

---

## 1. How a student actually submits

The student does only three things:

1. Fork https://github.com/pemiamos/designer-github-guide
2. Open **their own fork** with their own AI agent. The product is not fixed. It has to be able to change files and push to GitHub. They should not open the teacher's repository, and they should not hand the work in through a web chat that cannot change the repository
3. Send the AI the full text of the [student guide](./student-guide.md), their name, the project name, one sentence, the link to the work's repository, a live URL (it can be absent), and 1–3 screenshots

The AI writes the files, compresses any image over 1MB down to within 1MB, runs the check, and opens the PR after the student says yes out loud. The student does not edit JSON by hand, and does not upload on the website.

You can forward this in class as it stands:

> To put a project on the showcase wall: open https://github.com/pemiamos/designer-github-guide and click Fork. Then use an AI agent to open the copy of the repository under your own account, and send the AI the student guide, the screenshots, and the project link. Write your name in pinyin, with one space between family name and given name, in the form `Zhang san` (family name with the first letter capitalized, given name all lowercase). A single image over 1MB cannot be submitted. The AI compresses first. If it still will not fit, change the image. Agree only after it asks "OK to open the PR?" Send me the PR link.

This English edition of the student guide is [student-guide.md](./student-guide.md). The file you place in `showcase2026/` when you build the wall is `学生指南_如何提交项目到展示墙.md`. The copy you hand out in class and the copy in the repository stay the same version. When the guide changes, update the file in the repository and have students use the new one. The AI follows the full text the student pastes into the conversation this time.

---

## 2. How the chances for a student to get it wrong were removed

| Where it goes wrong | What we do now |
|---|---|
| The whole class edits the same `projects.json`, so whoever submits later always conflicts | One person, one file: `showcase2026/projects/<GitHub username>.json`. Different people's PRs do not touch the same line |
| Hand-written commas, Chinese quotation marks | The student never touches the JSON. The guide tells the AI to write it with Python's `json` module |
| A Chinese filename 404s on Pages | Filenames use only the GitHub username, for example `images/zhangsan-01.jpg`. The name shown on the wall is `author`, and it has to be pinyin in the required format |
| The name is written in Chinese characters, as `Zhang San`, or as `zhangsan` | `author` can only be "family name with the first letter capitalized + one space + given name all lowercase", for example `Zhang san`, `Ouyang xiu`. If the check script does not pass, the PR must not be opened |
| They opened the teacher's repository, or did it in a web chat | The guide tells the AI to look at `origin` first and see whether it is this student's fork. If it is not, stop |
| The fork is too old, and the PR carries a stale diff of the whole repository | The AI builds the branch `showcase2026` from the teacher's latest `main`. The commit may contain only this student's own files |
| The work's repository is Private, or there is no live URL at all | `github` must be a different Public repository. `demo` may be an empty string. The page does not show the button |
| The image is too big | **A single image larger than 1048576 bytes (1MB) must not appear in the PR.** The AI may compress first. If it is still over after compression, stop. A GitHub Action on top of that, marking an over-limit PR red, is a good addition |
| An iPhone HEIC will not open on the web | The guide requires a conversion to jpg first, then a measurement of the size |
| The student changes the submission after handing it in, and opens a second PR | Always use the same branch, `showcase2026`. If a PR is already open, only add commits to it |
| Registering "who is on the wall" turns into another shared file | Students do not write the list. After a merge, an Action scans `projects/*.json` and generates `showcase2026/manifest.json`. The page only reads that list |

The page uses `manifest.json` because GitHub Pages will not list a folder, and a browser cannot discover which json files exist by "opening the directory." If the page requested the GitHub API directly, a lab often shares one outbound IP, and the whole class refreshing together hits the unauthenticated limit of 60 requests per hour quickly.

---

## 3. Directories

```
designer-github-guide/
├── showcase2026/
│   ├── index.html
│   ├── style.css
│   ├── manifest.json          # generated by the Action; students must not edit it
│   ├── 学生指南_如何提交项目到展示墙.md
│   ├── projects/
│   │   ├── .gitkeep
│   │   └── zhangsan.json
│   └── images/
│       ├── .gitkeep
│       ├── zhangsan-01.jpg
│       └── zhangsan-02.jpg
└── .github/workflows/
    ├── showcase2026-check.yml    # an unqualified PR turns red
    └── showcase2026-manifest.yml # rewrites manifest.json after a merge
```

Each of the empty `projects/` and `images/` directories needs a `.gitkeep`. Otherwise Git will not store an empty folder.

A single student's file is one object, not an array:

```json
{
  "login": "zhangsan",
  "author": "Zhang san",
  "name": "A mood visualization mini program",
  "description": "Turns one day's mood into a color chart you can open.",
  "github": "https://github.com/zhangsan/emotion-viz",
  "demo": "",
  "images": [
    "images/zhangsan-02.jpg",
    "images/zhangsan-01.jpg"
  ]
}
```

The first entry in `images` is the cover. Paths are relative to `showcase2026/`. When `demo` is empty, the card does not include a button for opening the site.

`author` is the name on the wall. Pinyin of a Chinese name only. No Chinese characters, and no nickname. Exactly one space between family name and given name. Only the first letter of the family name is capitalized; the rest is lowercase. The given name is all lowercase, with no extra space inside it. A compound family name is written as one word.

| Allowed | Not allowed |
|---|---|
| `Zhang san` | `张三`, `Zhang San`, `zhang san`, `Zhangsan` |
| `Ouyang xiu` | `Ou Yang xiu`, `Ouyang Xiu` |
| `Sima xiangru` | `Sima xiang ru` |

---

## 4. One-time setup by the teacher

The page and the Actions are already in the repository. Students who have not forked yet should wait until these files are on `main`, then fork. Students who have already forked do not start over. The AI in the guide fetches the latest `main` on its own.

1. Create the directories above, the two `.gitkeep` files, the student guide, `index.html`, and `style.css`.
2. The page only `fetch`es `manifest.json` in the same directory. The list is an array. Each element is an object of the shape above. When the file is missing, or the array is empty, the page shows "还没有项目" (the English UI says "No projects yet."). Do not show a blank screen.
3. A card contains the cover, the project name, the author, one sentence, and a repository button. The live button appears only when `demo` is non-empty. Clicking the cover cycles through that student's `images`. Grid layout. One column on a narrow screen.
4. Add the two GitHub Actions (see the next section).
5. Confirm the repository's Settings → Pages publishes from the `/` (root) of the `main` branch, and does not publish only `/docs`. If only `/docs` is published, the wall 404s.
6. Add this to the root `README.md`:

   > 2026 class project wall: https://pemiamos.github.io/designer-github-guide/showcase2026/
   >
   > How to submit: [student guide](showcase2026/学生指南_如何提交项目到展示墙.md)

To accept the work, open the Pages address above. Double-clicking the local `index.html` cannot read `manifest.json`. It looks like the page is broken. Do not use that to judge.

`main` has to allow GitHub Actions to commit directly with the token that comes with the repository, or the list will not update after a merge. If `main` is branch-protected and blocks commits from the bot, the list never changes after a merge, and new people never show up on the wall.

---

## 5. What each of the two Actions blocks

### 1. PR check: `showcase2026-check.yml`

Runs when a pull request changes `showcase2026/**`. Fail if any one of these is not met:

- Changed files may only be `showcase2026/projects/<login>.json` and `showcase2026/images/<login>-0[1-3].(jpg|jpeg|png|webp)`
- A single PR may contain only one `<login>`
- The json parses, and the fields are exactly `login`, `author`, `name`, `description`, `github`, `demo`, `images`
- `login` matches the filename. Every entry in `images` can be found on this PR or on `main`
- Every image is ≤ 1048576 bytes
- `github` starts with `https://github.com/`, and it is not `designer-github-guide`
- `demo` is an empty string, or starts with `https://`
- `description` is non-empty, has no line break, and is no more than 80 characters
- `author` matches "family name with the first letter capitalized, given name all lowercase, one space between them", for example `Zhang san`

When the check turns red, have the student paste the failure log back into the original AI conversation. They should not fix it by hand on the website.

### 2. The list: `showcase2026-manifest.yml`

Runs only on a push to `main`, and only when that push includes `showcase2026/projects/**` or `showcase2026/images/**`. It reads every `projects/*.json`, sorts by `login`, writes `showcase2026/manifest.json`, and commits it.

Do not run this Action again when `manifest.json` itself changes. It would push itself, and it would not stop.

---

## 6. How you review

Look at the check first. If it is red, do not merge. Send the log back to the student.

After it is green, look only at the content:

- The name, the project name, and the one sentence belong to this student's work
- `github` opens, is Public, and is the work itself. It must not be the showcase wall
- `demo` is either empty or opens
- The cover is a screenshot of the work. A private chat or a full-screen notification does not qualify
- The image filenames and the paths in the JSON match

If it is fine, Merge. Refresh the wall a few minutes later.

When the same student submits again, it is still that PR, or a new commit on the same branch. Merge once. Do not take a new PR just to change one sentence of the description.

---

## 7. Situations you will still meet in class

| Situation | What to do |
|---|---|
| The student opened the PR on their own fork | It does not show up in the teacher's Pull requests. Have them send the guide to the AI again, and say the PR must target `pemiamos/designer-github-guide` |
| The check is red because one image is over 1048576 bytes | Do not merge. This is a hard rule. Do not let it through because it is "only a little over" |
| The check is red because of the name format | Do not merge. Have the student hand the log back to the AI, change it to pinyin in the `Zhang san` form, and push again |
| The student wants to submit two projects | One file holds one project. Agree first on which one goes on the wall |
| The work is a mini program and has no web address | Leave `demo` empty. Link only to GitHub |
| After the merge, this person is not on the wall | See whether `showcase2026-manifest.yml` finished, and whether their `login` is in `manifest.json`. Then give Pages another minute or two |
| The student changed the guide, the README, or another student's file | The check should fail. Have the AI restore the out-of-bounds changes and push again |

---

The page, the student guide, the teacher guide, the check script, and the two Actions are in the repository's `showcase2026/`. This English edition of the student guide is [student-guide.md](./student-guide.md). If what the student forked is an old version from before these files were merged, follow the [student guide](./student-guide.md) and fetch the teacher's latest `main`. They do not need to fork again.
