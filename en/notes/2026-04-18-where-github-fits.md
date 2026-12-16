> [中文](../../notes/2026-04-18-github适配边界的再讨论.md) · English

# A reply to "GitHub is a bad fit for design project management"

> A structured answer to a popular criticism. The point is to draw Git's actual boundary.  
> 2026-04-18

## Where this started

Thinking about designers and GitHub, I kept meeting this claim: **Git's engineering genes do not suit design work, and they bind a designer's creativity.** The criticism has a real kernel. It also matches a real confusion designers feel when they first touch Git. A few of its logical steps still need to be cleaned up.

This note takes a typical version of the criticism apart, point by point, so other designers can judge more accurately: **on which dimensions Git fits a designer, and on which it does not.**

## The original claims

The piece made three criticisms:

1. **A technical clash.** Version control of binary assets is a disaster: storage swells, and there is no visual diff.
2. **A workflow clash.** Linear code review does not match divergent design thinking. The logic of a commit does not fit, and there is no environment for visual review.
3. **A cultural clash.** Extreme pragmatism eats innovation. Utility and creativity cancel each other.

The conclusion: **GitHub's underlying code logic and strict rules become a shackle on a design team's efficiency and invention.**

## A first pass

| The claim | My judgment | In short |
|---|---|---|
| 1. Binary version control is a disaster | Agree completely | Git's storage model was built for text. That is a hard fact |
| 2a. Commit logic and design thinking are misaligned | Agree | Engineering thought is discrete and nameable. Design thought is fluid and whole. The friction is real |
| 2b. There is no environment for visual review | Out of date | True in 2015. Not true in 2026 |
| 3. Pragmatism eats innovation | Disagree | Three logical problems |

Each one below.

## Where I agree: point 1 and point 2a

### Point 1 · the technical clash with binary assets

No argument. "Every edit stores the whole file again," "the repository swells," "there is no visual diff." Those are hard facts.

Git's storage model was built for text. That is not "badly designed." It is a **declared boundary.** Git LFS and similar tools ease the storage problem and do not create a visual diff. **An engineer can compare every character. A designer cannot compare every pixel.** That is a fundamental difference between the two fields.

### Point 2a · commit logic and design thinking

This sentence from the original catches a **deep difference in how the two kinds of thinking work**:

> "In exploration, a designer often makes global micro-adjustments, and it is hard to force a felt visual trial into a structured text commit."

Engineering thought is **discrete, nameable, like a state machine.** A commit message such as "fix the form validation" can describe the boundary of one change precisely.

Design thought is **fluid, whole, gestalt.** One visual adjustment may touch type size, spacing, color, and composition at once. Forcing that into a sequence of commits — "changed the type size," "adjusted the spacing" — distorts the designer's pace.

This is a **real friction** in using Git as a design tool. It should not be waved away.

## What needs correcting: point 2b is out of date

The criticism held in 2015. In **2026 it does not.** The GitHub ecosystem filled the gap.

In a modern front-end workflow, visual review exists, and it is more efficient than "send the client a PDF":

- **Automatic previews on GitHub Pages, Vercel, and Netlify.** Every push deploys. Anyone, including a non-technical client, can see the current visual state at a URL.
- **Preview deployments on a pull request.** Each PR gets its own preview, and the client can comment on it.
- **Storybook and Chromatic, tied to Git.** Component libraries have tools built for visual review, including automatic detection of visual regressions.
- **Visual regression testing.** Compare visual change and produce a report.

So this point **criticizes a GitHub that no longer exists.**

**An important limit.** This holds for design that can be shown on a web page. If you design printed books or physical industrial products, this toolchain does not help. That is a question about **what the design object is**, not a defect in GitHub. **Do not misread a tool's range as a tool's flaw.**

## The point that most needs questioning: "pragmatism eats innovation"

This passage has **three quiet logical slides.**

### Three problems

| Problem | What the original assumes | What is actually the case |
|---|---|---|
| A false opposition | "Looks good" and "is useful" are opposites | Great design is the two together |
| An axiom used as evidence | "Utility and creativity cancel when stacked" | A view inside some critical theory, not a general rule |
| A wrong cause | High cost of implementation makes designers abandon a breakthrough | A strong designer meets a limit with a creative compromise. The limit catalyzes the work |

### Why the three do not hold

**On the false opposition**

"Looks good" and "is useful" were never mutually exclusive. Apple's design, Muji's products, Dieter Rams's ten principles: **great design is the two together, not a choice of one.**

Real pragmatism does not oppose beauty. It opposes **decoration with no function under it.** Those are different ideas. Equating "pursue usefulness" with "abandon beauty" is a cartoon of pragmatism.

**On utility cancelling creativity**

The claim has a specific theoretical home, mostly in critiques of modernist functionalism. **It is not a general rule.** The counterexamples are everywhere:

- The Bauhaus pursued utility and made one of the most original visual languages of the twentieth century
- Don Norman's usability engineering set off a wave of invention across interaction design
- The open-source faces Inter and IBM Plex are extremely practical, and full of aesthetic ambition
- Figma itself is a pragmatist's product, and its design invention defined a field

**On implementation cost causing people to give up invention**

In the real world, **when a strong designer meets a limit of implementation, they find a creative compromise. They do not abandon the invention.**

The limit itself catalyzes creativity. Design history is full of this: Twitter's 140 characters, the iPhone's single button, the fixed size of a poster.

