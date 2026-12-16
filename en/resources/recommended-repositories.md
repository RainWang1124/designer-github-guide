> [中文](../../resources/优质仓库推荐.md) · English

# GitHub repositories worth a designer's attention

This list only includes projects **actually used or examined closely.** It is not a catalogue. Fewer is better than padded.

## Icon libraries

| Project | What it is good for |
|---|---|
| [tabler/tabler-icons](https://github.com/tabler/tabler-icons) | 4000+ simple line icons, MIT, one consistent style |
| [phosphor-icons/core](https://github.com/phosphor-icons/core) | Several weights, when an interface needs visual hierarchy |
| [google/material-design-icons](https://github.com/google/material-design-icons) | Google's official set, inside the Material Design system |
| [lucide-icons/lucide](https://github.com/lucide-icons/lucide) | The community continuation of Feather Icons, still moving |

## Type

| Project | What it is good for |
|---|---|
| [rsms/inter](https://github.com/rsms/inter) | The classic screen sans, with a variable weight |
| [JetBrains/JetBrainsMono](https://github.com/JetBrains/JetBrainsMono) | A reference code face, even spacing |
| [adobe-fonts/source-han-sans](https://github.com/adobe-fonts/source-han-sans) | The open-source Chinese sans from Adobe and Google (Source Han Sans) |
| [lxgw/LxgwWenKai](https://github.com/lxgw/LxgwWenKai) | LXGW WenKai, a Chinese reworking of Klee One, free for commercial use |

## Design systems

How to take a system apart: [Design system research](../docs/05-design-system-research.md). How to build one from nothing: Figma's course [Introduction to Design Systems](../docs/06-figma-introduction-to-design-systems.md).

When you are looking for a subject, open [alexpate/awesome-design-systems](https://github.com/alexpate/awesome-design-systems) first. It marks each system on four points: Components (usable components), Voice & Tone (a written voice), Designers Kit (Figma or Sketch), Source Code (the code is public). Prefer systems with at least three. The index is wide, and many entries have stopped. Use it to locate one, then come back to the short list for a close reading.

What follows is only what is still open, and only where each one teaches a different thing. One representative per kind.

| Project | What it is good for |
|---|---|
| [primer/design](https://github.com/primer/design) | GitHub's design system. Component docs and open collaboration for a developer tool |
| [carbon-design-system/carbon](https://github.com/carbon-design-system/carbon) | IBM's system. Information architecture, documentation, and data-dense interfaces |
| [ant-design/ant-design](https://github.com/ant-design/ant-design) | From Ant Group. Complete Chinese docs, the de facto standard for enterprise admin products |
| [DouyinFE/semi-design](https://github.com/DouyinFE/semi-design) | From ByteDance. Ready Chinese examples of design tokens and dark mode. Docs at [semi.design](https://semi.design/) |
| [adobe/react-spectrum](https://github.com/adobe/react-spectrum) | The code for Adobe Spectrum. Creative tools; color and accessibility are detailed. Design docs at [spectrum.adobe.com](https://spectrum.adobe.com/) |
| [microsoft/fluentui](https://github.com/microsoft/fluentui) | The web implementation of Microsoft's cross-platform language. How tokens feed more than one platform. Design docs at [Fluent 2](https://fluent2.microsoft.design/) |
| [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | Code as the design. Copy components into your own project and change them for the product |
| [alphagov/govuk-frontend](https://github.com/alphagov/govuk-frontend) | The front end of UK government services. For content design and accessibility, read the [GOV.UK Design System](https://design-system.service.gov.uk/) first |

These three are entered through the documentation site. The right-hand column says what happened to the component repository, so you do not clone code that has already stopped:

| Documentation | Why to read it first |
|---|---|
| [Material Design 3](https://m3.material.io/) | The classic text on principles, motion, and accessibility. The web component library [material-web](https://github.com/material-components/material-web) is in maintenance mode |
| [Shopify Polaris](https://polaris.shopify.com/) | The fullest pairing of component usage, content strategy, design files, and implementation. The React repository was archived in 2025. The docs are still the best specimen to take apart |
| [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) | The platform rules for iOS and macOS. There is no matching open-source repository |

## Design-system toolchain

| Project | What it is good for |
|---|---|
| [storybookjs/storybook](https://github.com/storybookjs/storybook) | Run a component on its own, write its docs, and check its states. When you read someone else's library, Storybook is often the living document |
| [style-dictionary/style-dictionary](https://github.com/style-dictionary/style-dictionary) | Compile design tokens into styles for more than one platform. Start here to see how color and spacing travel from design into code |

## Open-source design tools

| Project | What it is good for |
|---|---|
| [penpot/penpot](https://github.com/penpot/penpot) | An open-source Figma. You can host it yourself |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | A hand-drawn whiteboard. Apache license |
| [tldraw/tldraw](https://github.com/tldraw/tldraw) | A minimal canvas. The best feel in this category |
| [FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD) | Open-source parametric 3D modeling, usable for industrial design |

## Information visualization and reference

| Project | What it is good for |
|---|---|
| [d3/d3](https://github.com/d3/d3) | The foundation library for data visualization. Worth knowing if you explain things visually |
| [observablehq/plot](https://github.com/observablehq/plot) | A chart library on top of D3, easier to use |
| [airbnb/visx](https://github.com/airbnb/visx) | Airbnb's visualization components |

Scroll narratives, motion components, and 3D on the web are in [Motion web design](motion-web-design.md). That list fits portfolios and immersive case studies. It does not replace the visualization libraries above.

## How to keep a collection

GitHub has Star Lists. After you sign in, open **Your stars** and make several lists. A useful split:

- `type` / `icons` / `design-systems` / `visualization` / `design-tools` / `ai-tools`

You can also keep a public repository called `design-resources` and maintain your own index in the README. The advantage is that you can write why you recommend a project. That travels further than a star.

---

*This list keeps changing. Open an Issue if something belongs here.*
