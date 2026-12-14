> [中文](../../notes/2026-04-19%E7%94%A8%20GitHub%20Pages%20%2B%20Astro%20%E6%90%AD%E5%BB%BA%E8%AE%BE%E8%AE%A1%E5%B8%88%E4%BD%9C%E5%93%81%E9%9B%86%E7%BD%91.html) · English

# 2026-04-19 · A designer portfolio with GitHub Pages and Astro

> This tutorial is for design students who have not programmed before. You do not need to understand code. Follow the steps. The whole thing takes about 3–4 hours. At the end you have a free portfolio site you can change, and keep, for as long as you want.

---

## What you will have

- A portfolio site at `your-username.github.io/portfolio/`
- A working skeleton: navigation, home page, and a project page
- A first project page with images and text
- A three-line update, every time you change something after that

**What it looks like:** a fixed navigation bar, a warm off-white background, a serif for the body, and a restrained editorial tone.

---

## Before you start

- A Mac (this tutorial is written for macOS)
- A GitHub account (if you do not have one, register at github.com; it is free)
- Visual Studio Code installed (VS Code for short; the download is free)
- A stable network connection

---

## Chapter 1: Get the tools ready

### 1.1 Check Node.js

Open **Terminal** (on a Mac, press `Cmd+Space`, type "Terminal", and press Return), then type:

```bash
node -v
```

If it prints `v22.x.x` or higher, skip to 1.2.

If the version is below 22, or the message is `command not found`, install or upgrade Node.js:

1. Open a browser and go to `https://nodejs.org`
2. Download the version marked **LTS** (long-term support)
3. Double-click the installer and click Continue until it finishes
4. Close Terminal, open it again, and run `node -v` to confirm the version

> **Tip.** Terminal is where you talk to the computer. Type one command, press Return, and wait until it finishes before you type the next one. Do not paste several commands in at once.

### 1.2 Check Git

```bash
git -v
```

A version number means you are fine. If it says Git is not installed, follow the prompt and install the Xcode Command Line Tools.

### 1.3 Register the `code` command in VS Code

After VS Code is installed, Terminal still needs to know the `code` command:

1. Open VS Code
2. Press `Cmd+Shift+P` (all three keys at once)
3. In the search box that appears, type: `Shell Command`
4. Choose **Shell Command: Install 'code' command in PATH**
5. Run it, and enter your Mac password when asked

> **Warning.** Do this inside VS Code. Do not type that menu name into Terminal.

When it finishes, **close the current Terminal window and open a new one.** The new environment variables only apply to a fresh window.

---

## Chapter 2: Create the GitHub repository

### 2.1 A new repository

1. Sign in to GitHub. Click the `+` at the top right, then **New repository**
2. Repository name: `portfolio`
3. Set it to **Public** (the free tier of GitHub Pages needs a public repository)
4. Do **not** tick any of the initialization options (leave README, .gitignore, and License unchecked)
5. Click **Create repository**

You will land on an empty repository page. Leave it. The project gets created on your computer next.

---

## Chapter 3: Create the Astro project

### 3.1 A folder for projects

In Terminal:

```bash
mkdir -p ~/Projects
cd ~/Projects
```

> **Tip.** `~` is your home directory (`/Users/your-username/`). Keep development projects in `~/Projects/`, so they do not end up on the Desktop or in Downloads.

### 3.2 Create the Astro project

```bash
npm create astro@latest portfolio
```

That command starts a short questionnaire. Answer it like this:

| Question | Choose |
|------|------|
| How would you like to start? | **Empty** |
| Install dependencies? | **Yes** |
| Do you plan to write TypeScript? | **Yes** |
| How strict? | **Strict** |
| Initialize a new git repository? | **Yes** |

Wait for the install to finish. When you see the welcome message from Houston, the astronaut, it worked.

> **A common error.** If you see `Dependencies failed to install`, the project skeleton is already there. Only the packages failed to install. Continue, and install them by hand in the next step.

