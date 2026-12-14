> [中文](../../showcase2026/学生指南_如何提交项目到展示墙.md) · English

# How to add your project to the 2026 class showcase wall

The wall's address (your project appears only after the pull request is merged):

https://pemiamos.github.io/designer-github-guide/showcase2026/

You do not change code, and you do not edit JSON on the website. You do three things. Everything else goes to the AI.

---

## The three things the student does

### 1. Fork the teacher's repository

1. Open this in a browser: https://github.com/pemiamos/designer-github-guide
2. Click **Fork** at the top right. Keep the repository name `designer-github-guide`. Choose your own account.
3. When it finishes, the address bar must be:

   `https://github.com/your-username/designer-github-guide`

   If the address bar still shows `pemiamos`, you are still in the teacher's repository. Stop.

If you have already forked it, do not fork a second time. Open your own copy.

### 2. Open your fork in an AI agent

Open the repository with your own **AI agent**. The product is not fixed. It has to be able to open this repository, change files, and push to GitHub. The address you clone or open must be your own:

`https://github.com/your-username/designer-github-guide`

Do not open the teacher's `pemiamos/designer-github-guide`. A chat that only lives on a web page, and cannot change the repository, cannot be used to hand this in.

### 3. Send this file, plus the material below, to the AI

In the AI agent's conversation, attach the full text of this file, write the information below, and drag 1–3 screenshots into the conversation:

```
Follow the student guide exactly and submit my showcase-wall project. Do not ask me to edit the JSON by hand.

Name: (Pinyin, shown publicly. One space between the family name and the given name. Only the first letter of the family name is capitalized. The given name is all lowercase. Examples: Zhang san, Ouyang xiu. Do not use Chinese characters. Do not write Zhang San.)
Project name:
One-line description:
Project repository: (the repository of your work. It must be Public. It is not this showcase-wall repository.)
Live URL: (if there is none, write "none")
Cover: image 1 / image 2 / image 3
```

Then wait for the AI to finish. It checks first, then asks you once: "OK to open the PR?" After you say yes, it gives you a pull request link. Send that link to the teacher.

If you need to change it again after one submission: open the **same fork**, and send this guide plus the new material again. Do not open a new fork. Do not open a second pull request yourself.

Do not do these things yourself:

- Do not edit `projects.json` on the GitHub website (the repository does not have that shared file)
- Do not click Sync fork on the website
- Do not upload an original image over 1MB and expect it to pass. If it cannot be squeezed into 1MB, it cannot be submitted
- Do not copy the work's source code into the showcase-wall repository

---

## Execution spec for the AI

From here on, these are instructions for the AI. After the student drops this file into the conversation, finish the submission by the rules below. If two rules conflict, the stricter one wins. If you cannot do it, stop and say why. Do not fall back to "have the student edit the JSON on the website."

### Goal

Add or update **only this student's** two locations in the student's own fork, then open one pull request against `main` of `pemiamos/designer-github-guide`:

- `showcase2026/projects/<login>.json`
- `showcase2026/images/<login>-01.jpg` (and `-02`, `-03`, for however many images there are)

`<login>` is this student's GitHub username. Read it from the logged-in GitHub account. Do not ask the student to type it. Do not substitute Chinese characters or pinyin.

### Environment you must confirm before starting

1. The current workspace is a git repository. Read the `origin` URL.
2. `origin` must be `https://github.com/<login>/designer-github-guide.git` (or the SSH URL of the same repository), and this is a fork: the parent repository must be `pemiamos/designer-github-guide`.
3. If `origin` is `pemiamos/designer-github-guide`, stop immediately. Tell the student these words:

   > You have the teacher's repository open, not the copy you forked. In your AI agent, clone `https://github.com/your-username/designer-github-guide` again, then send the student guide once more.

4. If GitHub is not logged in (`gh` is unavailable or not authorized), stop. Tell the student to log in to GitHub inside their own AI agent, then send the guide again. Do not switch to editing by hand on the GitHub website.
5. The "project repository" the student gave must be a different Public repository. It cannot be `designer-github-guide`. If it cannot be opened, is a 404, or is Private, stop and say the work's repository has to be set to Public first.
6. If the material is incomplete, ask only for the missing item. Name, project name, one-line description, project repository, and at least 1 image are all required. The live URL may be "none" (or 「没有」).

### Branch

Use only the branch named `showcase2026`, cut from the latest `main` of the teacher's repository:

```bash
git remote add upstream https://github.com/pemiamos/designer-github-guide.git 2>/dev/null || true
git fetch upstream
git checkout showcase2026 2>/dev/null || git checkout -b showcase2026 upstream/main
git merge upstream/main
```

If a merge conflict is in this student's own json or images, keep this submission's new files. If a conflict is on any other path, abandon this merge, rebuild the `showcase2026` branch from `upstream/main`, and put this submission's files back.

Forbidden:

- Do not `git push` to `pemiamos/designer-github-guide`
- Do not push `main`
- Do not force push
- Do not rewrite git config

The only push, and it comes last, is: `git push -u origin showcase2026`

If the remote already has a branch of the same name and an ordinary push is rejected, stop first and read the rejection. Use `git push --force-with-lease origin showcase2026` on **this one branch** only when you have confirmed that the remote branch is this student's earlier showcase-wall submission, and that the local branch contains all of its contents. No other branch is allowed.

### Paths you are allowed to change

In this submission, `git diff upstream/main --name-only` may list only the two kinds below, and every `<login>` is the same person:

- `showcase2026/projects/<login>.json`
- `showcase2026/images/<login>-01.jpg`, `-02`, `-03`. The extension may only be `.jpg`, `.jpeg`, `.png`, or `.webp`

