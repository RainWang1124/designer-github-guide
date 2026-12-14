> [中文](../../notes/2026-04-18-GitHub%20%E4%B8%8A%E8%AE%BE%E8%AE%A1%E5%B8%88%20Portfolio%20%E4%B8%89%E7%BB%B4%E5%BA%A6%E9%80%89%E6%8B%A9%E4%B8%8E%E6%94%BB%E7%95%A5.html) · English

# 2026-04-18 · Three choices for a designer's portfolio on GitHub

> This is for any designer who wants a personal portfolio on GitHub Pages: students and working designers in industrial design, interaction design, visual design, information design, or architecture. It lays out the choices on three axes — **the technical stack**, **the visual language**, and **the content structure and the way a project is told** — and then gives a practical plan for the option recommended on each axis.

---

## Why GitHub Pages for a portfolio

Before the choices, be clear about what GitHub Pages is actually worth to a designer.

The advantage is not that it is free. Free is a side effect. The advantage is **complete visual control**. Cargo, Squarespace, and Notion hold you inside a template. Behance and ZCOOL (站酷) drop you into a million thumbnails. GitHub Pages lets you decide every pixel, every interaction, and every line of type. If you treat the portfolio itself as a piece of work, this is the setup that allows it.

The cost is that you have to learn some code. With coding assistants as they are now, that bar is much lower. You do not need to become a programmer. You need to understand the basic structure and the syntax. The rest can be done with an assistant beside you.

---

## 1. Choosing the technical stack

### The range of choices

The split that matters is the static site generator. Hosting, domains, and CDNs are similar enough that they do not change your week. The generator does.

**Astro**
The modern option that asks the least of a designer. The core idea is "zero JavaScript by default": the page loads as plain HTML and CSS, and JavaScript is added only where something actually has to move, as an island. You can mix technologies on one site — React, Vue, Svelte, or plain HTML — which suits a portfolio that has to embed several kinds of prototype. MDX lets you drop an interactive component straight into Markdown. Image optimization is built in. The learning curve is moderate.

**Next.js (static export)**
The usual choice in the React world. If you later want a heavier interactive app, with a database or accounts, the Next.js ecosystem is further along. For a portfolio that mostly shows work, it is more tool than you need. If you already know React, it is a reasonable shortcut. If you do not, learn Astro.

**Jekyll**
GitHub Pages understands Jekyll natively. Write Markdown, get a site. It fits a large set of projects, frequent updates, and a willingness to live inside one template. A lot of academic homepages are built this way. For a designer it feels technical, and most themes look like they were made for developers.

**Eleventy (11ty)**
The minimalist's choice. There is no framework telling you how a template must look. You hand it a template and it uses that. Output is fast and light. Components and interaction are weak, so it is a poor fit when many pages need an embedded prototype.

**Nuxt / SvelteKit**
The Vue and Svelte counterparts. Svelte's syntax for motion is elegant, and designers often like it. The ecosystem is smaller, and coding assistants have less of it in their training data, so a stuck problem is harder to get out of than in the React world.

**Plain Vite, written by hand**
The lightest plan. Vite only builds the site. You write the page structure yourself. If you want the portfolio to be a work in its own right, and every project page designed independently, this is the freest option. There is no content layer. Adding a project means editing the navigation by hand.

### Recommended: Astro

### How to proceed

#### 1. Why Astro fits most designers

- **You can mix techniques.** One project can be a D3.js visualization, another a Three.js model, another a static essay of images and text, all on the same site.
- **Content and code stay apart.** Content Collections let you write the project narrative in Markdown or MDX, and let components handle how it looks. That matches the order of the work: decide what you are saying, then decide how it looks.
- **Speed is the default.** A page with no JavaScript stays fast on a phone and on a weak connection. A potential employer or collaborator opening your link on the subway does not stare at a blank screen for three seconds.
- **Assistants know it well.** Astro shows up often enough in the training data of the main coding assistants that you rarely get stuck asking for help.

#### 2. A stack that holds together

- **Framework:** Astro (current stable release)
- **CSS:** plain CSS and CSS variables. Do not reach for Tailwind yet. Writing the CSS yourself keeps the visual decisions in your hands. Tailwind pulls the site toward the look of a component library.
- **Content:** MDX (Markdown plus JSX), so you can embed an interactive component while you are writing
- **Images:** Astro's built-in `<Image>` component, which generates WebP and AVIF and the responsive sizes
- **Charts and diagrams, only when a project needs them:** D3.js, Observable Plot, or the specific library that project uses
- **Fonts:** Fontsource. Install an open-source font with npm, and skip Google Fonts, with the privacy and network problems that come with it
- **Deploy:** GitHub Actions, deploying to GitHub Pages on its own
- **Analytics, optional:** Plausible or Umami. Lighter than Google Analytics, and no cookies