### 3.3 Enter the project and install dependencies

```bash
cd ~/Projects/portfolio
npm install
```

> **A common error.** If you see `cd: no such file or directory`, the folder was created under a different name. Run `ls ~/Projects/` to see the real name, then `cd` into that folder.

If `npm install` fails because of the network, switch to a mirror in China and try again:

```bash
npm config set registry https://registry.npmmirror.com
npm install
```

### 3.4 Start the dev server

```bash
npm run dev
```

Success looks like this:

```
astro  v6.x.x ready in XXX ms

  Local    http://localhost:4321/
```

Open `http://localhost:4321` in a browser. If a page appears, the environment is working.

Press `Ctrl+C` to stop the server, and continue with the configuration.

---

## Chapter 4: Install the plugins you need

From the project folder, run these one at a time:

```bash
npx astro add mdx
```

When it asks Continue?, type `y` and press Return.

```bash
npx astro add sitemap
```

Type `y` and press Return again.

```bash
npm install @fontsource/eb-garamond @fontsource/inter
```

When the install finishes, open the project in VS Code:

```bash
code .
```

VS Code opens the whole portfolio folder. The file tree on the left lists every file.

> **Tip.** From here on, use the **integrated terminal** at the bottom of VS Code (open it with `` Ctrl+` ``). You do not need to switch back to the system Terminal.

---

## Chapter 5: Build the folder structure

In the VS Code integrated terminal:

```bash
mkdir -p src/content/projects src/content/themes src/content/writings
mkdir -p src/components/narrative src/components/viz src/components/layout
mkdir -p src/layouts src/styles
```

The file tree on the left should now show those folders.

---

## Chapter 6: Configure Astro

Open `astro.config.mjs` and replace its contents with the following. Change `YOUR-USERNAME` to your GitHub username:

```javascript
// @ts-check
import { defineConfig } from 'astro/config';
import mdx from '@astrojs/mdx';
import sitemap from '@astrojs/sitemap';

export default defineConfig({
  site: 'https://YOUR-USERNAME.github.io',
  base: '/portfolio',
  integrations: [mdx(), sitemap()],
});
```

> **Important.** The line `base: '/portfolio'` must match the repository name exactly. If the repository is called `portfolio`, the value is `/portfolio`. This setting changes both the local preview path and the path of the live site.

---

## Chapter 7: Build the design system

### 7.1 Global styles

In `src/styles/`, create `global.css` and paste this:

```css
@import '@fontsource/eb-garamond/400.css';
@import '@fontsource/eb-garamond/400-italic.css';
@import '@fontsource/eb-garamond/600.css';
@import '@fontsource/inter/400.css';
@import '@fontsource/inter/600.css';

:root {
  /* Color */
  --color-bg: #FAFAF7;
  --color-text: #1A1A1A;
  --color-text-secondary: #6B6B6B;
  --color-divider: #E5E3DD;
  --color-accent: #2B2620;

  /* Type */
  --font-serif: 'EB Garamond', Georgia, serif;
  --font-sans: 'Inter', system-ui, sans-serif;

  /* Type scale (modular scale 1.25) */
  --text-sm:   0.875rem;
  --text-base: 1.125rem;
  --text-lg:   1.375rem;
  --text-xl:   1.75rem;
  --text-2xl:  2.25rem;
  --text-3xl:  2.8125rem;
  --text-4xl:  3.5rem;

  /* Spacing (based on 8px) */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;
  --space-5: 2rem;
  --space-6: 3rem;
  --space-7: 4rem;
  --space-8: 6rem;
  --space-9: 8rem;

  /* Layout */
  --measure:   42rem;
  --container: 80rem;

  /* Line height */
  --leading-tight:  1.2;
  --leading-normal: 1.6;
  --leading-loose:  1.8;
}

*, *::before, *::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-serif);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  -webkit-font-smoothing: antialiased;
}

