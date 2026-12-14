> [中文](../../notes/2026-04-20-%E7%94%A8%20Netlify%20%2B%20Decap%20CMS%20%E4%B8%BA%E8%AE%BE%E8%AE%A1%E5%B8%88%E4%BD%9C%E5%93%81%E9%9B%86%E6%B7%BB%E5%8A%A0%E5%8F%AF%E8%A7%86%E5%8C%96%E5%86%85%E5%AE%B9%E7%AE%A1%E7%90%86.html) · English

# Add a visual content manager to a designer's portfolio with Netlify + Decap CMS

> This tutorial is for a designer who already has a basic Astro portfolio running. When you finish, you edit project content and upload images from a form in the browser. You do not open VS Code, and you do not write code to do it.
>
> **Prerequisite:** an Astro portfolio project already hosted on GitHub.

---

## What you end up with

- A portfolio site deployed on Netlify (free)
- A CMS admin you can log into from any browser (`your-domain/admin/`)
- Create, edit, and delete project content in the admin. Saving publishes it
- Images uploaded into the GitHub repository, with enough room

**What changes in the workflow:**

| Action | Before | After |
|------|------|------|
| Add a new project | Write an MDX file in VS Code | Fill in a form in the browser |
| Upload an image | A terminal command + git push | Drag it into the CMS media library |
| Edit content | Edit the file in VS Code | Edit it in the browser |
| Publish an update | git add / commit / push | Click the Publish button |

---

## Chapter 1: Move the site to Netlify

### 1.1 Sign up for Netlify

Open `https://netlify.com`, click **Sign up**, choose **Sign up with GitHub**, and log in with your GitHub account.

> **💡 Why move to Netlify:** Decap CMS needs Netlify Identity as the login system, and Git Gateway as the channel that writes to GitHub. Both are specific to Netlify. GitHub Pages does not have them. After the move, the GitHub repository itself stays as it is. Only the deploy platform changes.

### 1.2 Import your GitHub repository

After login, click **Add new site** → **Import an existing project** → **GitHub**. Authorize Netlify to access your repositories, find the `portfolio` repository, and select it.

Fill in the build settings:

| Field | What to enter |
|------|---------|
| Branch to deploy | `main` |
| Build command | `npm run build` |
| Publish directory | `dist` |

Click **Deploy site**, and wait 1–2 minutes.

> **⚠️ About the base path:** if `astro.config.mjs` contains the line `base: '/portfolio'`, **delete it**. Netlify hosts from the root path `/`. It does not need a subpath prefix. After you delete it, save with `Cmd+S`, and push once more.

### 1.3 Confirm the deploy worked

Netlify assigns a random domain, for example `snazzy-fox-123.netlify.app`. Open it and confirm that both the styles and the content show up.

> **⚠️ If the styles are missing:** the page content shows, but there is no styling. That is almost always the `base` path. Check `astro.config.mjs` and confirm there is no `base` field. Image paths should not carry a `/portfolio/` prefix either.

---

## Chapter 2: Turn on Netlify Identity and Git Gateway

These two are the base the CMS runs on. **Identity** is your login. **Git Gateway** is what lets the CMS write content back to the GitHub repository.

### 2.1 Find the Identity settings

In the Netlify admin, open your site → **Project configuration** → find **Identity** in the left menu → click **Enable Identity**.

> **💡 If you cannot find it in the UI:** Netlify redesigns the interface from time to time. If there is no Integrations tab, open `app.netlify.com/projects/your-project-name/configuration/identity` directly.

### 2.2 Set registration to invite only

After Identity is on, find **Registration preferences**, click **Configure**, and change Registration to **Invite only**.

> **⚠️ It has to be Invite only:** the default is Open (anyone can register). That means a stranger can log into your CMS admin and edit content. After Invite only, only an email you invite can register.

### 2.3 Turn on Git Gateway

On the same Identity settings page, find **Git Gateway** and click **Enable Git Gateway**.

When it is on, you see:
- Repository: `https://github.com/your-username/portfolio`
- GitHub API access token: `****` (configured automatically)

> **⚠️ Git Gateway is required:** without it, you can log into the CMS admin and still be unable to save anything. Its job is to run the git commit for you, and push what you edited in the browser to GitHub.

---

## Chapter 3: Add the CMS admin files

Two files in the project tell the CMS admin what to show and which content it manages.

