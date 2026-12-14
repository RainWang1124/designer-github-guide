> [中文](../../docs/04-Grok-Build与AI编程客户端实战.md) · English

# A beginner field guide: Grok Build and AI coding clients

> For people who do not know code, and who are using an AI coding client to put a project online, make information graphics, or design illustrations.  
> About 14 minutes. The whole path uses buttons and ordinary language. No command-line background required.

Designer translations of the terms are in [Core concepts](01-core-concepts.md). The three ways into GitHub are in [Three ways to use it](02-ways-to-use.md). Finer notes on GitHub Pages, Vercel, and Netlify are in the [notes](../notes/).

## Contents

1. [Before you start: know which product you are using](#before-you-start)
2. [Five ideas you need first](#five-ideas)
3. [The full Grok Build workflow](#grok-build-workflow)
4. [What carries over to other AI coding clients](#other-clients)
5. [Practical advice for designers](#for-designers)
6. [Safety, and the usual traps](#safety)
7. [Appendix: a short glossary](#glossary)

## <a id="before-you-start"></a>Before you start: know which product you are using

One piece of background: from 30 November 2026, the app you knew as Cursor was officially renamed **Grok Build desktop**. SpaceXSI (formerly xAI), part of SpaceX, finished acquiring Cursor in August 2026 and merged the two products under one brand at the end of November.

> If a tutorial online still says "Cursor," that is the Grok Build you are using. The interface, the project files, and the AI sessions are largely the same. The name and icon changed, and the Agent window got a performance pass.

The name "Grok Build" currently points at three different things:

- **Grok Build desktop** — the former Cursor app, a full code editor. This is the one you will use.
- **Grok Build in the terminal** — a command-line tool for developers. You start it by typing `grok`. Designers usually do not need to touch it.
- **Grok Build inside Grok chat** — on grok.com or in the phone app, you describe a site or a small app in conversation. Grok generates it in the chat, can publish it to a `grok.me` domain in one step, and can export it to GitHub.

This guide is about the first one, the desktop app, because it matches ordinary work: open a project, ask in conversation, let the AI change the code, review it, sync to GitHub, and choose a place to publish. It also covers the shared operating logic of Codex (OpenAI) and Antigravity (Google), so you can move between them.

## <a id="five-ideas"></a>Five ideas you need first

Before you touch anything, take these five words as everyday metaphors. They run through almost every AI coding client (Grok Build, Codex, Antigravity, and others). Once they are clear, the later steps stop feeling like magic. A fuller table is in [Core concepts](01-core-concepts.md).

### 1. Repository (repo): your project folder

Think of a repository as a project folder with a spell on it. It holds your files (code, images, design files) and it records every change from the beginning until now. The spell is Git, a version-control system. The repository is the folder Git is managing. After you create a repository on GitHub — a site whose job is to store repositories, a cloud drive for them — your local folder can be linked to it, and changes move both ways.

### 2. Commit: a save point

In a game you save at a critical moment so you can go back. A commit is that save. After the AI changes a batch of files, it makes a commit with one sentence ("adjust the homepage colors"). Later you can always find when the colors changed, and why.

### 3. Push: sync the save to the cloud (GitHub)

A commit lives only on your computer. A push uploads those save points to the GitHub repository, so teammates can see the latest version and a hosting platform can take the latest code live.

### 4. Branch: a draft in a parallel timeline

A branch is a parallel world for the project. You can try a new design or a new feature there without touching the version that is live, usually the `main` branch. When the change is sound, you merge the branch back. If you are working alone and just starting, you can ignore branches and edit `main` directly. AI clients do that by default.

### 5. Deploy: let other people see the result on the web

Deploying publishes the project from your computer or the repository onto a server anyone can open with a URL. For the pages designers usually make — portfolios, visualizations, small tools — the simplest cheap option is GitHub Pages, GitHub's free static hosting. A project that needs a backend or a database fits Vercel or Netlify better.

> Keep this order and you will not get lost: change the file → commit (save) → push (sync to GitHub) → deploy (go live). The button names in Grok Build, Codex, and Antigravity differ. The four steps do not.

## <a id="grok-build-workflow"></a>The full Grok Build workflow

Everything below uses buttons and ordinary language. You do not type a command. Open the Grok Build desktop app and start.

### Step 1: open or create a project and connect GitHub

1. A brand-new project: on the welcome screen, click **New Project** and choose a local folder.
2. A folder you already have: click **Open Folder**.
3. In the sidebar, find **Source Control**. If the project is not under Git yet, you will see **Create Repository** or **Initialize Repository**. Click it. The project starts recording its history.
4. Click **Publish to GitHub**, sign in and authorize, name the repository, choose Public or Private, and confirm. GitHub creates a remote repository and links it to the local project.

### Step 2: describe what you want in ordinary language (Plan mode)

In the chat panel, say what you want in your own words. Specific is better. "Make a nice page" is weaker than: "Make a single-page site, dark background with purple accents, my illustration-portfolio title at the top, a nine-up grid of thumbnails in the middle, click to enlarge, and a clean modern typeface."

- Switch on **Agent** or **Plan** (usually the menu beside the chat box) so the AI writes a plan before it edits. You can see what it intends, then decide whether to continue.
- Drop in a screenshot, a Figma link, or a color image. The AI can read images and will try to match layout and color.
- A vague description is fine. The AI usually asks (for example, "should this adapt to a phone?"). Answer as the questions come.

### Step 3: review the changes (the diff)

When the AI finishes, it does not silently overwrite your files. It shows a diff: green is added, red is deleted or the text before the edit.

- Read the files one by one. Check that it did not touch what you wanted left alone.
- If it is right, click **Accept** or **Keep**. If it is not, click **Reject** and say what is wrong, so it tries again.
- If you cannot tell what a change does, ask in the chat: "What is this change for?" It will explain in plain language.

### Step 4: commit and push (buttons, not commands)

- Go back to **Source Control**. Changed files are listed.
- Write a short commit message ("adjust the portfolio homepage layout"), or let the AI write it. There is often a ✨ button for that.
- Click **Commit**, then **Sync Changes** or **Push**. The changes are on GitHub.

### Step 5: choose how to deploy

| Method | Fits | Character |
|---|---|---|
| GitHub Pages | Front-end portfolios, information graphics, static illustration galleries | Free, tied closely to the GitHub repository, the simplest setup |
| Vercel | A little interaction, or a front-end framework such as React | A generous free allowance, redeploys on every push, fast |
| Netlify | Similar to Vercel, if you prefer forms you can drag through | Also automatic. The settings are more visual, which suits people who do not want to read code |

> How to choose one of the three: a pure display project (portfolio, infographic, illustration gallery) should start with GitHub Pages. If the AI used a front-end framework, or the deploy error says a build is required, Vercel or Netlify usually fixes it in one step.

Finer notes on the platforms:

- [GitHub Pages and the GitHub website are different systems](../notes/2026-04-18-github-pages-vs-the-github-website.md)
- [A designer portfolio with GitHub Pages and Astro](../notes/2026-04-19-github-pages-and-astro.md)
- [Vercel: automatic deploy and a custom domain](../notes/2026-04-21-vercel-deploy-and-custom-domain.md)
- [Netlify and Decap CMS for a visual editor](../notes/2026-04-20-netlify-and-decap-cms.md)
- [Zhijiu: three things to do to images before a page goes live](../notes/2026-12-07-zhijiu-three-things-before-images-go-live.md) — a student case: file size, Chinese filenames that 404, and checking paths before you change hosts
- [Speed up GitHub Pages images with Alibaba Cloud OSS](../notes/2026-12-07-aliyun-oss-for-github-pages-images.md) — the page stays on GitHub Pages; the images are copied to a public bucket in Hangzhou

### GitHub Pages, step by step

1. Open the repository page (in Grok Build, **View on GitHub**, or go to `github.com/your-username/repository` in the browser).
2. Click **Settings**.
3. In the left menu, open **Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, and the folder `/ (root)` or `/docs`, depending on where the page files live. Click **Save**.
5. Wait 1–3 minutes and refresh. A green notice and a URL appear, shaped like `https://your-username.github.io/repository`. That is the live site.

### How to update the site after it is live

The update is the same as the first deploy. You do not set it up again. In Grok Build, ask the AI to change the content, review, commit, and push to GitHub. GitHub Pages, Vercel, and Netlify rebuild when they see a new push. It usually shows up in seconds to a few minutes. You do not press "redeploy" yourself.

## <a id="other-clients"></a>What carries over to other AI coding clients

Codex (OpenAI) and Antigravity (Google) are the other two mainstream AI coding tools. They share Grok Build's underlying loop. Learn one, and the other two are mostly the same moves in a different skin.

### The shared loop

Whatever the product, almost every AI coding client follows the same cycle:

1. **Describe.** Say, in ordinary language, the result or the change you want.
2. **Plan.** The AI tells you what it intends (some tools list the steps first). You can correct the direction here.
3. **Review.** After it runs, look at which files changed and what they became (the diff).
4. **Run it through.** If it is right, let it finish and commit.
5. **Check.** Open the local preview or the live URL and see whether the result is what you meant.

> Hold those five steps and you can find the matching buttons in a new tool within about five minutes.

### Codex (OpenAI)

- Codex has a web version inside ChatGPT and a command-line version (Codex CLI). Designers should prefer the web version or the editor plugin, and stay away from the bare command line.
- Its strength is reading the whole project before it edits. It scans the files, understands the structure, then decides how to change it. That suits a wide change or a project with many files.
- Before each step, Codex usually asks for approval inside the permission boundary you set (network access, running commands). Start conservative. Loosen it once you know the tool.
- If you already have Grok Build or Claude Code settings, Codex can import that project configuration instead of making you set it up again.

### Antigravity (Google)

- Antigravity is agent-first. You do not edit line by line. You hand a task to one or more AI agents and let them work. You are closer to a project manager: assign the work, check the result.
- It has an Agent Manager, so you can watch several tasks at once. Useful when you have several independent small jobs.
- One trait that suits designers: the agent opens a built-in browser and screenshots the page to check it. That is a visual review built in, so you refresh less often by hand.
- It is free for individuals, with a weekly task allowance. Use it on the work that matters. It is a poor fit for a large number of tiny experiments.

### The three side by side

| | Grok Build | Codex | Antigravity |
|---|---|---|---|
| From | SpaceXSI (formerly xAI; Cursor is part of it) | OpenAI | Google |
| How you work | Chat inside the editor, plus project management in one place | Web, editor plugin, or command line | Its own desktop app, plus an IDE and a command line |
| For a beginner | The friendliest interface | The web version is friendly | More concepts to absorb |
| Distinctive ability | Edit and publish to GitHub in one place | Strong at understanding the whole project | Several agents at once, plus an automatic visual check in the browser |

## <a id="for-designers"></a>Practical advice for designers

### How to write a request that works

- Use visual language, not technical language. "More space between the cards, and a stronger contrast in type size" matches your eye better than "adjust the padding and font-weight."
- Change one kind of problem at a time. Layout, then color, then type. Separate requests are easier to check in the diff.
- Use a reference image. Drop in a screenshot, a Pinterest image, or a Figma frame and say "follow this image's proportions." That is more precise than words alone.

### Images and assets

- Put illustrations, icons, and font files in one folder in the project (`assets/` or `images/`) and tell the AI to reference that folder. Otherwise images disappear after deploy.
- Watch file size. Uploading the original high-resolution file makes the site slow. Ask the AI to compress a batch, or convert to a web format such as WebP. One student project took a 130MB bird guide under 10MB. See [Zhijiu: three things to do to images before a page goes live](../notes/2026-12-07-zhijiu-three-things-before-images-go-live.md).
- If an information graphic uses live data, the data file has to be in the repository too. Otherwise the chart is blank after deploy.

### How to iterate on the look

- Preview locally, then push. Most clients can open a local preview (**Preview** or **Run**). Look at it locally, and commit only when you are satisfied.
- If the direction is wrong, say "try another direction." "This feels wrong. Try something quieter / more energetic" is often faster than picking at details.
- Keep a stable branch. When a version is good, ask the AI to save it on a new branch, so later experiments do not lose it.

## <a id="safety"></a>Safety, and the usual traps

- **Public or private.** When you create the GitHub repository, choose `Private` or `Public` on purpose. Client material and unpublished commercial design belong in a private repository. A GitHub Pages site is publicly reachable. On a free account, a private repository cannot use Pages by default. Use a private deploy on Vercel or Netlify instead.
- **Do not write keys and passwords into the code.** If the project calls a paid API (maps, an AI service), do not put the key in a file and push it. Once it is in a public repository, it is public. Tell the AI to use environment variables or the host's secret store: "Do not write this key into the code. Use an environment variable."
- **Watch privacy terms when they change.** In July, researchers found that one version of the Grok Build terminal tool uploaded an entire code repository to the cloud. The vendor later turned that behavior off. If a key was ever in the project, even if you deleted it, generate a new one in that service ("rotate the key"). The old key may still work.
- **A merge conflict is not an emergency.** If you and someone else changed the same place in the same file, the push says Conflict. You do not have to edit the code by hand. Screenshot the message and tell the AI: "Resolve this conflict, and keep my side."
- **A blank page or a 404 after deploy.** The usual cause is a wrong path (GitHub Pages pointed at the wrong branch or folder), or an image referenced with an absolute path on your computer instead of a path inside the project. A Chinese image filename such as `灰喜鹊.png` also 404s on GitHub Pages. Rename it to English or pinyin before you go live, and change the path in the page at the same time. The student record is [Zhijiu: three things to do to images before a page goes live](../notes/2026-12-07-zhijiu-three-things-before-images-go-live.md). Send the screenshot and the error to the AI and say "the site will not open after deploy / it is blank. Look at why." It can usually find the cause quickly.

## <a id="glossary"></a>Appendix: a short glossary

| Term | In one sentence |
|---|---|
| Repository / Repo | A project folder under Git, able to record its history |
| Commit | A named save point for the current changes |
| Push | Upload local save points to GitHub |
| Pull / Sync | Download the latest cloud changes |
| Branch | A parallel draft that does not touch the main version |
| Merge | Bring a branch's changes back into the main line |
| Deploy | Publish the project so anyone can open it at a URL |
| Diff | A view that highlights what changed |
| Conflict | The same passage was edited by more than one side |
| API Key | The password that proves identity when you call a paid service. Do not publish it |
| Environment Variable | A place for keys and other secrets, outside the code |
| Agent | An AI assistant that can understand a task and carry out several steps |

---

*A designer's beginner guide · Grok Build and AI coding clients · compiled December 2026*