a {
  color: var(--color-accent);
  text-decoration: none;
  border-bottom: 1px solid currentColor;
  transition: opacity 0.2s ease;
}

a:hover { opacity: 0.6; }

img {
  max-width: 100%;
  height: auto;
  display: block;
}

h1, h2, h3, h4 {
  line-height: var(--leading-tight);
  font-weight: 600;
}
```

### 7.2 The base layout

In `src/layouts/`, create `BaseLayout.astro`:

```astro
---
interface Props {
  title: string;
  description?: string;
}
const { title, description = '' } = Astro.props;
---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{title}</title>
  {description && <meta name="description" content={description} />}
</head>
<body>
  <slot name="nav" />
  <slot />
</body>
</html>

<style is:global>
  @import '../styles/global.css';
</style>
```

### 7.3 The navigation component

In `src/components/layout/`, create `SiteNav.astro`:

```astro
---
const navItems = [
  { href: '/', label: 'Works' },
  { href: '/themes', label: 'Themes' },
  { href: '/writing', label: 'Writing' },
  { href: '/about', label: 'About' },
];

const currentPath = Astro.url.pathname;
---

<header class="site-header">
  <nav class="site-nav">
    <a href="/" class="brand">Your Name</a>
    <ul class="nav-list">
      {navItems.map(item => (
        <li>
          <a href={item.href} class:list={['nav-link', { active: currentPath === item.href }]}>
            {item.label}
          </a>
        </li>
      ))}
    </ul>
  </nav>
</header>

<style>
  .site-header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: var(--color-bg);
    border-bottom: 1px solid var(--color-divider);
  }
  .site-nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    max-width: var(--container);
    margin: 0 auto;
    padding: var(--space-3) var(--space-5);
  }
  .brand {
    font-family: var(--font-sans);
    font-size: var(--text-sm);
    font-weight: 600;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    border: none;
    color: var(--color-text);
  }
  .nav-list {
    display: flex;
    gap: var(--space-5);
    list-style: none;
    margin: 0;
    padding: 0;
  }
  .nav-link {
    font-family: var(--font-sans);
    font-size: var(--text-sm);
    color: var(--color-text-secondary);
    border: none;
  }
  .nav-link:hover,
  .nav-link.active {
    color: var(--color-text);
    opacity: 1;
  }
</style>
```

Change `Your Name` to your real name, or the English name you use in public.

### 7.4 The home page

Open `src/pages/index.astro`, select everything, delete it, and paste:

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import SiteNav from '../components/layout/SiteNav.astro';
---

<BaseLayout title="Portfolio">
  <SiteNav slot="nav" />
  <main class="home">
    <section class="intro">
      <h1>Write the one sentence you most want to say.</h1>
      <p class="lede">Add two or three sentences here: who you are, what you care about, and what you are exploring.</p>
    </section>
  </main>
</BaseLayout>

<style>
  .home {
    max-width: var(--container);
    margin: 0 auto;
    padding: var(--space-8) var(--space-5);
  }
  .intro {
    max-width: var(--measure);
  }
  .intro h1 {
    font-size: var(--text-3xl);
    margin: 0 0 var(--space-4);
  }
  .lede {
    font-size: var(--text-lg);
    color: var(--color-text-secondary);
    margin: 0;
  }
</style>
```

### 7.5 Preview it

```bash
npm run dev
```

Open `http://localhost:4321/portfolio`. You should see a home page with a navigation bar.

> **The local address.** Because `base: '/portfolio'` is set, the local preview is `localhost:4321/portfolio`, not `localhost:4321`. That is expected.

---

## Chapter 8: Define the content model

### 8.1 The content config file

Under `src/`, create `content.config.ts`. It belongs in `src/`, not in `src/content/`:

```typescript
import { defineCollection, z } from 'astro:content';
import { glob } from 'astro/loaders';

const projects = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/projects' }),
  schema: z.object({
    title: z.string(),
    year: z.number(),
    medium: z.string(),
    themes: z.array(z.string()),
    cover: z.string(),
    summary: z.string(),
    collaborators: z.array(z.string()).optional(),
    featured: z.boolean().default(false),
  }),
});

const themes = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/themes' }),
  schema: z.object({
    title: z.string(),
    slug: z.string(),
    tagline: z.string(),
  }),
});

export const collections = { projects, themes };
```

> **An Astro v6 change that matters.** In Astro v6 the content config must live at `src/content.config.ts`, not at the old path `src/content/config.ts`. The wrong location produces a `Content config not loaded` warning, and the project page returns 404.

---

## Chapter 9: Create the first project page

### 9.1 Prepare the images

Create an image folder under `public/`:

```bash
mkdir -p public/images/projects/my-project
```

Copy the project images into that folder. Name them by role:

```
cover.jpg      ← cover image
hero.jpg       ← the large image at the top of the project page
process-1.jpg  ← process image 1
final.jpg      ← the finished piece
```

> **A serious trap with image paths.** Capitalization and the extension must match the file exactly. `hero.jpg` and `hero.JPG` are different files. `.jpg` and `.png` are not interchangeable. If an image shows as broken, run `ls public/images/projects/my-project/` and read the real filenames.

> **The path prefix.** Because `base: '/portfolio'` is set, an image path inside MDX needs the `/portfolio` prefix. The correct path is `/portfolio/images/projects/my-project/hero.jpg`, not `/images/projects/my-project/hero.jpg`.

### 9.2 The project MDX file

In `src/content/projects/`, create `my-project.mdx`. The filename becomes the path in the URL. Use lowercase English and hyphens:

```mdx
---
title: Project title
year: 2025
medium: Product design / interactive prototype
themes: [theme-one]
cover: /portfolio/images/projects/my-project/cover.jpg
summary: One or two sentences on the question this project answers.
featured: true
---

![Project hero](/portfolio/images/projects/my-project/hero.jpg)

## The core question

Write the background of the project and the core challenge you faced.

## Decision 1: name the decision in the heading

Explain why you made this choice, and what you gave up.

![Caption](/portfolio/images/projects/my-project/process-1.jpg)

## The finished work

![The finished piece](/portfolio/images/projects/my-project/final.jpg)

## Reflection

What did this project teach you?
```

### 9.3 The project-page route

In `src/pages/`, create a `projects/` folder, and inside it create `[slug].astro`:

```astro
---
import { getCollection, render } from 'astro:content';
import BaseLayout from '../../layouts/BaseLayout.astro';
import SiteNav from '../../components/layout/SiteNav.astro';

export async function getStaticPaths() {
  const projects = await getCollection('projects');
  return projects.map(project => ({
    params: { slug: project.id },
    props: { project },
  }));
}

const { project } = Astro.props;
const { Content } = await render(project);
---

<BaseLayout title={project.data.title}>
  <SiteNav slot="nav" />
  <main class="project">

    <header class="project-hero">
      <h1>{project.data.title}</h1>
      <p class="summary">{project.data.summary}</p>
    </header>

    <div class="project-meta">
      <dl>
        <dt>Year</dt><dd>{project.data.year}</dd>
        <dt>Medium</dt><dd>{project.data.medium}</dd>
      </dl>
    </div>

    <div class="project-body">
      <Content />
    </div>

  </main>
</BaseLayout>

<style>
  .project {
    max-width: var(--container);
    margin: 0 auto;
    padding: 0 var(--space-5) var(--space-9);
  }
  .project-hero {
    max-width: var(--measure);
    padding: var(--space-8) 0 var(--space-6);
    border-bottom: 1px solid var(--color-divider);
    margin-bottom: var(--space-6);
  }
  .project-hero h1 {
    font-size: var(--text-3xl);
    margin: 0 0 var(--space-4);
  }
  .summary {
    font-size: var(--text-lg);
    color: var(--color-text-secondary);
    margin: 0;
  }
  .project-meta {
    margin-bottom: var(--space-7);
  }
  .project-meta dl {
    display: grid;
    grid-template-columns: auto 1fr;
    gap: var(--space-2) var(--space-4);
    font-family: var(--font-sans);
    font-size: var(--text-sm);
    max-width: 20rem;
  }
  .project-meta dt {
    color: var(--color-text-secondary);
  }
  .project-body {
    max-width: var(--measure);
  }
  .project-body h2 {
    font-size: var(--text-xl);
    margin-top: var(--space-7);
    margin-bottom: var(--space-4);
    padding-top: var(--space-6);
    border-top: 1px solid var(--color-divider);
  }
  .project-body p {
    margin: 0 0 var(--space-4);
  }
</style>
```