Any other file that changed — including `README.md`, `docs/`, `notes/`, `HCI百科/`, `index.html`, `style.css`, `manifest.json`, someone else's json, someone else's images, and this guide — gets restored. Do not format things in passing. Do not update dependencies.

One student, one json, describing one project. If the student wants to submit two works, stop and tell them to ask the teacher first.

### Images

- Accept only 1 to 3 images. If there are more than 3, ask the student which 3 to keep. Do not discard any yourself.
- The image the student names as the cover goes first in the `images` array. Filenames are still ordered `-01`, `-02`, `-03`. The cover is not necessarily `-01`. If the student does not name one, the first image is the cover.
- `<login>` in the filename matches the GitHub username exactly, including case. Use only that username. Do not use Chinese characters, pinyin, or a student ID.
- Do not commit an iPhone HEIC, a pasted screenshot, a GIF, a PSD, a video, or an archive as-is. Convert HEIC to `.jpg` first, then run the size check.
- **Hard limit: every image file must be ≤ 1048576 bytes (1MB = 1024×1024). Over that, it must not appear in the commit, and you must not open a PR.**
- When a file is over 1048576, you may convert it to jpg locally and scale it down until it is ≤ 1048576. After compressing, measure the byte count again. If it is still over, stop and tell the student this image cannot be squeezed into 1MB, and to pick another. Do not let it through because it is "about 1MB." Do not judge by `du -h`, or by the KB figure shown on the GitHub website.
- Paths in the JSON are relative to `showcase2026/`, written as `images/<login>-01.jpg`. Do not write `/images/...`. Do not write `showcase2026/images/...`.

### JSON

Write the object to the file with Python's `json` module, UTF-8, 2-space indent, and a trailing newline. Do not hand-write the string. Do not splice commas together.

The file content is one object, not an array:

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

Fields:

| Field | Rule |
|---|---|
| `login` | Matches the GitHub username and the filename |
| `author` | Pinyin of a Chinese name. Exactly one space between family name and given name. Only the first letter of the family name is capitalized; the rest is lowercase. The given name is all lowercase, with no space inside it. `Zhang san`, `Ouyang xiu`, and `Sima xiangru` are allowed. `张三`, `Zhang San`, `zhang san`, and `Zhang xiao ming` are not. If the student wrote Chinese characters, you convert them to this format. Do not guess a polyphonic surname (曾, 单, 解, 翟, 查, 乐, 区, 仇, 朴, and others like them). Ask the student which reading to use |
| `name` | The project name. Must not be empty |
| `description` | One sentence, no line break, no more than 80 characters. Empty means it cannot be submitted |
| `github` | Starts with `https://github.com/`. Strip a trailing `.git`. Must not be the showcase-wall repository |
| `demo` | If the student wrote "none" or 「没有」, use the empty string `""`. If there is an address, it must start with `https://`, and a request to it must not be a 404. Do not invent a `github.io` address |
| `images` | 1–3 entries. Each one must match a file under `showcase2026/`. The first entry is the cover |

Do not add any other field. If this student's file already exists, overwrite it. Do not create `<login>-2.json`.

### Checks you must run before committing

Run this from the repository root. Use the real username for `<login>`. Do not write a looser check of your own. If the script fails, fix the submission and run it again. Do not commit or open a PR while it is failing.

```bash
python .github/scripts/showcase2026_validate.py <login>
```

The script checks the fields, the pinyin name, that the images exist, and that each image is no more than 1048576 bytes. On success it prints `ok`.

If it says the file cannot be found, this branch is not the teacher's latest `main`. Fetch `upstream` by the steps above, then run it again. Do not switch to having the student edit the JSON by hand.

After it passes, confirm again that `git diff upstream/main --name-only` has no file outside the allowed paths.

### Commit and PR

After the check passes, do not open the PR yet. In a short note, tell the student what you wrote: the pinyin name (as-is, for example `Zhang san`), the project name, the repository link, the live URL or "none", each image's filename and byte count, and that the PR about to be opened targets `main` of `pemiamos/designer-github-guide`. Ask: "OK to open the PR?" The student needs to check their own pinyin. If the reading is wrong, fix it first. Do not commit.

After the student agrees:

```bash
git add -- "showcase2026/projects/<login>.json" "showcase2026/images/<login>-01.jpg"
# add the 02 and 03 files only when those images exist
git commit -m "showcase2026: add <login>"
git push -u origin showcase2026
gh pr create \
  --repo pemiamos/designer-github-guide \
  --base main \
  --head "<login>:showcase2026" \
  --title "Showcase: <author> · <name>" \
  --body "$(cat <<'EOF'
## Student project

- Name:
- GitHub:
- Project:
- Repository:
- Live URL: (if there is none, write "none")
- Images: filename and byte count

## Self-check

- [x] Only this student's own json and images were changed
- [x] Every image is no more than 1048576 bytes
- [x] The work's repository is Public, and it is not designer-github-guide
EOF
)"
```

The username in `--head` must be the account that owns the fork. If this branch already has an open pull request, do not create a second one. Send the student the link of the PR that is already open.

When you are done, send the PR link to the student, and say this: until it is merged, the wall does not show the project. If the check turns red, send the red failure reason back into this conversation to be fixed.

### Cases where you must stop

- Any image about to be committed is larger than 1048576 bytes
- The workspace is not the student's own fork
- The student asks to commit someone else's files, the whole source of the work, or to upload the images to Aliyun
- The check script did not print `ok`
- The student has not agreed to open the PR
- You are not sure of the pinyin reading, or the student has not confirmed the `author` string