#### 3. A folder plan

```
portfolio/
├── src/
│   ├── content/
│   │   ├── config.ts              # content model
│   │   ├── projects/              # project .mdx files
│   │   ├── writings/              # writing .md files
│   │   └── themes/                # theme introductions
│   ├── components/
│   │   ├── narrative/             # narrative pieces (quotes, captions, rules)
│   │   ├── viz/                   # visualization components (embeddable prototypes)
│   │   └── layout/                # navigation, footer, and the like
│   ├── layouts/
│   │   ├── BaseLayout.astro       # the site skeleton
│   │   ├── ProjectLayout.astro    # the project-page skeleton
│   │   └── ThemeLayout.astro      # the theme-page skeleton
│   ├── pages/
│   │   ├── index.astro            # home
│   │   ├── themes/
│   │   ├── projects/[...slug].astro
│   │   ├── writing/
│   │   └── about.astro
│   └── styles/
│       ├── global.css             # global styles and CSS variables
│       └── typography.css         # the type system
├── public/
│   ├── fonts/                     # font files kept locally
│   └── images/                    # original high-resolution images
└── astro.config.mjs
```

#### 4. A learning path (about 8 hours a week)

- **Week 1:** Finish the official Astro tutorial. Understand Content Collections, layouts, and routing.
- **Week 2:** Build the project skeleton and the CSS-variable layer of the design system. Leave the content empty.
- **Week 3:** Take one representative project and make it the sample project page.
- **Week 4:** Pull reusable components out of that page, and build the home page.
- **Weeks 5–6:** Fill in the remaining pages and deploy.

If you can only give it 3–4 hours a week, double those weeks. That estimate is closer to real life.

#### 5. Traps to stay out of

- **A perfect first version will stall you.** Astro extends in so many directions that it is easy to keep hunting for a better way to write the same thing. Make an ugly version that works, put it online, then improve it.
- **Third-party component libraries will make the site look like a product.** shadcn and Radix UI are convenient for developers. They also make a portfolio look like a SaaS app. A designer's portfolio should be written by hand.
- **Images need a rule.** Originals live in `public/images/`. Reference them with Astro's `<Image>` component. A raw `<img src>` skips the automatic optimization.
- **Keep an MDX file under about 500 lines.** If a project page runs long, split it into components and import them. Writing inside a huge file is miserable.

---

## 2. A strategy for the visual language

### The range of choices

This is not "pick a style you like." It is "which visual strategy can carry your professional identity." Four strategies show up again and again, plus a mix of them.

**Editorial**
Make the portfolio an online magazine. A grid, a strict type hierarchy, real whitespace, and the habits of print. Look at It's Nice That, the Eye Magazine site, Kenya Hara's personal site. It suits designers whose work is content, and designers who write. The risk is a generic Swiss layout. The content has to be specific enough to break that.

**Gallery**
Image first, almost no text. Large pictures, full-bleed, details on hover. It suits designers whose finished image is the work: graphic design, illustration, photography, fashion. For industrial and interaction designers it drops the thinking, which is a large part of the work. Hard to recommend for that practice.

**Archive**
Design that refuses decoration. It looks like a tidy file system or a scholarly archive. Density and findability come first. The attitude it sends is "I spent the time thinking, not decorating." It fits research-minded and academic designers without forcing the fit.

**Experimental**
The site itself is an interactive piece. Scroll, click, and hover are the design. Bruno Simon, Active Theory, that family of work. It can say a lot. It is also expensive to maintain, and the form easily swallows the content. Fine as a signature project for an interaction designer or someone in creative coding. A poor main key for a portfolio you intend to keep updating.

**Hybrid**
The shell is the restraint of an editorial or archive site. Inside a project page, the expression can be experimental. Navigation and browsing stay stable and readable. Each project speaks in the visual language that fits that project.

### Recommended: hybrid

**Why this is the right default for most designers.** It avoids both dead ends: one style everywhere, until the site is monotonous, and a dazzling project page that makes the rest of the site feel incoherent. It also lasts. A new project later is not trapped inside a strong visual style you locked in at the beginning.

### How to proceed

#### 1. The rule the hybrid depends on

**"Quiet shell, free interior."** Hold every design decision up to that sentence.

