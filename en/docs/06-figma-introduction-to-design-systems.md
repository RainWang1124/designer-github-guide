> [中文](../../docs/06-Figma设计系统入门课程.md) · English

# Figma's course: Introduction to Design Systems

> For people who already use styles and components in Figma and want to see how a system is actually built.  
> The course itself is in English. This page is the map and the doors in.

[Design system research](05-design-system-research.md) is how to read a system someone else has already published. This course is the other path: follow one fictional product from "do we need this" through building a library in Figma, writing it down, and releasing updates. They fit together. Use the course to see what a layer of a system contains, then go back to the research assignment and take apart Material, Carbon, or Polaris.

## The course

- Official overview: [Overview: Introduction to design systems](https://help.figma.com/hc/en-us/articles/14552901442839-Overview-Introduction-to-design-systems)
- Form: 4 written lessons, plus 7 videos and 1 Community file
- Time: about 2 hours
- For designers who already know styles and components, and for managers who want to see how a system speeds the work up
- The running example is Habitz, a habit app. The designer Kai finds themes that do not match across devices, and a growing team with no shared language
- The file to duplicate: [Habitz design system](https://www.figma.com/community/file/1243224504456122927/habitz-design-system). Copy it into your drafts. History and comments on the original do not come with it

The official notes say Lesson 3 was written before Figma had variables. The June 2023 addition is [Update 1: Tokens, variables, and styles](https://help.figma.com/hc/en-us/articles/18490793776023-Update-1-Tokens-variables-and-styles). Finish the styles in Lesson 3, then read the update, so Styles and Variables stay distinct.

## Lesson 1: What it is

[Lesson 1: Welcome to design systems](https://help.figma.com/hc/en-us/articles/14552802134807-Lesson-1-Welcome-to-design-systems)

1. **What a design system is.** More than a style guide plus a component library. A style guide holds the visual language: color, type, voice. A component library holds reusable elements, layouts, and interaction patterns. The system has to cover the product. No one system fits everyone.
2. **Whether you need one.** The gains are less repeated work, faster delivery, faster onboarding, design and code using the same names, and one source. The signs: inconsistency, many themes or devices, the same part rebuilt several times, no shared language, slow onboarding. The cost is ongoing effort, little to show in the short term, and a hard time getting an organization to adopt it.
3. **Audit the product you have.** Find people in design, engineering, and support who will look with you. Collect the elements, sort them, and mark duplication, accessibility problems, and inconsistencies. That audit is what you take to leadership.
4. **The process is not a straight line.** Approval, discovery, definition, building, documentation, maintenance, advocacy. It loops. It is not a project you finish once.

## Lesson 2: What goes in the system

[Lesson 2: Define your design system](https://help.figma.com/hc/en-us/articles/14552740206743-Lesson-2-Define-your-design-system)

1. **Principles are the why.** They say what the company and the product are allowed to decide by. Spread the phrases across the team, then compress them into a few you can act on. One principle needs: what it claims, the effect on a user or the business, and one concrete action. Habitz's example is "Be accessible and inclusive." The exercise is to write at least three in FigJam with the team.
2. **Foundations are the what.** The visual and interaction pieces. The lesson spends time on accessibility (permanent, temporary, and situational barriers), color (semantic names, multiple themes, 60/30/10, contrast), and type (choice of face, a type scale, names by job rather than by rank alone). It also touches elevation, iconography, layouts, grids, spacing, and patterns.
3. **Documentation is the how.** Purpose, usage, and what not to do. It has to change with the system. It can be notes on the canvas, style and component descriptions, names, articles, or a site of its own.
4. **Process is who may change it, who reviews, how it is maintained, and how a version ships.** Without that layer, the library stops at the day it was built.

## Lesson 3: Build Habitz in Figma

[Lesson 3: Build your design system](https://help.figma.com/hc/en-us/articles/14548865734679-Lesson-3-Build-your-design-system)

Habitz is small and has one product, so they start with one file as the library. Pages: Welcome, Foundations, Components, Patterns. Later, if the team grows, they can split foundations, icons, web, and mobile.

1. **Set up the library.** Separate styles, components, and the library. A library is styles and components published to a team. Components can be layered as atoms, molecules, and organisms. Names should match engineering.
2. **Build the foundations.** Spacing on an 8pt grid, with layout guides and auto layout. Color as color styles, type as text styles, elevation as effect styles. Icons as a component set on a grid.
3. **Build components.** Component properties for dayToggle. Variants for actionPresentationCard.
4. **Build patterns.** Compose daySelector from the pieces you already have, then a navigation pattern.

## Lesson 4: Write it down, keep changing it, get it used

[Lesson 4: Document and manage your system](https://help.figma.com/hc/en-us/articles/14552804059927-Lesson-4-Document-and-manage-your-system)

1. **Put documentation where the people who use the system will find it.** The lesson records a spatial system inside Figma as the example.
2. **Test it with the people who will use it.** Have someone do a task the old way, then with the system, and compare time and whether the assets were used as intended. Watch where they detach a component. Detaching usually means the documentation is unclear, or the component is wrong. Feedback can live in file comments, a survey, or a vote in FigJam.
3. **Versions and a changelog.** Do library changes on a branch, then merge.
4. **Advocate for it.** A system nobody uses is not a system yet.

## Update: tokens, variables, and styles

[Update 1: Tokens, variables, and styles](https://help.figma.com/hc/en-us/articles/18490793776023-Update-1-Tokens-variables-and-styles)

A design token gives a reusable name to a value such as a color, a space, or a type size, so design and code point at the same thing. In the Habitz example, a file said 25pt while the code used an 8pt grid, and engineering treated 25 as a new rule. A token stops that misunderstanding.

A common split is three layers: primitive values (which numbers exist), semantic names (what a number is for), and component tokens (which part uses it). In Figma, variables carry tokens, aliases, and modes such as light and dark. Styles still fit composite values such as gradients and stacked shadows. The update walks through moving from styles to variables.

## How this meets the research assignment

| This course | The research assignment |
|---|---|
| The order for building one | Reading a system that is already public |
| Habitz is a small product for practice | Material, Carbon, and Polaris are real specimens |
| Principles, foundations, components, documentation, and process, once each | The [five questions](05-design-system-research.md) take apart the one system you chose |

After Lesson 2, set Habitz's principles and color against the "principles" and "visual foundations" sections of the research report. After the update, look at whether Carbon or Material also splits primitive values from semantic names.
