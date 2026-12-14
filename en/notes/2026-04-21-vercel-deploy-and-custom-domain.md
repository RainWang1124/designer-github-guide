> [中文](../../notes/2026-04-21-Vercel%20自动化部署与独立域名绑定%20SOP%20(标准操作流程).md) · English

# Vercel: a standard path from import to automatic deploy

This note covers the whole path from importing a GitHub repository to an automatic Vercel deploy. When it is done, the project has a free `.vercel.app` domain. That is enough for a portfolio and for a team to review the work.

The Chinese title also mentions binding your own domain. The steps below stop at the free Vercel domain and the review workflow. Binding a domain you bought is done later under Domain management in the same dashboard.

---

## Stage 1: get the account and the repository ready

1. **Authorize one account.**
   * Open [Vercel](https://vercel.com/).
   * Choose **Continue with GitHub** to sign up or sign in.
   * On the authorization screen, let Vercel see all repositories, or only the one project.
2. **Check the code layout.**
   * The repository root needs the framework's usual config file (`package.json`, `astro.config.mjs`, and so on). Vercel uses those files to recognize the build.

---

## Stage 2: the first deploy, and the domain it assigns

1. **Create a project.**
   * In the Vercel dashboard, click **Add New...** → **Project**.
2. **Import the repository.**
   * In Import Git Repository, find the repository and click **Import**.
3. **Set the project. This decides the free domain.**
   * **Project Name** matters. It becomes the prefix of the URL. If you enter `my-design-portfolio`, the site is `my-design-portfolio.vercel.app`. If that name is taken, Vercel adds random digits.
   * **Framework Preset**: Vercel detects the framework. Leave the default.
   * **Root Directory**: if the code is at the repository root, leave `./`.
   * **Build and Output Settings**: leave the defaults. Vercel already knows the usual build commands.
4. **Deploy.**
   * Click **Deploy**.
   * The page becomes a log: fetching the code, installing dependencies, building. After about one or two minutes, confetti means it worked.
   * Click **Continue to Dashboard**. The assigned URL is there.

---

## Stage 3: day-to-day updates and review

After the first deploy, Vercel sits inside the Git workflow. Later updates happen in the code. You do not go back to the Vercel dashboard.

* **Production updates itself.**
  * Any commit merged into `main` (or `master`) triggers a Vercel build. About a minute later the `.vercel.app` site is the new version.
* **Preview deployments for review.**
  * When someone pushes a branch or opens a pull request, Vercel builds a **temporary, separate** preview URL for that branch. The hash in the URL keeps it off the main site.
  * The preview link is posted as a comment on the pull request. The team opens it and checks layout and interaction.
  * **The Vercel Toolbar.** At the bottom of a preview, the toolbar lets people mark the page itself. The notes go back to the person who pushed the code. Merge into the main branch after that looks right.