- **The shell** (home, navigation, theme pages, lists, about, footer) is consistent, restrained, and almost like furniture. A reader should not "notice" the design of these pages. They should be as transparent as the binding of a book.
- **The interior** (the body of each project page) can have its own visual language, even its own interaction. It stays continuous with the shell on a few anchors: type, base spacing. The reader should not feel they have changed sites.

The precedent is a good print magazine. Cover, contents, running heads, and folios are tightly consistent. The layout of each feature can be completely different.

#### 2. A design system for the shell

**Type (two families, three at most)**

Choose the pairing for your field and your temperament:

- **Editorial, humanistic:** Source Han Serif (思源宋体) or Founder YouSong (方正悠宋) for Chinese. EB Garamond, Crimson Pro, or Source Serif 4 for English.
- **Modern, neutral:** Source Han Sans (思源黑体) for Chinese. Inter, Söhne, or Neue Haas Grotesk for English.
- **Technical, rational:** sans serif for headings and for body, but a family with a real range of weights (Inter, from Thin to Black).
- **Monospace, optional:** for code, captions, and metadata. JetBrains Mono or IBM Plex Mono.

More than three families is almost always a mistake.

**A scale (a modular scale)**

- Base size 16–18px, ratio 1.25 (a major third). That covers most cases.
- Derive the whole ladder from it: footnote, body, lede, small heading, section heading, page title, hero title.
- Spacing on an 8px grid: 4, 8, 16, 24, 32, 48, 64, 96, 128.

**Color (very little of it)**

At the portfolio stage, four or five colors are enough:

- The main background (an off-white, slightly warm or slightly cool)
- The main text (not pure black; `#1A1A1A` or a dark gray near it)
- Secondary text (a mid gray for captions and metadata)
- A hairline (a very light neutral)
- One accent (one, only one, with some character, used for links, buttons, and the few visual anchors)

A useful way to pick the accent: **take one color from the palette of a project you consider representative.** The shell then sits at the same temperature as the work. Let the projects themselves carry the rest of the color.

**Grid**

- 12 columns on desktop, content max-width around 1200–1280px
- The reading column around 680–720px wide. That is the comfortable range for body text.
- A full-bleed image or an interactive prototype may break the grid and run wider.

**Motion**

Motion in the shell should be nearly invisible: a link underline easing in, an image fading in, the navigation shifting by a few pixels. Skip parallax, particles that follow the cursor, and text that appears one letter at a time. Those used to signal "designer portfolio." They are a new cliché.

#### 3. Where the interior is free

A project page can be specific on these dimensions:

- **Typographic rhythm:** column width, the ratio of image to text, the margins
- **Color:** a palette that belongs to that project
- **Interaction:** animation tied to scroll, information that appears on hover, a control you can drag
- **Section breaks:** a visual element from that project, used as the divider between sections

Keep these anchors the same, or the reader feels they have landed on a different website:

- The top navigation (it can recede; it should not vanish)
- The typographic treatment of the project metadata (year, medium, collaborators)
- The base type families (size and color may change; the families stay)
- The style of footnotes and quotations

#### 4. Build a reference library for your own visual language

Keep an Obsidian note, a Notion database, or a Pinterest board, and sort it by layer:

- **Shell references.** What you want the "ground color" of the whole site to feel like. Magazine design, book bindings, and strong blogs are good sources.
- **Project-page references.** Immersive reported features, interactive narratives, case studies that hold up. The New York Times, The Pudding, FiveThirtyEight, and NHK specials on the web are rich sources.
- **Peers.** Find 10–20 portfolios by designers you respect who work near your field. Write down what they got right and what they got wrong.
- **A file of counterexamples.** Portfolios you find over-designed, formulaic, or louder than the work. Keep them so you can see the direction you are refusing.

#### 5. Traps to stay out of

- **A trend will date the site.** Glassmorphism, neumorphism, brutalism: each of these will look like its year. Editorial restraint travels further in time.
- **The design should not be what the reader remembers first.** If the first thought is "this website is so cool," the page failed. The first thought should be "this project is interesting."
- **Every animation has to earn its place.** It should answer "what did this help the reader understand?" Decorative motion adds cognitive load.
- **Dark mode is optional.** If you do not have the time to retune every image, chart, and contrast pair for a dark theme, leave it out for now. A dark mode done halfway looks amateur.

---

## 3. Content structure, and how a project page tells its story

### The range of choices

This is the layer people skip, and it decides whether the portfolio works. Technology and visuals are the container. The narrative is the content.