> **Two Astro v6 changes that differ from older tutorials:**
> 1. Import `render` on its own from `astro:content`
> 2. Build the route parameter from `project.id`, not `project.slug`

### 9.4 Preview the project page

With the dev server running, open:

```
http://localhost:4321/portfolio/projects/my-project
```

(Replace `my-project` with your MDX filename, without the `.mdx` suffix.)

If you get a 404, check these first:

1. `src/content.config.ts` is directly under `src/` (not under `src/content/`)
2. The terminal is not showing a `Content config not loaded` warning
3. If the warning is there, clear the cache and restart with `rm -rf .astro && npm run dev`

---

## Chapter 10: Deploy to GitHub Pages

### 10.1 Get a GitHub personal access token

GitHub will not accept your password for git operations. You use a token in place of the password:

1. Sign in to GitHub. Click your avatar at the top right, then **Settings**
2. Scroll the left sidebar to the bottom, then **Developer settings**
3. **Personal access tokens**, then **Tokens (classic)**
4. **Generate new token (classic)**
5. Fill in:
   - Note: `portfolio-deploy`
   - Expiration: 90 days
   - Tick both scopes: **`repo`** and **`workflow`**
6. Click **Generate token**
7. **Copy the token immediately** (it starts with `ghp_`). Once you leave the page, you cannot see it again.

> **Tick both scopes.** `repo` is what lets you push code. `workflow` is what lets you push the GitHub Actions config file. Leave either one out and the push fails.

### 10.2 The deploy config file

In the project root, create `.github/workflows/deploy.yml`:

```bash
mkdir -p .github/workflows
```

Then, in VS Code, create `.github/workflows/deploy.yml` and paste:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Install, build, and upload
        uses: withastro/action@v3
        with:
          node-version: 22

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

> **The Node version has to be set.** Astro v6 needs Node.js 22 or newer. GitHub Actions defaults to Node 20, and the build fails. Pass `node-version: 22` into `withastro/action`.

### 10.3 Push to GitHub

```bash
git add .
git commit -m "Initial portfolio setup"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git push -u origin main
```

The push asks for a username and a password:

- Username: your GitHub username
- Password: **paste the token you just copied** (not your GitHub login password)

> **Save the token in the keychain.** After a successful push, run this once. Later pushes will not ask for the token:
> ```bash
> git config --global credential.helper osxkeychain
> ```

### 10.4 Turn on Pages in GitHub

1. Open your repository on GitHub
2. Click the **Settings** tab at the top
3. In the left menu, find **Pages**
4. Under Source, choose **GitHub Actions**
5. Save

### 10.5 See whether the deploy worked

Open the **Actions** tab on the repository and look at the latest workflow:

- A yellow spinner means it is still deploying. Wait.
- A green check means the deploy succeeded.
- A red cross means it failed. Open it and read the error.

After a successful deploy, open:

```
https://YOUR-USERNAME.github.io/portfolio/
```

---

## Chapter 11: The everyday update

Once the site is live, an update is three commands:

```bash
git add .
git commit -m "short note on what you changed"
git push
```

About 30–60 seconds later, GitHub deploys again and the live page updates on its own.