### 3.1 Create the admin directory

In the terminal:

```bash
mkdir -p public/admin
```

### 3.2 Create `public/admin/index.html`

This is the entry page for the CMS admin:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portfolio CMS</title>
</head>
<body>
  <script src="https://identity.netlify.com/v1/netlify-identity-widget.js"></script>
  <script src="https://unpkg.com/decap-cms@^3.0.0/dist/decap-cms.js"></script>
</body>
</html>
```

> **⚠️ Both scripts have to be there:** the first is the Netlify Identity login dialog. The second is the CMS itself. Without the first, an invite link opens and never shows the dialog for setting a password.

### 3.3 Create `public/admin/config.yml`

This is the CMS config. It defines which content can be edited in the admin.

The Chinese edition of this note uses `locale: zh_Hans` and Chinese labels (`项目`, `标题`, `年份`, `媒介`, `主题`, `封面图路径`, `一句话简介`, `精选项目`, `正文内容`), because that is what the author's CMS shows. This English edition sets `locale: en` and English labels, so the admin matches the steps below. The `name:` keys stay in English, as they already are.

```yaml
backend:
  name: git-gateway
  branch: main

media_folder: public/images/projects
public_folder: /images/projects

locale: en

collections:
  - name: projects
    label: Projects
    label_singular: Project
    folder: src/content/projects
    create: true
    extension: mdx
    format: frontmatter
    fields:
      - { label: Title, name: title, widget: string }
      - { label: Year, name: year, widget: number }
      - { label: Medium, name: medium, widget: string }
      - label: Themes
        name: themes
        widget: list
        default: []
      - { label: Cover image path, name: cover, widget: string }
      - { label: One-line summary, name: summary, widget: text }
      - { label: Featured, name: featured, widget: boolean, default: false }
      - { label: Body, name: body, widget: markdown }
```

**What the important fields mean:**

- `media_folder`: where an uploaded image is stored in the GitHub repository
- `public_folder`: the path prefix used when the page refers to an image
- `folder`: where project MDX files live. It has to match your real directory
- `locale: en`: the CMS interface is shown in English

> **💡 Custom fields:** if a project has extra fields (a collaborator, a publication channel), keep adding them under `fields`. Common widget types: `string` (one line), `text` (several lines), `number`, `boolean` (a switch), `markdown` (rich text), `image` (upload), `list`.

### 3.4 Add the login callback script to BaseLayout

Open `src/layouts/BaseLayout.astro` and add this before the `</body>` tag:

```astro
<script>
  if (window.netlifyIdentity) {
    window.netlifyIdentity.on("init", user => {
      if (!user) {
        window.netlifyIdentity.on("login", () => {
          document.location.href = "/admin/";
        });
      }
    });
  }
</script>
```

> **💡 What this script does:** after you click the link in the invite email and set a password, you land in the CMS admin, not stuck on the home page.

---

## Chapter 4: Push, and let it deploy

Push all the new files to GitHub:

```bash
git add .
git commit -m "Add: Decap CMS with Netlify Identity"
git push
```

Wait for Netlify to redeploy on its own (about 1–2 minutes).

> **⚠️ If the push is rejected:** a message of `fetch first` or `rejected` means the remote has commits your local copy does not (usually content the CMS committed on its own). Run `git pull --rebase origin main`, then `git push` again.

---

## Chapter 5: Invite yourself to log in

### 5.1 Send the invite

Back in the Netlify admin, open **Project configuration** → **Identity**, find **Invite users**, enter your own email, and send the invite.

### 5.2 Accept the invite and set a password

Check email for a message titled **"You've been invited to join..."**, and click the **Accept the invite** link.

> **⚠️ The link opens a page with no dialog:** the CMS had not finished deploying yet. After the Netlify deploy succeeds, edit the link from the email by hand and open it again:
>
> Original link: `your-domain/#invite_token=xxxxx`
>
> Change it to: `your-domain/admin/#invite_token=xxxxx`
>
> Add `/admin/` in front of `#`. The CMS page then handles the token, and the set-password dialog appears.

After the password is set, open `your-domain/admin/` and log in with the email and password.

---

## Chapter 6: Day-to-day use

The labels below match `locale: en` in the config above.

### 6.1 Open the admin

Go directly to: `https://your-domain/admin/`

Log in with the email and password you set.