#### Common logics for the whole site

**Projects in reverse chronological order.** The usual choice. It smuggles in the assumption that newer means more important, which is unfair to work that took a long time.

**Projects sorted by type.** "Product design / interaction design / visual design / teaching." Clear, and rigid. Work that crosses fields has nowhere honest to sit.

**Themes, or lines of inquiry.** This is the strong path for a research-minded designer. A top-level theme such as "how materials speak," "rebuilding everyday objects," or "digital experience for older people," with the related projects, writing, and experiments hanging under it. The organization itself separates you from a generic portfolio. It shows a research agenda, not an inventory.

**A flat timeline with strong filters.** Projects, articles, talks, and experiments in one time-ordered stream, filtered by several kinds of tags. It suits someone who publishes often and across types.

#### Common structures for a single project page

**Problem, process, result (the classic case study).** The standard shape, and the one most likely to be dull. The formula lives here.

**Driven by decisive moments.** Ignore the timeline. Build the page around three to five decisions: why this angle, why that direction was dropped, which insight changed the design. It respects the reader's time. It shows thinking, not a process diagram.

**The outcome first, the process collapsible.** Open on the finished work (an image, a video, a prototype you can use). Once the reader is caught, the process sits below as the answer to "why this way." That matches how most people actually browse.

**An immersive long read.** Treat the project page as a designed essay: image and text interleaved, moments tied to scroll, small headings leading the way. It suits research-heavy projects that have a story.

**A dialogue or an interview.** Unfold the project as questions you ask yourself, or as an imagined conversation. Rare, and it sticks. It fits someone who also teaches.

### Recommended

- **Site structure:** by theme, or by line of inquiry
- **Project-page narrative:** outcome first, process collapsible

**Why this pair suits most people who are serious about a portfolio.** A thematic structure turns a list of work into a research statement. That is where a student or an ordinary practitioner can open a real gap. Leading with the outcome respects how people browse: a fast reader still leaves with something, and a slow reader can still find the thinking.

### How to proceed

#### 1. What makes a theme

**A theme is a line of research, not a label on a piece of work.**

A good theme does all of this:

- It is **a question you can keep asking**, not a field you have finished. "Emotional attachment to everyday objects" is a theme. "Product design" is not. It is only a field.
- It **crosses media.** Under each theme you should be able to put projects, articles, teaching, experiments, and unfinished drafts.
- There are **between three and five of them.** Fewer than three feels thin. More than five loses the focus.
- **Themes may overlap.** One project belonging to two themes is a sign that the thinking has more than one face. Allow it.

#### 2. How to find your themes

If you just graduated, or you have not been working long, "I don't have a research direction" is a common feeling. Usually the direction is there and **has not been developed yet**.

Try this:

1. List every project from the last two or three years. Coursework, competitions, internships, and self-initiated work all count.
2. For each one, ask: **what actually excited me? Not the deliverable. Which question inside it?**
3. Write those questions on slips of paper and spread them on a table.
4. Look for the pattern. Which slips belong together? Those groups are the first draft of your themes.

A few examples, so the difference between a theme and a label is concrete:

- "Redesigning overlooked everyday objects" ✓
- "Unplanned encounters between people and public space" ✓
- "Translating traditional craft into contemporary life" ✓
- "Interfaces for people at the margins" ✓
- "Brand design" ✗ (that is a field)
- "My UI portfolio" ✗ (that is a category)

If you only have five or six projects, they may only support two themes. That is fine. Themes get sharper as the work accumulates.

#### 3. What a theme page contains

A theme page is not a project list. It is a short **research statement**. The reader should understand what the theme means to you:

- **An opening, 200–400 words.** What is the core question? Why do you care? How far have you got?
- **Key works, 3–6.** Cards for the projects that best represent the direction, each with a short note.
- **Related writing.** Articles and notes that belong to this theme.
- **Teaching, if you have any.** How the theme shows up in a class, or who you have shared the direction with.
- **What you are thinking now, optional.** The question you are asking lately, and what you want to do next. This is the part that tells a reader you are still working.

The theme page then becomes something worth reading, not a navigation node.

#### 4. How a project attaches to a theme

In Astro Content Collections, give each project a `themes` field that allows more than one value:

```yaml
---
title: Project title
themes: [theme-slug-1, theme-slug-2]
year: 2024
medium: Product design / interactive prototype
---
```

One project can then appear on more than one theme page, which is how the crossings in the thinking stay visible.

#### 5. The project page: outcome first, process collapsible