**Add a project.** Create an MDX file in `src/content/projects/`, put the images in `public/images/projects/new-project-name/`, and push.

**Change the words.** Edit the file in VS Code, save with `Cmd+S`, and push.

---

## Errors, looked up quickly

### Error: `cd: no such file or directory`

**Cause:** The path is wrong, or the previous command did not finish cleanly.
**Fix:** Run `ls` to see what is in the current directory, and confirm the folder you want exists.

### Error: `npm error ENOENT: Could not read package.json`

**Cause:** The npm command ran in the wrong directory.
**Fix:** The prompt should end in `portfolio %`, which means you are inside the project. Get there with `cd ~/Projects/portfolio`.

### Error: `Content config not loaded` (a yellow warning)

**Cause:** `content.config.ts` is in the wrong place.
**Fix:** The file must be `src/content.config.ts` (not `src/content/config.ts`). If the location is already right and the warning remains, clear the cache with `rm -rf .astro && npm run dev`.

### Error: `Missing parameter: slug`

**Cause:** Astro v6 changed how route parameters are generated.
**Fix:** In `[slug].astro`, change `project.slug` to `project.id`.

### Error: `project.render is not a function`

**Cause:** Astro v6 changed the render API.
**Fix:** At the top of the file, use `import { getCollection, render } from 'astro:content'`, and change `project.render()` to `render(project)`.

### Error: an image shows the broken-image icon

**Cause 1:** The filename or the extension does not match (`.jpg` was written as `.png`).
**Fix:** Run `ls public/images/projects/my-project/` and compare each real filename with the path written in the MDX.

**Cause 2:** The `/portfolio` prefix is missing.
**Fix:** Change the image path in the MDX to `/portfolio/images/projects/my-project/image.jpg`.

### Error: GitHub Actions fails with `Node.js v20 is not supported`

**Cause:** The default Node version on GitHub Actions is too old. Astro v6 needs Node 22 or newer.
**Fix:** In `deploy.yml`, on the `withastro/action` step, add `node-version: 22`.

### Error: `remote: Invalid username or token`

**Cause:** GitHub will not accept your password. It needs a personal access token.
**Fix:** Generate a token by the steps in Chapter 10, and paste the token into the password field when you push.

### Error: `refusing to allow a Personal Access Token to create or update workflow`

**Cause:** The token was created without the `workflow` scope.
**Fix:** Generate a new token, and tick both `repo` and `workflow`.

---

## What to do next

You now have a skeleton that runs. In this order:

1. **Put real content in.** Replace the placeholder sentences with your own home-page statement and project writing.
2. **Add project cards on the home page,** so a visitor can click through to each project.
3. **Make an About page,** with a short introduction and a way to contact you.
4. **Add more projects.** One MDX file per project.
5. **Attach a custom domain.** Buy a domain (about ¥70 a year) and bind it in the GitHub Pages settings.
6. **Add a visual editor.** Install Decap CMS and manage the content through a form in the browser, without editing code.

---

## Appendix: the file tree

When this tutorial is finished, the project looks like this:

```
portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml          ← GitHub's automatic deploy config
├── public/
│   └── images/
│       └── projects/
│           └── my-project/     ← project images go here
├── src/
│   ├── components/
│   │   └── layout/
│   │       └── SiteNav.astro   ← the navigation bar
│   ├── content/
│   │   └── projects/
│   │       └── my-project.mdx  ← the project content file
│   ├── content.config.ts       ← the content model (under src/)
│   ├── layouts/
│   │   └── BaseLayout.astro    ← the page skeleton
│   ├── pages/
│   │   ├── index.astro         ← the home page
│   │   └── projects/
│   │       └── [slug].astro    ← the project-page route
│   └── styles/
│       └── global.css          ← the design system
├── astro.config.mjs            ← Astro config
├── content.config.ts           ← a copy of the content model (in the project root)
└── package.json
```