### 6.2 Create a project

1. Click the **Projects** collection on the left
2. Click **New Project** at the top right
3. Fill in the fields:
   - **Title:** the project name
   - **Year:** a number, for example 2025
   - **Medium:** for example "Book design / information visualization"
   - **Themes:** short English words with hyphens, for example `natural-history`
   - **Cover image path:** filled in after you upload an image. You can also type a path
   - **One-line summary:** the project summary. It shows on the home-page card
   - **Featured:** when the switch is on, the project appears on the home page
   - **Body:** a rich-text editor. Headings, bold, images, and links work
4. At the top right, click the dropdown next to **Published** and choose **Publish**
5. Netlify starts a deploy on its own. The site updates in about 1 minute

### 6.3 Upload an image

1. Click the **Media** tab at the top
2. Drag an image file in, or click **Upload** and choose a file
3. After upload, the image is stored in `public/images/projects/` in the GitHub repository
4. On the project edit page, click the image icon in the toolbar to insert one into the body

> **💡 Image upload:**
> - Format: JPG for photographs, PNG when you need a transparent background
> - Size: width no more than 2000px
> - Weight: keep a single image within 500KB
> - Name: lowercase English and hyphens, for example `project-cover.jpg`
>
> The simplest way to compress an image on a Mac: open it in Preview → File → Export → set quality to 70–80%.

### 6.4 Edit a project that already exists

1. Click the project name on the left to open the edit page
2. Change any field directly
3. Click **Save** at the top right, then choose **Publish**

### 6.5 Delete a project

Open the project edit page and click **Delete entry** at the top. Netlify deploys on its own, and the project disappears from the site.

> **⚠️ Delete cannot be undone:** a delete in the CMS deletes the MDX file in the GitHub repository. If you delete the wrong one, find the earlier version in the repository's commit history on GitHub and restore it.

---

## What you can change in the CMS, and what you cannot

| Action | CMS admin | VS Code |
|------|---------|---------|
| Create / edit / delete a project | ✅ | ✅ |
| Upload a project image | ✅ | ✅ |
| Change a project's title, year, summary | ✅ | ✅ |
| Change a project's body | ✅ | ✅ |
| Change the nav name and links | ❌ | ✅ |
| Change the statement text on the home page | ❌ | ✅ |
| Change color, type size, spacing | ❌ | ✅ |
| Add a new page (About, a theme page) | ❌ | ✅ |
| Change the page layout structure | ❌ | ✅ |

**Hold onto this rule:** project content goes through the CMS. Page structure and visual design go through VS Code.

---

## Common problems

**Q: I click the invite link and land on the site home page. No set-password dialog.**

A: The deploy has not finished, or the link format is wrong. After the deploy finishes, add `/admin/` in front of `#invite_token` in the link, and open it again.

**Q: I can log into the CMS admin, but saving reports an error.**

A: Check that Git Gateway is on (Project configuration → Identity → Git Gateway).

**Q: The image uploads, but it shows as broken on the site.**

A: Check the `public_folder` path in `config.yml`. If the site has no `base` path, `public_folder` should be `/images/projects`.

**Q: git push says "fetch first" and is rejected.**

A: The CMS committed content on its own, so the remote is ahead of your local copy. Run `git pull --rebase origin main`, then push.

**Q: I want a better-looking Netlify domain.**

A: In the Netlify admin → Domain management → you can change the Netlify subdomain (free), or attach a domain you bought.

**Q: I forgot the CMS password.**

A: Open `your-domain/admin/`, click "Forgot password?" under the login box, and reset the password by email.

---

## Appendix: what the three platforms each do

```
GitHub                 Netlify                      Your browser
  │                      │                            │
  │  Stores all code     │  Builds and hosts the site │  Edit in the CMS admin
  │  and content         │  Provides Identity login   │  Fill in the form
  │  A change triggers   ◄─┤  Provides Git Gateway    │  Upload images
  │  the deploy pipeline │  (writes back to GitHub)   │  Click Publish
  │                      │                            │
  └──────────────────────┘                            │
           ▲                                          │
           └──────────────────────────────────────────┘
                    On save, the CMS runs git commit for you
```

The final store for all of the data is the **GitHub repository**. Netlify is the middle layer: it builds, it hosts, and it provides the editing door. Every "save and publish" in the CMS is Netlify running `git commit + git push` for you.