**Screen one: the outcome as the hero**

- A full visual field. One strong image of the finished work, or a slice of the prototype that can be used immediately.
- Very little text: the project title, and one core sentence. Not a summary. The claim this project makes.
- A hint to scroll, kept small: a downward arrow, or a "continue reading" link.

**Screen two: metadata and the core question**

- Left: year, medium, collaborators, where it was published, and the rest of the metadata.
- Right: 150–300 words that say what the project is, which question it answers, and what your role was.
- This is the most important paragraph on the page. A reader who leaves here should still leave with a clear impression.

**The third stretch: the key outcomes (3–6 fragments)**

- Finished images, interactive fragments, and details, chosen carefully, ordered from the strongest visual impact downward.
- One or two sharp sentences on each. Do not open the process here.
- The job of this stretch is that a reader who only looks at it understands why the project matters.

**A divider: the signal that the process starts**

- A boundary you can see. Whitespace, a small heading "Process," or a button labeled "Show the process."
- The divider tells the reader: above this line is the outcome, below it is the thinking. If you only wanted the outcome, you can leave.

**The process (collapsed, or a long scroll)**

- Unfold the decisive moments. Prefer those to a timeline.
- Each decision gets its own heading (H3) and 200–500 words, with the material that belongs to it: sketches, references, intermediate versions, the option you rejected.
- Typical decisions:
  - Why this angle of entry?
  - Which constraint changed the direction?
  - Which proposal was dropped, and why?
  - Which limit of a technology or a medium became an opportunity?
  - Which piece of feedback made you rethink?
- Three to six decisions are enough. This is not a project diary.

**The close**

- A short reflection: what new understanding of your theme did this project give you?
- Related links: the theme page it belongs to, other related projects, and any article or publication that came out of it.
- Thanks, if there were collaborators.

#### 6. Three ways to make the process "collapsible"

- **Scroll only.** Nothing is actually collapsed. It is a long page, with a clear visual break between outcome and process. The reader can stop anywhere. Simple, friendly to search engines, friendly to print. **Start here.**
- **A button that expands.** The process is hidden until someone clicks "Show the design process." The page is shorter, and a reader who does not want the process never scrolls through it. The cost is one extra interaction.
- **Anchors in a side column.** A small table of contents on the left or right, so the reader can jump to a decision. Better navigation when the process is long. Use it on the longest project pages.

For a flagship project told as an immersive narrative, **scroll only, plus side anchors,** is the best combination.

#### 7. A working discipline for writing the page

- **Write first, design second.** Do not invent the content while you are laying it out in Figma. Write the whole page in Markdown. Read it through. When it can move someone on its own, then start the visual layout.
- **The outcome and the process should each stand alone.** A useful test: delete the entire process. Is the outcome section still a complete presentation of the project? It should be. That is the proof that the work itself is persuasive.
- **Refuse the process formula.** Do not write "first I did user research, then I drew personas, then I made wireframes." Nobody wants that log. Write only the decisions **that made the project the thing it is.**
- **Every decision needs its other side.** Say "I chose A, not B, because…" An A with no B reads as a description of the result. An A with a B is a decision.
- **Watch the length.** Aim for 1,500–3,000 words of text on the whole project page. Under 1,500 feels thin. Over 3,000, readers leave. A complex project can go to about 3,500 if the visual rhythm is doing real work.

---

## The order to work in

Once all three recommendations are the ones you are using, move in this order:

1. **Settle the final wording of 2–4 themes.** That wording is the skeleton of the site, and the subtext.
2. **Write a first version of the About page.** It forces you to say what you are. The tone of every other page follows from it.
3. **Start the Astro skeleton**, and build the CSS-variable layer of the design system: type, color, spacing.
4. **Pick one representative project as the sample.** Start from the writing, not from the code. Take that project page close to finished.
5. **Once the sample exists, abstract the components out of it.** Then build the home page and the theme pages.
6. **Fill the outer pages last:** the writing list, teaching, a longer about.
7. **Deploy.** Do not wait until it is "perfect." A site that goes up at 60 percent and then improves will beat a 90 percent site that stays on your machine.

---

## Closing: a portfolio is a medium, not a finish line

The value of a portfolio is not how polished it looks. It is whether it **says accurately who you are, what you care about, and what the quality of your thinking is.**

A visually rough portfolio with sincere content will always beat a polished one that is empty. The stack and the visual strategy only let you say the thing more clearly. The real work is deciding **what you are actually saying.**

That process is itself a redesign of your identity as a designer.
