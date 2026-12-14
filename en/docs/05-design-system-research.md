> [中文](../../docs/05-设计系统调研.md) · English

# Design system research

> For students in industrial design, information-interaction track.  
> A research assignment for one course: learn to read an existing design system, rather than building a component library from nothing.

Which systems to read closely, and what each one teaches, is the next section. The short list of repositories and tools is in [Repositories worth keeping · Design systems](../resources/recommended-repositories.md). To see how a system gets built, use Figma's course [Introduction to Design Systems](06-figma-introduction-to-design-systems.md). The example is Habitz.

## Public cases

A public design system is the best material for this assignment. A mature company has already written its principles, components, tokens, and collaboration rules as documents you can open. Reading those is closer to real work than studying a concept tutorial and then assembling a system of your own.

Read one closely. Add one or two for comparison. Each row below is responsible for teaching one thing.

| System | Look here first |
|---|---|
| [Material Design](https://m3.material.io/) (Google) | The fullest writing on principles, motion, and accessibility. Read the whole site as a system of principles |
| [Atlassian Design System](https://atlassian.design/) | Clear component pages. Governance, contribution, and cross-team work are in the docs too |
| [Carbon Design System](https://carbondesignsystem.com/) (IBM) | Enterprise product work. Use the accessibility and design-token pages as specimens |
| [Polaris](https://polaris.shopify.com/) (Shopify) | Commerce and merchant products. The fullest pairing of component usage, content strategy, design files, and implementation |
| [Primer](https://primer.style/) (GitHub) | Open source, well documented. How a developer tool writes components and collaborates |
| [Spectrum](https://spectrum.adobe.com/) (Adobe) | Creative tools. Color and accessibility are worked out in detail |
| [Ant Design](https://ant.design/) (Ant Group) | Complete Chinese documentation, and the system you see most often in enterprise admin products |

Prefer the table when you pick specimens for the five dimensions below. The documentation dimension also uses GOV.UK from the resource list. Open Fluent or Semi Design when you need multi-platform tokens or a Chinese dark-mode example.

Start on the documentation site. Material's web component library is in maintenance mode, and the Polaris React repository was archived in 2025. Whether each code repository is still worth opening is written in the resource list.

### Two indexes

After one site, use an index to widen the search. The two do different jobs.

- [alexpate/awesome-design-systems](https://github.com/alexpate/awesome-design-systems). The most used Awesome list. Each system is marked on four points: Components (usable components), Voice & Tone (a written voice), Designers Kit (Figma or Sketch), Source Code (the code is public). Prefer systems that have at least three. The index is wide, and many entries have stopped. Use it to locate a system, then come back to the table or the short list for a close reading.
- [DesignSystems.one gallery](https://www.designsystems.one/design-systems). Screenshots, tokens, and a breakdown for each system. Useful side by side. Screenshots and numbers are secondhand. In the report, judge from each system's own site.

## What is inside a system

A design system is written principles and practice for how a team makes digital products. A component library is only one layer. Separate the layers before you research.

- **Principles:** what this product believes, and what a design decision is allowed to rest on
- **Visual foundations:** color, type, spacing and grid, icons, motion
- **Components:** basics such as buttons and inputs; composites such as dialogs, cards, and navigation; and page patterns
- **Content and language:** voice, wording, tone
- **Design resources:** the Figma or Sketch component file
- **Code:** React, Vue, Web Components, and other front-end implementations

## Five questions

Take any system and pull it apart with these five. Each one names a good specimen.

### 1. Principles

Who it is for, what problem it solves, and what a decision is based on.

Open Design Principles or Overview. A principle counts only if it can guide a specific choice. A slogan does not. Material's "Material is the metaphor" and Polaris's principles for commercial contexts are the specimens for this layer.

### 2. Visual foundations

How color, type, spacing, icons, and motion are named and organized.

Look at three things: whether colors have semantic names (`color-danger`, not only `red-500`); whether type has a hierarchy; whether spacing sits on one base (often 4px or 8px). Where there are design tokens, treat the token table as the table of contents for this layer. Carbon's color and Material's type are good to read against each other.

### 3. Components

How components are classified, named, and combined, and what one component's page looks like.

Use Button as the specimen. A complete button page usually says: when to use it and when not to; variants (Primary, Secondary, Destructive); states (Default, Hover, Active, Disabled, Focus); a code example; accessibility notes. Polaris's Button and the component pages of the [Atlassian Design System](https://atlassian.design/) are the specimens.

### 4. The documentation itself

A design-system site is an information product. Navigation, layering, and search decide whether a newcomer can use it.

See what the top-level navigation contains, whether components are alphabetical or grouped by job, and whether there is search. The test is concrete: can a newcomer find what they need in 10 minutes? Carbon's navigation and GOV.UK's content structure are the specimens.

### 5. How design meets development

Whether the design file and the code use the same names.

Look for a Figma library, whether Figma names match the code components, whether design tokens are shared by both sides, and whether the documented props match the design variants. Polaris (Figma and implementation in one-to-one correspondence) and Adobe Spectrum are the specimens.

## How to spend the time

A full pass is about half a day, in three parts.

1. **A fast look (about 30 minutes).** Read the home page and Overview, scan the navigation, and write the first impression: who it is for, what temperament it has, and which layers are actually complete.
2. **A close reading (about 2–3 hours).** Write one passage for each of the five dimensions. Look closely at 2–3 components. If there is Figma, take apart the layers and Auto Layout. If there is source, see how the component directory is organized.
3. **A comparison (about 1–2 hours).** Compare 2–3 systems on the same dimension. Make one table, and say which differences are decisions worth borrowing.

## A report structure you can copy

```markdown
# Research report: [name of the system]

## Basics
- Site:
- Company or institution:
- Who it is for:
- Platforms: Web / iOS / Android / cross-platform
- Open-source status and GitHub:
- Figma resources:

## 1. Principles
- The principles, in their words, and what you make of them
- Whether they can guide a specific next choice

## 2. Visual foundations
- Color: names, semantics, dark mode
- Type: families, hierarchy, responsive behavior
- Spacing and grid: what the base unit is
- Design tokens: whether they exist, and who uses them

## 3. Components
- How they are classified
- Variants, states, and accessibility for 2–3 components
- Naming rules

## 4. Documentation and information architecture
- Navigation
- Search and findability
- Whether a newcomer can find something in 10 minutes

## 5. Where design meets development
- Whether Figma and code share one set of names
- How design tokens are shared
- The quality of the developer docs

## 6. Summary
- The one thing most worth borrowing
- What is missing
- What it is good for in your own project

## Appendix
- Key screenshots
- Comparison table
- Links
```

## Four exercises

**Exercise 1: take apart Button.** Pick a system from the public cases and capture every variant and state. If there is Figma, look at layers and Auto Layout. If there is source, read the props. Draw a matrix of variant × state. Buttons are the easiest component to dismiss, and the one that shows the level of the whole system.

**Exercise 2: compare color.** Pick 3 systems and compare four things: whether the palette is split by hue or by meaning, how semantic colors are named, how dark mode is handled, and whether contrast meets accessibility requirements. Hand in a comparison table and your own judgment.

**Exercise 3: review the docs (a group of 3–4).** Each person takes one system and stands where a first-time newcomer stands. Record: can you find Button in 3 minutes, can you understand the color usage in 5 minutes, is there a quick start, does the navigation match intuition. Combine that into one comparison of documentation usability.

**Exercise 4: add one entry to the index (optional).** If you find a strong system that is not yet in [awesome-design-systems](https://github.com/alexpate/awesome-design-systems), fork the repository, add one entry in the README's format, and open a pull request. That is a real open-source collaboration, not a simulation.

## Further reading

- Alla Kholmatova, *Design Systems*. The classic in this area, told from both patterns and practice.
- [designsystems.com](https://designsystems.com/). The design-systems community supported by Figma.
- Nathan Curtis's series on Medium. One of the most influential writers on design-system practice.
