> [English](../en/docs/06-figma-introduction-to-design-systems.md) · 中文

# Figma 官方课程：Introduction to Design Systems

> 写给已经会用 Figma 样式和组件、想知道一套系统怎么搭起来的人。  
> 课程是英文的。这一页是大纲和入口，方便对照着看。

[设计系统调研](05-设计系统调研.md)是读别人已经公开的系统。这门课是另一条路：跟着一个虚拟产品，从「要不要做」走到在 Figma 里建库、写文档、发版本。两件事可以接在一起。先用这门课看清一层系统里有什么，再回到调研里拆 Material、Carbon 或 Polaris。

## 课程本身

- 官方总览：[Overview: Introduction to design systems](https://help.figma.com/hc/en-us/articles/14552901442839-Overview-Introduction-to-design-systems)
- 形式：4 篇书面课，外加 7 个视频，1 个 Community 文件
- 时长：大约 2 小时
- 适合：已经熟悉样式和组件的设计师；想知道系统怎么提高效率的管理者
- 贯穿案例：习惯应用 Habitz。设计师 Kai 和团队在多设备上发现主题不一致，团队变大之后也说不清共同语言
- 跟着做的文件：[Habitz design system](https://www.figma.com/community/file/1243224504456122927/habitz-design-system)。复制到自己的草稿里，原文件的历史和评论不会一起过来

官方说明里写过：写第 3 课时，Figma 还没有 Variables。2023 年 6 月之后补了 [Update 1: Tokens, variables, and styles](https://help.figma.com/hc/en-us/articles/18490793776023-Update-1-Tokens-variables-and-styles)。先看完第 3 课的样式，再看这次更新，才分得清 Styles 和 Variables 各管什么。

## 第 1 课：搞清它是什么

[Lesson 1: Welcome to design systems](https://help.figma.com/hc/en-us/articles/14552802134807-Lesson-1-Welcome-to-design-systems)

1. **设计系统是什么。** 不只是风格指南加组件库。风格指南管视觉语言：颜色、字体、语气。组件库管可复用的元素、布局和交互模式。系统要盖住整个产品。没有一套能适合所有人。
2. **你需要吗。** 收益是少做重复、交付更快、新人上手更快、设计和代码用同一套说法、有一个单一来源。该做的信号：界面不一致、多主题或多设备、同一零件造了好几遍、没有共同语言、上手慢。代价是要持续投入，短期看不出成绩，组织里也不容易推开。
3. **审计现有产品。** 先找设计、开发、客服里愿意一起看的人。把现有元素收齐，分类，标出重复、无障碍问题和不一致。审计结果可以拿去跟负责人谈。
4. **过程不是一条直线。** 批准、发现、定义、搭建、文档、维护、推广，会绕回来。它不是做完就结束的项目。

## 第 2 课：定义系统里有什么

[Lesson 2: Define your design system](https://help.figma.com/hc/en-us/articles/14552740206743-Lesson-2-Define-your-design-system)

1. **原则是「为什么」。** 它反映公司和产品拿什么做决定。跨团队先把说法摊开，再收成能执行的几条。一条原则要写清：它主张什么，对用户或业务有什么影响，一个具体动作是什么。Habitz 的例子是 “Be accessible and inclusive”。练习是用 FigJam 和团队写出至少 3 条。
2. **基础是「是什么」。** 视觉和交互的积木。课上重点是无障碍（永久、临时、情境性的障碍）、颜色（语义名、多主题、60/30/10、对比度）、字体（字体选择、字号尺度、按用途命名而不是只按层级）。其余还会碰到高度、图标、布局、栅格、间距和模式。
3. **文档是「怎么用」。** 写清目的、用法和不要怎么用。文档要跟着系统改。可以是画布上的注释、样式和组件的描述、命名、文章，或一个独立站点。
4. **流程是谁来改、谁来审、怎么维护、怎么发版本。** 没有这一层，库会停在某一次搭建。

## 第 3 课：在 Figma 里搭 Habitz

[Lesson 3: Build your design system](https://help.figma.com/hc/en-us/articles/14548865734679-Lesson-3-Build-your-design-system)

Habitz 当时人少、产品只有一个，所以先用一个文件当库。文件里分页：Welcome、Foundations、Components、Patterns。团队变大之后，才考虑把基础样式、图标、网页和移动端拆开。

1. **建库。** 分清样式、组件和库。库是把样式和组件发布给团队。组件可以按原子、分子、有机体来分层。命名要和开发对得上。
2. **做基础。** 间距用 8pt 网格、Layout Guides、Auto Layout。颜色做成 Color Styles，文字做成 Text Styles，高度做成 Effect Styles。图标做成带网格的组件集。
3. **做组件。** 用组件属性做 dayToggle，用变体做 actionPresentationCard。
4. **做模式。** 用已有组件拼出 daySelector，再做导航这类模式。

## 第 4 课：写下来，改下去，推出去

[Lesson 4: Document and manage your system](https://help.figma.com/hc/en-us/articles/14552804059927-Lesson-4-Document-and-manage-your-system)

1. **文档放在使用者找得到的地方。** 课里有一个在 Figma 里记录空间系统的例子。
2. **拿去给使用者试。** 让人用现有做法做一遍，再用系统做一遍，比较时间和是不是用对了。看他们在哪里拆掉组件。拆掉通常说明文档不清，或组件本身不对。反馈渠道可以是文件评论、问卷，或 FigJam 里的投票。
3. **版本和更新日志。** 库文件的改动用 Branching 分开做，再合并。
4. **在组织里推广。** 系统没人用，就还不是系统。

## 更新：令牌、变量和样式

[Update 1: Tokens, variables, and styles](https://help.figma.com/hc/en-us/articles/18490793776023-Update-1-Tokens-variables-and-styles)

设计令牌是给颜色、间距、字号这些值起一个可复用的名字，让设计和代码指向同一处。Habitz 的例子是：设计稿写成 25pt，代码却是 8pt 网格，开发把 25 当成新规则写了进去。令牌会拦住这种误会。

常见分三层：原始值（有哪些数）、语义（这个数用来做什么）、组件（用在哪一个零件上）。在 Figma 里，Variables 用来做令牌、别名，以及浅色和深色这类 Modes。Styles 仍适合渐变、多层阴影这种复合值。更新课会讲怎么从 Styles 迁到 Variables。

## 和调研作业怎么接

| 这门课 | 调研作业 |
|---|---|
| 自己搭一套的顺序 | 读一家已经公开的系统 |
| Habitz 是练习用的小产品 | Material、Carbon、Polaris 是真实样本 |
| 原则、基础、组件、文档、流程都走一遍 | [五个分析维度](05-设计系统调研.md)只拆你选的那一家 |

做完第 2 课，拿调研报告里的「设计原则」和「视觉基础」两节去对 Habitz 的原则和颜色。做完更新课，再看 Carbon 或 Material 的令牌是不是也分成原始值和语义名。