If a designer gives up a visual breakthrough because "the code would be hard to maintain," that is **a question of that designer's professional maturity**, not a question about GitHub.

## The deeper problem: a straw man

Besides those specific problems, the analysis has a deeper one. **It is hitting an imaginary opponent.**

No serious person claims that **all** design work should be managed on GitHub. The reasonable position has always been to admit Git's boundary.

| The position being refuted | The position a designer should actually hold |
|---|---|
| "All design work should be managed on GitHub" | Use layers. Different situations, different tools |
| "Designers should use Git the way engineers do, for every source file" | Git manages what it is good at (text). Binary files go to other tools |

The first two criticisms (technical clash, workflow clash) are aimed at **"stuff the PSD into Git,"** a position nobody holds. Attacking a position nobody holds is a **straw man.**

The discussion that is worth having: **in the situations where Git really fits (design output that is text), what does it mean for a designer?**

## A premise that was left unsaid

The original piece rests on an **unstated premise**:

> "Design project management" = "managing design source files"

That premise is worth challenging.

| Definition | Conclusion | Comment |
|---|---|---|
| Narrow: "manage the design source files" | Git does not fit | Nearly a tautology. Git was not built for binaries |
| Wide: "manage the whole design activity, including research, decisions, specifications, prototypes, documents, collaboration, and handing the work on" | Git has a value other tools do not | This is the discussion that matters |

On the narrow definition, the whole criticism repeats itself, because Git was not built for binaries.

On the wide definition, Git and GitHub offer **something the other tools do not**:

- Figma does not give you a history of decisions
- Notion does not give you a fine diff
- Dropbox does not give you collaboration you can trace
- Sending a file on WeChat does not give you a long structured accumulation

## A three-layer fit

From the analysis above, a **layered frame** for what Git is worth to a designer:

| Layer | What is in it | Fit with Git | What to do |
|---|---|---|---|
| Showing the work | Portfolio sites, publishing type and icon sets, open-sourcing a design system | Excellent | Use it |
| The work of making | Specifications, project logs, research notes, HTML prototypes, SVG icons | Excellent | Use it |
| The artifact itself | PSD, AI, INDD, large images, and other binary sources | Poor | Do not. Use another tool |

**The insight that matters:** the middle layer is the one most underestimated. A designer's output **is much more than the visual source file.** A large amount of high-value output (specifications, decisions, prototypes, documents) is text, and it fits Git.

## Where each tool stops

| Need | Figma | Notion | Dropbox | Git + GitHub |
|---|---|---|---|---|
| Collaborating on visual source files | Excellent | No | Weak | Poor |
| A fine diff of text | No | Weak | No | Excellent |
| Tracing a history of decisions | Weak | Fair | No | Excellent |
| Long structured accumulation | Weak | Strong | No | Excellent |
| Collaboration that can be public, across platforms | Fair | Fair | Poor | Excellent |

**These tools are not competing. They are dividing the work.**

"Manage the design source files" belongs to a specialist tool (Adobe CC version history, a DAM, Perforce). "Manage the design activity" belongs to Git and GitHub. Together they cover the whole need.

## The period we are in: AI makes the path continuous

One dimension the original piece does not mention, and that matters: **AI has sharply lowered the friction of "a designer writing documents."**

Writing documents used to hurt. Designers want to draw, not type. AI cuts the friction of turning thought into structured text:

- A spoken design critique can be turned into a structured decision record
- A sketched icon can be helped into an SVG description
- A lecture can take shape in conversation with a model

**The technical barrier to "working the way an engineer works" is being removed by AI.** In that setting, the question "does Git's demand for text burden a designer?" has to include AI's productivity. Many criticisms that held ten years ago do not hold now.

## A more balanced conclusion

If the original conclusion were rewritten:

| The original conclusion | What it should say |
|---|---|
| "GitHub's code logic and strict rules become a shackle on a design team's efficiency and invention" | "GitHub was not designed for designers. Once you see its boundary, it can be a distinct tool for managing design thinking" |
| The emphasis is on opposition | The emphasis is on a division of labor |
| The implication is "designers should be wary of GitHub" | The explicit claim is "on the layer of design output that is text, GitHub is enormously useful" |

## Why this kind of claim is worth answering carefully

A last note, one level up. Why not laugh the criticism off, or nod along.

| Reason | What it means |
|---|---|
| Teaching has an outside effect | A teacher's view reaches students. An analysis with a hole in the logic misleads the next designers |
| A risk of anti-intellectualism | "GitHub eats innovation" becomes an excuse not to learn a tool. That is especially harmful to young designers |
| A real discussion needs a real objection | Agreement is empty. A serious question is respect for serious thought |

## Closing

A designer facing GitHub should not choose between "embrace it all" and "reject it all." The mature position is to **see Git's boundary.** Let it do what it is good at (managing design thinking that has become text). Give what it is bad at to other tools (large files to a DAM or a cloud drive's version history, visual collaboration to Figma).

When a designer stops treating GitHub as "an engineer's colonial tool" and starts treating it as "one asset-management method in their own kit," a lot of the anxiety dissolves.

**The real question is not "does GitHub suit designers." It is "on which dimension, and in which way, GitHub can serve a designer."**

---

*A structured reply to a popular criticism, meant to give design education a more precise frame for judging tools. Other views and additions are welcome as Issues.*
