> [English](../en/hci/README.md#ch05) · 中文译文

# 5. 视觉表示（Visual Representation）

**来源**：The Encyclopedia of Human-Computer Interaction, 2nd Ed.
**Notion 原页面**：https://www.notion.so/22f5c8186c7c4da08b24ad31744856a4

---

  [Alan Blackwell](https://www.interaction-design.org/literature/author/alan-blackwell)
如何设计能让人类观看者尽可能高效地理解其含义的计算机显示界面？回答这个问题需要理解视觉表示（Visual Representation）——即在表面上创建标记及其被解读的原则。本文的分析探讨了屏幕设计中最重要的视觉表示原则，并通过图形用户界面（Graphical User Interfaces）早期历史中的示例进行介绍。在大多数情况下，这些原则是在完整的研究领域和专业技能中发展并详述的，例如排版学（Typography）、制图学（Cartography）、工程与建筑绘图（Engineering and architectural draughting）、艺术评论（Art criticism）以及符号学（Semiotics）。改进当前的惯例需要深厚的技能和理解。尽管如此，交互设计师（Interaction designers）在必要时应能够创造出新的视觉表示方式。
Introduction to Visual Representation by Alan Blackwell
Alan Blackwell on applying theories of Visual Representation

## 5.1 排版与文本（Typography and text）

多年来，计算机显示屏一直类似于纸质文档。这并不意味着它们过于简单或受到了不合理的限制。相反，现代工业社会的绝大多数方面都成功地利用纸质文档的表征惯例（Representational Conventions）得以实现，因此这些惯例显得非常强大。纸上的信息可以通过表格列、对齐、缩进、[强调（Emphasis）](https://www.interaction-design.org/literature/topics/emphasis)、边框和阴影来构建结构。所有这些都被整合到了计算机文本显示中。然而，交互惯例（Interaction Conventions）被限制在打字机的操作上，而非铅笔。输入的每个字符都会出现在特定的位置。位置可以被限定，就像在纸质表单上填写方框一样。此外，还可以使用屏幕标签或纸质覆盖层（Paper Overlays）来定义快捷命令键。与我们在纸上能做的事情相比，受限且令人沮丧的并非文本本身，而是键盘与文本的交互（Sellen and Harper 2001）。

尽管键盘交互存在限制，但计算机屏幕上的大多数信息仍然以文本形式呈现。排版（Typography）和 [平面设计（Graphic design）](https://www.interaction-design.org/literature/topics/graphic-design) 的惯例帮助我们将这些文本解读为仿佛在页面上一样，而人类读者则受益于数世纪以来文本文档设计的精进。文本本身（包括多种书写系统以及代数等专门的符号表示法）是一种视觉表征（Visual Representation），拥有其自身的研究和教育文献。包含带边框或着色区域且混合了图片、文本和图表元素（Diagrammatic Elements）的文档，可以根据杂志设计、海报广告、表单设计、教科书和百科全书的惯例来解读。屏幕表征的设计者应注意正确应用这些平面设计和排版专业的专业知识。页面的位置、排版网格（Typographic Grids）的使用以及特定体裁的插图惯例（Genre-specific Illustrative Conventions）都应被纳入考虑。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/grid_system.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.1**：来自 [网格（Grid）](https://www.interaction-design.org/literature/topics/grid-systems) 系统网站的当代示例

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/schrodinger-equation-example-of-symbolic-algebra-expression.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.2**：符号代数表达式（Symbolic Algebra Expression）示例（薛定谔方程的单粒子解）

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/table_layout_great_plague_of_london.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.3**：1665年伦敦瘟疫期间葬礼的表格布局

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gutenberg_bible_tabular_layout.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.4**：《古腾堡圣经》（Gutenberg Bible）第一页的表格布局：第一卷，旧约，圣杰罗姆书信。该圣经由 Johannes Gutenberg 于 1450 年代在德国美因茨印刷。

### 5.1.1 总结

大多数基于屏幕的信息是根据文本和排版规范（textual and typographic conventions）来解读的，其中图形元素（graphical elements）被排列在视觉网格（visual grid）之中，有时会使用标线和彩色边框（ruled and coloured borders）进行分隔或界定。

更多学习资源：
- [thegridsystem.org](http://www.thegridsystem.org/)
- [Resnick](https://www.interaction-design.org/references/authors/elizabeth_resnick.html), Elizabeth (2003): *Design for Communication: Conceptual Graphic Design Basics.* Wiley

## 5.2 地图与图表（Maps and graphs）

然而，计算机也获得了一套专业的视觉词汇（visual vocabulary）和惯例（conventions）。在基于文本的计算机终端（text-based computer terminal，或称“玻璃电传打字机” glass teletype）普及之前，阴极射线管显示器（cathode ray tube displays）已被用于显示示波器波形（oscilloscope waves）和雷达回波（radar echoes）。由于这两者与现有的纸质惯例相对应，因此很容易被解读。示波器使用水平时间轴（horizontal time axis）来追踪某个量随时间的变化，这一方法由 William Playfair 在其 1786 年的英国经济图表中率先提出。雷达屏幕显示物体相对于中心参考点的方向和距离，正如 1300 年的 Hereford Mappa Mundi 根据地点与耶路撒冷的近似方向和距离来组织地理位置一样。计算机上的许多视觉显示方式继续沿用这些古老但强大的发明——地图（map）和图表（graph）。特别是，第一个真正的大型软件项目 SAGE 防空系统，旨在以[增强（augmented）](https://www.interaction-design.org/literature/topics/augmented-reality)雷达屏幕的形式呈现数据——这是一种抽象地图，可以在其上叠加符号和文本。第一台图形计算机 Lincoln Laboratory Whirlwind 的创建初衷是为了显示地图，而非文本。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/playfair_timeseries_map_and_graph.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方[版权条款](https://www.interaction-design.org/about/terms-of-use)中的“例外”部分。
**图 5.5**：由 William Playfair 发明的用于时间序列数据（time series data）视觉呈现的技术。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/digital_oscilloscope.jpg)
作者/版权持有者：Premek. V. 提供。版权条款和许可：pd（公有领域 (Public Domain)，指共有财产且不含原创作者身份的信息）。
**图 5.6**：示波器屏幕上显示的时间序列数据。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/radar_0_hms_belfast.jpg)
作者/版权持有者：Remi Kaupp 提供。版权条款和许可：CC-Att-SA (Creative Commons Attribution-ShareAlike 3.0 Unported)。
**图 5.7**：1936 年建造的 HMS Belfast 上的早期雷达屏幕。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/weather_radar.jpg)
作者/版权持有者：NOAA 国家气象局提供。版权条款和许可：pd（公有领域 (Public Domain)，指共有财产且不含原创作者身份的信息）。
**图 5.8**：早期天气雷达——1960 年逼近英属洪都拉斯海岸的艾比飓风（Hurricane Abby）。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/hereford_mappa_mundi_1300.jpg)
作者/版权持有者：未知（待调查）。版权条款和许可：未知（待调查）。请参阅下方[版权条款](https://www.interaction-design.org/about/terms-of-use)中的“例外”部分。
**图 5.9**：1300 年的 Hereford Mappa Mundi，它根据地点与耶路撒冷的近似方向和距离来组织地理位置。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/ibm_sage_console_with_lightgun.jpg)
作者/版权持有者：Wikipedia 提供。版权条款和许可：未知（待调查）。请参阅下方[版权条款](https://www.interaction-design.org/about/terms-of-use)中的“例外”部分。
**图 5.10**：正在运行的 SAGE 系统。SAGE 系统使用光枪（light guns）作为交互设备。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/project_whirlwind.jpg)
作者/版权持有者：The MITRE Corporation。版权条款和许可：保留所有权利。经许可转载。请参阅下方[版权条款](https://www.interaction-design.org/about/terms-of-use)中的“例外”部分。
**图 5.11**：MIT Lincoln Laboratory 的 Whirlwind 计算机。

### 5.2.1 总结

基础的图示规范（diagrammatic conventions）依赖于表面方向与连续量（continuous quantity，如时间或距离）之间的量化对应（quantitative correspondence）。这些规范应遵循地图和图表已有的既定约定。

欲了解更多信息，请参阅：
[MacEachren](https://www.interaction-design.org/references/authors/alan_m__maceachren.html), Alan M. (2004): *How Maps Work: Representation, Visualization, and Design.* The Guilford Press

## 5.3 示意图（Schematic drawings）

Ivan Sutherland 使用 Whirlwind 的继任者 TX-2 进行的开创性博士研究引入了几种更先进的替代方案 (Sutherland 1963)。光笔（Light pen）的使用允许用户绘制任意线条，而无需依赖控制键来选择预定义选项。在 Sutherland 工作所在的麻省理工学院（MIT）的工程背景下，一个显而易见的应用是绘制工程图（Engineering drawings），例如图 13 中的梁桥。屏幕上的线条是实际梁结构的缩放版本，并且可以叠加文本信息以提供力学计算的细节。

这类平面图作为一种视觉表征（Visual representation），与地图密切相关。然而，地图的平面对应于一个连续表面，而工程图则不需要是连续的。每组连通组件必须共享相同的比例，但[留白（White space）](https://www.interaction-design.org/literature/topics/white-space) 则表示一种解释性中断（Interpretive break），从而使独立的表征能够潜在地共享同一个被分割的表面——这一惯例源于 1772 年 Diderot 的百科全书，该书在同一页上展示多个对象的图像，但将它们从任何共享的图像语境（Pictorial context）中分离出来。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/sutherland-sketchpad.jpg)
作者/版权持有者：Courtesy of Ivan Sutherland. 版权条款与许可：CC-Att-SA-3 (Creative Commons Attribution-ShareAlike 3.0)。
**图 5.12**：运行 Ivan Sutherland 的 Sketchpad 软件的 TX-2 图形计算机

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/sketchpad_cantilever_and_arch_bridges.jpg)
作者/版权持有者：Courtesy of Ivan Sutherland. 版权条款与许可：CC-Att-SA-3 (Creative Commons Attribution-ShareAlike 3.0)。
**图 5.13**：使用 Sutherland 的 Sketchpad 创建的力学图示例

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/diderot-plume-whitespace-as-secondary-notation.jpg)
作者/版权持有者：未知（待调查）。版权条款与许可：未知（待调查）。请参阅下方[版权条款](https://www.interaction-design.org/about/terms-of-use)中的“例外”部分。
**图 5.14**：摘自 Diderot 和 d'Alembert 的 $\textit{Encyclopédie}$，将图像元素与图表线条以及留白的类别化使用相结合。

### 5.3.1 总结（Summary）

工程制图规范（Engineering drawing conventions）允许以相对比例（relative scale）展示连接组件（connected components）的示意图（schematic views），并使用文本标注（text annotations）对部件进行标记。表示平面（representation plane）中的留白可以用来帮助读者区分各个元素，而不是直接代表物理空间（physical space）。

更多学习资源：
- 工程绘图教科书（Engineering draughting textbooks）
- [Ferguson](https://www.interaction-design.org/references/authors/eugene_s__ferguson.html), Eugene S. (1994): *Engineering and the Mind's Eye.* MIT Press

## 5.4 图像 (Pictures)

到目前为止，所举的例子可能显得相当抽象。最「自然」的视觉表征难道不就是你试图表达之物的照片吗？如果是这样，设计又有什么难的？只需对准相机拍照即可。图像似乎是自然且直观的，任何人应该都能理解其含义。当然，你可能希望图像更具艺术感或简单一些，但这并不是一个技术层面的问题，对吧？事实上，Ivan Sutherland 也提出了计算机屏幕作为艺术工具的潜在价值。他的 Sketchpad 系统曾被用来创建一段眨眼女孩的简单动画短片。我们可以通过这个例子来探讨，图像是否必然是「自然」的，以及在[交互设计 (Interaction Design)](https://www.interaction-design.org/literature/topics/interaction-design) 的语境下，选择或创建图像时涉及哪些设计因素。

我们不会将 Sutherland 笔下的女孩描述为「写实 (realistic)」的，但它是一个有效的女孩表征。事实上，它是一个极其出色的眨眼女孩表征，因为图像中的所有其他元素都完全是抽象且通用的。它使用了在我们的文化中被公认为代表眼睛、嘴巴等的常规图形词汇（graphic vocabulary）——这些元素不会吸引注意力，从而突出了眨眼的眼睛。如果改为使用一个真实人物的写实照片，图像的其他方面（具体到某个人）可能会分散观察者的注意力，从而削弱这一信息。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/resemblance_fallacy_visual_perception.jpg)
作者/版权持有者：Courtesy of Ivan Sutherland. 版权条款与许可：CC-Att-SA-3 (Creative Commons Attribution-ShareAlike 3.0)。
**图 5.15**：使用 Sketchpad 系统创建的 Sutherland 的「眨眼女孩」绘图

在考虑图像的设计方案时，重要的是要避免「相似性谬误 (Resemblance Fallacy)」，即认为绘图之所以能描绘真实的物体或场景，是因为观察者对平面图像的感知模拟了对真实场景的[视觉感知 (Visual Perception)](https://www.interaction-design.org/literature/topics/visual-perception)。在实践中，所有图像都依赖于视觉表征的惯例（conventions），并且它们是对与物理对象、场景和人物进行自然交互的相对较差的模拟。我们习惯于赞赏某些图像比其他图像更「写实」（如照片、光线追踪渲染 (ray-traced renderings) 的照片级渲染图、「古典大师」的油画），但这仅仅意味着它们更严格地遵循了一套特定的惯例。专业的设计师能够意识到广泛的图像惯例和选择。

作为不同图像惯例的例子，可以思考使用不同形式的艺术透视（perspective）来渲染场景的方式。线性透视 (Linear Perspective) 的发明引入了一种特定的惯例，它鼓励观察者将场景视为通过镜头或框架在头部保持不动的情况下所感知到的，因此近处的物体会占据视觉区域中不成比例的大部分空间。在此之前，图像表征更多地根据物体的重要性来改变其相对大小——这是一种「语义透视 (Semantic Perspective)」。由于摄影的普及，现代观察者倾向于认为相机镜头的透视是最自然的，但我们仍然理解并认可其他透视方式，例如像素艺术团体 eBoy 的等轴测透视 (Isometric Perspective)，这对电子游戏风格产生了深远影响。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/masolino-perspective-used-so-that-relative-size-shows-symbolic-importance.jpg)
作者/版权持有者：Courtesy of Masaccio (1401-1428). 版权条款与许可：pd (Public Domain (公共领域))
**图 5.16**：Masaccio 早期作品示例，展示了一种通过相对大小显示象征重要性的「透视」

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/eboy-ecity-isometric-perspective.jpg)
作者/版权持有者：eBoy.com. 版权条款与许可：All Rights Reserved. 经许可转载。详见下文[版权条款](https://www.interaction-design.org/about/terms-of-use)中的「例外」部分。
**图 5.17**：eBoy 团体使用的严格等轴测透视示例

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/masaccio-linear-perspective.jpg)
作者/版权持有者：Courtesy of Masaccio (1401-1428). 版权条款与许可：pd (Public Domain (公共领域))
**图 5.18**：Masaccio 的成熟作品《税金 (The Tribute Money)》，展示了线性透视

与大多数图像表征惯例一样，新的透视渲染惯例被发明出来，并因其准确性而获得专业共识的认可，随后才被非专业的读者缓慢接受。关于首选透视的共识在不同文化和历史时期之间发生偏移。如果假设今天的惯例是技术演进的最终且完美的产品，那就太天真了。与文本一样，我们如此习惯于解释这些表征，以至于对其中的人工痕迹（artifice）视而不见。但专业艺术家充分意识到他们所使用的惯例，即使这些惯例包含机械元素——照片的构图方式会改变其含义，而熟练的铅笔画完全不同于视觉边缘检测阈值 (visual edge-detection thresholds)。一个优秀的图像表征不需要模拟视觉体验，就像一幅优秀的独角兽画作不需要像一只真实的独角兽一样。在设计用户界面时，所有这些技术都可以使用，而且新的图像渲染风格也在不断被引入。

### 5.4.1 总结

图像表征（Pictorial representations），包括线描图（line drawings）、绘画（paintings）、透视渲染图（perspective renderings）和照片（photographs），其意义依赖于共享的解释惯例（shared interpretive conventions）。将屏幕表征（screen representations）简单地视为物理世界经验的模拟（simulations of experience in the physical world）是过于天真的。

延伸阅读：
- [Micklewright](https://www.interaction-design.org/references/authors/keith_micklewright.html), Keith (2005): *Drawing: Mastering the Language of Visual Expression.* Harry N. Abrams
- [Stroebel](https://www.interaction-design.org/references/authors/leslie_stroebel.html), Leslie, [Todd](https://www.interaction-design.org/references/authors/hollis_todd.html), Hollis and [Zakia](https://www.interaction-design.org/references/authors/richard_zakia.html), Richard (1979): *Visual Concepts for Photographers.* Focal Press

## 5.5 节点-链路图（Node-and-link diagrams）

当给计算机科学家一支铅笔时，他们的第一反应似乎就是画一些方框并用线将它们连接起来。这些节点-链路图（node and link diagrams）可以根据算法研究中基础的图结构（graph structures）来分析（但与被称为“图”或“图表”的视觉表示形式无关）。这种连通图（connectivity diagrams）的前身可见于电路原理图（electrical circuit schematics），在电路图中，组件的精确位置和导线长度可以随意布置，因为它们与电路功能无关。另一个为 TX-2 开发的早期程序是由 Ivan Sutherland 的弟弟 Bert 开发的，它允许用户创建此类电路图。节点-链路连通图的显著特点是，由于每个节点的位置与电路的运行无关，因此它可以被用来承载其他信息。Marian Petre 对电子工程师工作的研究（Petre 1995）记录了他们如何以对人类读者有意义但对计算机无意义的方式布置组件——就像 Diderot 对象之间的空白一样，这是一种“二次符号（secondary notation）”——即利用平面来辅助读者，而这种辅助与技术内容本身无关。

电路连通图最广泛的普及是通过由电气工程师 Henry Beck 发明的伦敦地铁图（London Underground diagram）实现的。该图利用了大多数地铁乘客只关心车站的顺序和连通性，而非地理位置这一事实，从而使之前的地图变得清晰。（遗憾的是，由于人们普遍认为“图/图表（diagram）”是技术性的且难以理解，导致大多数人将其描述为伦敦地铁“地图（map）”，尽管 Beck 坚持使用他最初的术语）。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/london_underground_map_1933.jpg)
作者/版权持有者：Courtesy of Harry C. Beck and possibly F. H. Stingemore, born 1890, died 1954. Stingmore designed posters for the Underground Group and London Transport 1914-1942. 版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.19**：Henry Beck 的伦敦地铁图 (1933)

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/arpanet-node-link-diagram.jpg)
作者/版权持有者：Computer History Museum, Mountain View, CA, USA. 版权条款和许可：保留所有权利。经许可转载。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.20**：计算专业人员经常绘制的节点-链路图

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/london_underground_map_1932.jpg)
作者/版权持有者：Courtesy of Harry C. Beck and possibly F. H. Stingemore, born 1890, died 1954. Stingmore designed posters for the Underground Group and London Transport 1914-1942. 版权条款和许可：未知（待调查）。请参阅下方 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.21**：在 Beck 的图表设计之前印刷的伦敦地铁网络图 (1932)

### 5.5.1 总结

节点-链路图（Node and Link Diagrams）仍被广泛认为过于专业，难以被大众接受。尽管如此，它们能够清晰地呈现关于顺序和关系的信息，特别是如果考虑到允许用户指定位置的价值时。

更多学习资源：
- 图表表示法（Diagrammatic representation）相关书籍
- [Lowe](https://www.interaction-design.org/references/authors/ric_lowe.html), Ric (1992): *Successful Instructional Diagram.*

## 5.6 图标与符号（Icons and symbols）

地图经常使用符号来表示特定类型的地标（Landmark）。有时这些符号具有可识别的图像特征（如树木和教堂的标准符号），但有些则是相当任意的约定（Arbitrary conventions）（如火车站的符号）。随着 20 世纪 70 年代计算机显示分辨率（Resolution）的提高，通过增加细节，可以区分更多种类的符号，例如 MIT 的空间数据管理系统（Spatial Data Management System, SDMS），该系统使用不同类型的船舶符号来绘制海战场景。然而，图像（Pictures）与符号（Symbols）之间的分界线是模糊的。儿童画房子时经常使用约定俗成的符号（门、四个窗户、三角形屋顶和烟囱），无论他们自己的房子是否有两层楼或壁炉。拉丁字母是与音标含义完全任意相关的形状，但韩语字母表更容易学习，因为其形式模仿了发音时的口型。符号学（Semiotics）领域提供了分析标记与意义对应关系的复杂方法。在大多数情况下，交互设计师（Interaction designer）最好的方法就是直接采用熟悉的约定。当这些约定不存在时，设计任务将更具挑战性。

目前尚不清楚参与 Xerox Star 开发的哪位设计师首次将“图标（Icon）”一词用于代表不同类型系统对象（System object）的微小图片。David Canfield Smith 巧妙地将其描述为类似于宗教圣像（Religious icons），他认为圣像代表的是（抽象的）精神概念。但“icon”在符号学中也是一个专业术语。遗憾的是，Xerox 团队中很少有人对符号学有深入的理解。真正建立起此后影响该领域的视觉词汇（Visual vocabulary）的是美术博士 Susan Kare 在 Apple Macintosh 上的设计工作。Horton (1994) 等作者提供了一些通用建议原则，但图标的成功设计仍然是零星的。许多软件发行商简单地选择一个令人记忆深刻的品牌标志，而另一些人则严重误判了合适的对应关系（我最喜欢的笑话是一个软件工程工具，它使用一堆硬币来访问“更改（change）”命令）。

有观点认为，图标由于是图像化的（Pictorial），因此比文本更容易理解，且不识字的儿童或不同语言的说话者因此可能在不具备阅读能力的情况下使用计算机。在实践中，大多数图标仅仅是为文本标签增加装饰，而那些旨在自解释（Self-explanatory）的图标必须辅以文本工具提示（Tooltips）。早期的 Macintosh 图标尽管优雅，但出人意料地容易被误解。我认识的一位博士毕业生认为 Macintosh 的文件夹符号是一个公文包（文件夹标签看起来像个把手），这样她就可以将文件放入其中并随身携带。虽然这种认知是错误的，但从未给她带来麻烦——只要应用一致，任何对应关系都能发挥作用。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/icon-in-the-original-sense.jpg)
版权条款与许可：pd (Public Domain (公共领域 (信息为公共财产且不包含原始作者身份)))。
**图 5.22**：在艺术领域，Icon（源自希腊语 eikon，“图像”）通常指东正教、东方正教会和东仪天主教会管辖范围内的宗教绘画。这里是一幅来自西奈山圣凯瑟琳修道院的 6 世纪蜡画圣像（Encaustic icon）。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/pictorial_icons_lisa_visualization.jpg)
作者/版权持有者：Apple Computer, Inc. 版权条款与许可：All Rights Reserved. 经许可转载。详见下文 [版权条款](https://www.interaction-design.org/about/terms-of-use) 中的“例外”部分。
**图 5.23**：在计算领域，David Canfield Smith 将计算机图标描述为类似于宗教圣像，他认为圣像代表的是（抽象的）精神概念。

### 5.6.1 总结

设计简单且易记的视觉符号（Visual Symbols）是一项高级的平面设计（Graphic Design）技能。遵循既定惯例是最简单的选择，但在设计新符号时，必须意识到预期的对应关系（Correspondence）类型——是象形的（Pictorial）、符号的（Symbolic）、换喻的（Metonymic，例如用钥匙代表锁定）、古怪的助记（Mnemonic）方式，但可能不应使用单一语言的双关语（Monolingual Puns）。

更多学习资源：
[Napoles](https://www.interaction-design.org/references/authors/veronica_napoles.html), Veronica (1987): *Corporate Identity Design.*

## 5.7 视觉隐喻（Visual metaphor）

Xerox Star/Alto 和 Apple Lisa/Macintosh 那些雄心勃勃的图形设计，是首批面向大众市场的视觉界面。由于这些产品是面向办公专业人士销售的，因此将它们比作办公桌面的“表层叙事（cover story）”成了一种便捷的解释手段。当然，正如当时经常被指出的那样，这些界面的行为与真实的桌面完全不同。如果将文件删除的助记符号（mnemonic symbol，即废纸篓）解释为放置在桌面上的物体，那就太荒谬了。而且没有人能解释为什么桌子上会有窗口（window）——这个名称实际上源于实现它们所使用的图形架构中的“裁剪窗口（clipping window）”；直到后来，它们才被解释为像桌面上的纸张）。Alan Kay 和 Ted Nelson 等知名人士立即提出批评，认为与物理对象的严格类比对应（analogical correspondence）将成为阻碍而非指导。尽管如此，在许多年里，桌面隐喻背后的[营销](https://www.interaction-design.org/literature/topics/marketing)故事一直被严肃对待，尽管随后所有试图通过更复杂的视觉[类比](https://www.interaction-design.org/literature/topics/analogies)（如 General Magic 和 Microsoft Bob）来改进 Macintosh 设计的尝试都失败了。

通过理解“桌面”所使用的表征惯例（representational conventions），可以对其进行更有成效的分析（和扩展）。桌面上的图标和窗口的大小和位置并没有实际意义，它们之间没有连接，也没有视觉透视，因此它既不是地图、图表，也不是图片。其真正的价值在于它在多大程度上允许次级记号（secondary notation），让用户通过按照自己的意愿排列项目来创建自己的含义。窗口边界将屏幕区域分隔成不同的图像、文本或符号上下文，类似于教科书或杂志的排版页面设计。图标使用各种惯例来表示与软件操作和/或公司品牌的符号对应，但它们仅在偶尔或偶然的情况下被组织成更复杂的符号学结构（semiotic structures）。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/apple-icons-meaing-correspondence-pictorial-rendering-natural-analogy.jpg)
作者/版权持有者：Apple Computer, Inc 和 Computer History Museum, Mountain View, CA。版权条款和许可：保留所有权利。经许可转载。详见下文[版权条款](https://www.interaction-design.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/visual-representation#copyrightNotice)中的“例外”部分。
**图 5.24**：Apple 在 1983 年将视觉隐喻作为 Lisa 电脑的核心优势进行营销。这则广告称“你可以像在办公桌前一样，以同样熟悉的方式使用 Lisa”。然而，Carroll 和 Mazur (1986) 的一项对照研究发现，关于立即熟悉操作的说法可能被夸大了。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/xerox_alto_closeup.jpg)
版权条款和许可：pd (Public Domain (公共领域（通用财产且不含原创作者身份的信息）))。
**图 5.25**：Xerox Alto 和 Apple Lisa 是早期的产品，其位图显示（bitmapped displays）允许将图像图标作为“桌面隐喻”中的助记线索。

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/apple_lisa.jpg)
作者/版权持有者：Courtesy of Mschlindwein。版权条款和许可：CC-Att-SA (Creative Commons Attribution-ShareAlike 3.0 Unported)。
**图 5.26**：Apple Lisa

### 5.7.1 总结

视觉表征理论（Theories of Visual Representation）而非视觉隐喻理论（Theories of Visual Metaphor），是解释传统的 Macintosh/Windows “桌面（Desktop）”的最佳方法。目前该领域仍有巨大的改进空间。

延伸阅读：
[Blackwell](https://www.interaction-design.org/references/authors/alan_blackwell.html), Alan (2006): *The [*reification*](https://www.interaction-design.org/literature/topics/reification)* of metaphor as a design tool*. In [ACM Transactions on Computer-Human Interaction](https://www.interaction-design.org/references/periodicals/acm_transactions_on_computer-human_interaction.html), 13 (4) pp. 490-530

### 5.8 视觉表征的统一理论（Unified theories of visual representation）

本文的分析探讨了屏幕设计中最重要的视觉表征原则，并结合图形用户界面（Graphical User Interfaces, GUI）早期历史的示例进行了介绍。在大多数情况下，这些原则是在整个研究领域和专业技能中发展并完善的——包括排版学（Typography）、制图学（Cartography）、工程与建筑绘图（Engineering and Architectural Draughting）、艺术评论（Art Criticism）以及符号学（Semiotics）。改进当前的约定（Conventions）需要深厚的技能与理解。尽管如此，交互设计师在必要时应当能够创造新的视觉表征。

一种方法是对视觉语言（Visual Language）、信息设计（Information Design）、符号系统（Notations）或图表（Diagrams）采取整体视角（Holistic Perspective）。这些领域的专业研究社区探讨了从低层级的[视觉感知（Visual Perception）](https://www.interaction-design.org/literature/topics/perception)到视觉文化（Visual Culture）批判的许多相关因素。在所有这些研究中，必要时需要忽略（或不被干扰）技术和营销层面的主张，并记住所有的视觉表征简单来说就是表面上的标记（Marks on a surface），旨在与读者所理解的事物相对应。表面的两个维度可以被设定为与物理空间（如地图）、对象的维度、绘画透视（Pictorial Perspective）或连续的抽象量表（Abstract Scales，如时间或数量）相对应。表面还可以被划分为应被不同解读的区域（Regions）。在任何区域内，元素可以通过对齐、分组、连接或包含来表达它们之间的关系。在每种情况下，这种排列方式与预期解读之间的对应关系，必须通过约定、解释，或从平面上标记的结构和感知属性中推导而出。最后，任何单个元素都可以根据许多不同的符号学对应原则（Semiotic Principles of Correspondence）被赋予意义。

下表总结了上述的整体视角，主要借鉴了 Bertin, Richards, MacEachren, Blackwell & Engelhardt 以及 Engelhardt 的研究工作。

进一步学习：
[Engelhardt](https://www.interaction-design.org/references/authors/yuri_engelhardt.html), Yuri (2002). *The Language of Graphics. A framework for the analysis of syntax and meaning in maps, charts and diagrams (PhD Thesis)*. University of Amsterdam

|  | **图形资源（Graphic Resources）** | **对应关系（Correspondence）** | **设计用途（Design Uses）** |
|---|---|---|---|
| 标记 (Marks) | 形状<br>方向<br>尺寸<br>纹理<br>饱和度<br>颜色<br>线条 | 字面对应（Literal，对物理特征的视觉模仿）<br>映射（Mapping，数量、相对比例）<br>约定俗成（Conventional，任意性） | 标记位置，识别类别（形状、纹理、颜色）<br>指示方向（方向、线条）<br>表达量级（饱和度、尺寸、长度）<br>简单符号和颜色代码 |
| 符号 (Symbols) | 几何元素<br>字母形式<br>标志（Logos）和图标（Icons）<br>图像元素<br>连接元素 | 拓扑对应（Topological，链接）<br>描绘性对应（Depictive，绘画约定）<br>比喻性对应（Figurative，换喻、视觉双关）<br>内涵性对应（Connotative，专业与文化关联）<br>后天习得（Acquired，专业素养） | 文本和符号计算<br>图表元素<br>品牌塑造<br>视觉修辞（Visual Rhetoric）<br>区域定义 |
| 区域 (Regions) | 对齐网格<br>边界和框架<br>区域填充<br>留白（White space）<br>格式塔整合（Gestalt integration） | 包含关系（Containment）<br>分离关系（Separation）<br>框架化（Framing，构图、摄影）<br>分层（Layering） | 识别共同成员身份<br>在面板中隔离或嵌套多种表面约定<br>容纳标签、标题或图例 |
| 表面 (Surfaces) | 平面<br>承载标记的物质对象（纸张、石头）<br>安装、方向和显示上下文<br>显示介质 | 字面对应（地图）<br>欧几里得对应（Euclidean，比例和角度）<br>度量对应（Metrical，定量轴）<br>并列或有序（区域、目录）<br>意象图式（Image-schematic）<br>具身/情境化（Embodied/Situated） | 排版布局<br>图表和图表<br>关系图<br>视觉界面<br>次级符号系统<br>标志和显示屏 |

**表 5.1**：通过不同的对应系统将图形表征应用于设计的总结

![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/explore-visualization-with-mouse.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/all-gapminder-regions.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/all-regions-grey-overlay.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-borders-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-tabs-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-checkboxes-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-playbutton-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-bubbles-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-axes-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-panels-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-timescale-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-slider-region.gif)
![](https://public-media.interaction-design.org/images/encyclopedia/visual_representation/gapminder2/gapminder-map-region.gif)
**表 5.2**：来自 gapminder.org 网站的截图，展示了页面不同部分使用的各种对应约定

为了举例说明如何分析（或反向设计）一个复杂的视觉表征，请考虑乐谱（Musical scores）的情况。乐谱由纸张表面上的标记组成，装订成多页的书册，放置在表演者面前触手可及的谱架上。每页在垂直方向上被分为若干个区域，通过留白和网格对齐线索在视觉上进行分隔。这些区域是有序的，页面顶部的区域首先出现。每个区域包含两个定量轴，水平轴代表时间长度，垂直轴代表音高（Pitch）。垂直轴由线条分割，以对音高类（Pitch class）进行分类。放置在给定 x-y 位置的符号表示在特定时间启动的特定音高声音。一套约定俗成的符号集指示声音的持续时间。所有元素均未使用颜色、饱和度或纹理的变化。大量文本标签和注释符号被用于详细阐述这些基本元素。音乐也可以且确实使用许多其他视觉表征来表达（例如，参见 Duignan 关于数字音乐处理中所用表征的综述）。

## 5.9 更多学习资源

本文中所使用的早期计算机表示（computer representations）的历史示例主要源自 Sutherland (Ed. Blackwell and Rodden 2003), Garland (1994) 以及 Blackwell (2006)。其他领域关于视觉表示（visual representation）的历史回顾包括 Ferguson (1992), Pérez-Gómez and Pelletier (1997), McCloud (1993) 以及 Tufte (1983)。关于人类感知原则（human perceptual principles）的综述可见于 Gregory (1970), Ittelson (1996), Ware (2004) 以及 Blackwell (2002)。关于与视觉表示交互原则的建议广泛分布在 [HCI](https://www.interaction-design.org/literature/topics/human-computer-interaction)（人机交互）文献中，其中的经典著作包括 Norman (1988), Horton (1994), Shneiderman ( Shneiderman and Plaisant 2009, Card et al 1999, Bederson and Shneiderman 2003) 以及 Spence (2001)。Green 的符号认知维度（Cognitive Dimensions of Notations）框架多年来为交互式视觉表示中的设计参数（design parameters）提供了一套系统化的分类方法，Blackwell and Green (2003) 中对此提供了简要介绍。

关于视觉表示主题的研究经常在以下会议上发表：Diagrams 系列会议（特别侧重于 [认知科学（cognitive science）](https://www.interaction-design.org/literature/topics/cognitive-science)）、InfoDesign 和 Vision Plus 会议（侧重于图形和排版信息设计）、Visual Languages and Human-Centric Computing 研讨会（侧重于软件工具和开发），以及 InfoVis 和 Information Visualisation 会议（侧重于定量和科学数据可视化（data visualisation））。

### 5.9.0.1 IV - 国际信息可视化会议 (International Conference on Information Visualization)

[2008](https://www.interaction-design.org/references/conferences/iv_2008_-_12th_international_conference_on_information_visualisation.html)[2007](https://www.interaction-design.org/references/conferences/iv_2007_-_11th_international_conference_on_information_visualisation.html)[2006](https://www.interaction-design.org/references/conferences/iv_2006_-_10th_international_conference_on_information_visualisation.html)[2005](https://www.interaction-design.org/references/conferences/iv_2005_-_9th_international_conference_on_information_visualisation.html)[2004](https://www.interaction-design.org/references/conferences/iv_2004_-_8th_international_conference_on_information_visualisation.html)[2003](https://www.interaction-design.org/references/conferences/iv_2003_-_seventh_international_conference_on_information_visualization.html)[2002](https://www.interaction-design.org/references/conferences/iv_2002.html)[2001](https://www.interaction-design.org/references/conferences/iv_2001.html)[2000](https://www.interaction-design.org/references/conferences/iv_2000.html)[1999](https://www.interaction-design.org/references/conferences/iv_1999.html)[1998](https://www.interaction-design.org/references/conferences/iv_1998.html)

### 5.9.0.2 DIAGRAMS - 图表理论与应用国际会议 (International Conference on the Theory and Application of Diagrams)

[2008](https://www.interaction-design.org/references/conferences/diagrams_2008_-_diagrammatic_representation_and_inference_-_5th_international_conference.html)[2006](https://www.interaction-design.org/references/conferences/diagrams_2006_-_diagrammatic_representation_and_inference_-_4th_international_conference.html)[2004](https://www.interaction-design.org/references/conferences/diagrams_2004_-_diagrammatic_representation_and_inference_-_third_international_conference.html)[2002](https://www.interaction-design.org/references/conferences/diagrams_2002_-_diagrammatic_representation_and_inference_-_second_international_conference.html)[2000](https://www.interaction-design.org/references/conferences/diagrams_2000_-_theory_and_application_of_diagrams_-_first_international_conference.html)

### 5.9.0.3 VL-HCC - 视觉语言与以人为中心的计算研讨会（Symposium on Visual Languages and Human Centric Computing）

[2008](https://www.interaction-design.org/references/conferences/vl-hcc_2008_-_ieee_symposium_on_visual_languages_and_human-centric_computing.html)[2007](https://www.interaction-design.org/references/conferences/vl-hcc_2007_-_ieee_symposium_on_visual_languages_and_human-centric_computing.html)[2007](https://www.interaction-design.org/references/conferences/vl-hcc_07_-_proceedings_of_the_vll_2007_workshop_on_visual_languages_and_logic_-_part_of_the_2007_ieee_symposium_on_visual_languages_and_human_centric_computing.html)[2006](https://www.interaction-design.org/references/conferences/vl-hcc_2006_-_ieee_symposium_on_visual_languages_and_human-centric_computing.html)[2005](https://www.interaction-design.org/references/conferences/vl-hcc_2005_-_ieee_symposium_on_visual_languages_and_human-centric_computing.html)[2004](https://www.interaction-design.org/references/conferences/vl-hcc_2004_-_ieee_symposium_on_visual_languages_and_human-centric_computing.html)[2003](https://www.interaction-design.org/references/conferences/hcc_2003_-_ieee_symposium_on_human_centric_computing_languages_and_environments.html)[2002](https://www.interaction-design.org/references/conferences/hcc_2002_-_ieee_cs_international_symposium_on_human-centric_computing_languages_and_environments.html)[2001](https://www.interaction-design.org/references/conferences/hcc_2001_-_ieee_cs_international_symposium_on_human-centric_computing_languages_and_environments.html)[2000](https://www.interaction-design.org/references/conferences/vl_2000.html)[1999](https://www.interaction-design.org/references/conferences/vl_1999.html)[1998](https://www.interaction-design.org/references/conferences/vl_1998.html)[1997](https://www.interaction-design.org/references/conferences/vl_1997.html)[1996](https://www.interaction-design.org/references/conferences/vl_1996.html)[1995](https://www.interaction-design.org/references/conferences/vl_1995.html)[1994](https://www.interaction-design.org/references/conferences/vl_1994.html)[1993](https://www.interaction-design.org/references/conferences/proceedings_of_the_1993_ieee_workshop_on_visual_languages.html)[1992](https://www.interaction-design.org/references/conferences/proceedings_of_the_1992_ieee_workshop_on_visual_languages.html)[1991](https://www.interaction-design.org/references/conferences/vl_1991.html)[1990](https://www.interaction-design.org/references/conferences/vl_1990.html)

### 5.9.0.4 InfoVis - IEEE 信息可视化（Information Visualization）研讨会

[2005](https://www.interaction-design.org/references/conferences/infovis_2005_-_ieee_symposium_on_information_visualization.html)[2004](https://www.interaction-design.org/references/conferences/infovis_2004_-_10th_ieee_symposium_on_information_visualization.html)[2003](https://www.interaction-design.org/references/conferences/infovis_2003_-_9th_ieee_symposium_on_information_visualization.html)[2002](https://www.interaction-design.org/references/conferences/infovis_2002_-_2002_ieee_symposium_on_information_visualization.html)[2001](https://www.interaction-design.org/references/conferences/infovis_2001.html)[2000](https://www.interaction-design.org/references/conferences/infovis_2000.html)[1999](https://www.interaction-design.org/references/conferences/infovis_1999.html)[1998](https://www.interaction-design.org/references/conferences/infovis_1998_-_ieee_symposium_on_information_visualization.html)[1997](https://www.interaction-design.org/references/conferences/infovis_1997_-_ieee_symposium_on_information_visualization.html)1995

## 5.10 参考文献（References）

[Anderson](https://www.interaction-design.org/references/authors/michael_anderson.html), Michael, [Meyer](https://www.interaction-design.org/references/authors/bernd_meyer.html), Bernd and [Olivier](https://www.interaction-design.org/references/authors/patrick_olivier.html), Patrick (2002): *Diagrammatic Representation and Reasoning.* London, UK,
[Bederson](https://www.interaction-design.org/references/authors/benjamin_b__bederson.html), Benjamin B. and [Shneiderman](https://www.interaction-design.org/references/authors/ben_shneiderman.html), Ben (2003): *The Craft of *[*Information Visualization*](https://www.interaction-design.org/literature/topics/information-visualization)*: Readings and Reflections.* Morgan Kaufman Publishers
[Bertin](https://www.interaction-design.org/references/authors/jacques_bertin.html), Jacques (1967): *Semiology of Graphics: Diagrams, Networks, Maps (Sémiologie graphique: Les diagrammes - Les réseaux - Les cartes). English translation by W. J. Berg.* Madison, WI, USA, University of Wisconsin Press
[Blackwell](https://www.interaction-design.org/references/authors/alan_blackwell.html), Alan (2002): Psychological perspectives on diagrams and their users. In: [Anderson](https://www.interaction-design.org/references/authors/michael_anderson.html), Michael, [Meyer](https://www.interaction-design.org/references/authors/bernd_meyer.html), Bernd and [Olivier](https://www.interaction-design.org/references/authors/patrick_olivier.html), Patrick (eds.). "Diagrammatic Representation and Reasoning". London, UK: pp. 109-123
[Blackwell](https://www.interaction-design.org/references/authors/alan_blackwell.html), Alan (2006): *The reification of metaphor as a design tool*. In [ACM Transactions on Computer-Human Interaction](https://www.interaction-design.org/references/periodicals/acm_transactions_on_computer-human_interaction.html), 13 (4) pp. 490-530
[Blackwell](https://www.interaction-design.org/references/authors/alan_blackwell.html), Alan and [Engelhardt](https://www.interaction-design.org/references/authors/yuri_engelhardt.html), Yuri (2002): A Meta-Taxonomy for Diagram Research. In: [Anderson](https://www.interaction-design.org/references/authors/michael_anderson.html), Michael,[Meyer](https://www.interaction-design.org/references/authors/bernd_meyer.html), Bernd and [Olivier](https://www.interaction-design.org/references/authors/patrick_olivier.html), Patrick (eds.). "Diagrammatic Representation and Reasoning". London, UK: pp. 47-64
[Blackwell](https://www.interaction-design.org/references/authors/alan_blackwell.html), Alan and [Green](https://www.interaction-design.org/references/authors/t__r__g__green.html), T. R. G. (2003): Notational Systems - The Cognitive Dimensions of Notations Framework. In: [Carroll](https://www.interaction-design.org/references/authors/john_m__carroll.html), John M. (ed.). "HCI Models, Theories, and Frameworks". San Francisco: Morgan Kaufman Publisherspp. 103-133
[Carroll](https://www.interaction-design.org/references/authors/john_m__carroll.html), John M. and [Mazur](https://www.interaction-design.org/references/authors/sandra_a__mazur.html), Sandra A. (1986): *LisaLearning*. In [Computer](https://www.interaction-design.org/references/periodicals/computer.html), 19 (11) pp. 35-49
[Engelhardt](https://www.interaction-design.org/references/authors/yuri_engelhardt.html), Yuri (2002). *The Language of Graphics. A framework for the analysis of syntax and meaning in maps, charts and diagrams (PhD Thesis)*. University of Amsterdam
[Ferguson](https://www.interaction-design.org/references/authors/eugene_s__ferguson.html), Eugene S. (1994): *Engineering and the Mind's Eye.* MIT Press
[Garland](https://www.interaction-design.org/references/authors/ken_garland.html), Ken (1994): *Mr. Beck's Underground Map.* Capital Transport Publishing
[Goodman](https://www.interaction-design.org/references/authors/nelson_goodman.html), Nelson (1976): *Languages of Art.* Hackett Publishing Company
[Gregory](https://www.interaction-design.org/references/authors/richard_l__gregory.html), Richard L. (1970): *The Intelligent Eye.* London, Weidenfeld and Nicolson
[Horton](https://www.interaction-design.org/references/authors/william_horton.html), William (1994): *The Icon Book: Visual Symbols for Computer Systems and Documentation.* John Wiley and Sons
[Ittelson](https://www.interaction-design.org/references/authors/w__h__ittelson.html), W. H. (1996): *Visual perception of markings*. In [Psychonomic Bulletin & Review](https://www.interaction-design.org/references/periodicals/psychonomic_bulletin_%26_review.html), 3 (2) pp. 171-187
[Lowe](https://www.interaction-design.org/references/authors/ric_lowe.html), Ric (1992): *Successful Instructional Diagram.*
[MacEachren](https://www.interaction-design.org/references/authors/alan_m__maceachren.html), Alan M. (2004): *How Maps Work: Representation, Visualization, and Design.* The Guilford Press
[Mccloud](https://www.interaction-design.org/references/authors/scott_mccloud.html), Scott (1994): *Understanding Comics: The Invisible Art.* Harper Paperbacks
[Micklewright](https://www.interaction-design.org/references/authors/keith_micklewright.html), Keith (2005): *Drawing: Mastering the Language of Visual Expression.* Harry N. Abrams
[Napoles](https://www.interaction-design.org/references/authors/veronica_napoles.html), Veronica (1987): *Corporate Identity Design.*
[Norman](https://www.interaction-design.org/references/authors/donald_a__norman.html), Donald A. (1988): *The Design of Everyday Things.* New York, Doubleday
[Petre](https://www.interaction-design.org/references/authors/marian_petre.html), Marian (1995): *Why Looking Isn't Always Seeing: Readership Skills and Graphical Programming*. In[Communications of the ACM](https://www.interaction-design.org/references/periodicals/communications_of_the_acm.html), 38 (6) pp. 33-44
[Pérez-Gómez](https://www.interaction-design.org/references/authors/alberto_p%E9rez-g%F3mez.html), Alberto and [Pelletier](https://www.interaction-design.org/references/authors/louise_pelletier.html), Louise (1997): *Architectural Representation and the Perspective Hinge.* MIT Press
[Resnick](https://www.interaction-design.org/references/authors/elizabeth_resnick.html), Elizabeth (2003): *Design for Communication: Conceptual Graphic Design Basics.* Wiley
[Richards](https://www.interaction-design.org/references/authors/clive_richards.html), Clive (1984). *Diagrammatics: an investigation aimed at providing a theoretical framework for studying diagrams and for establishing a taxonomy of their fundamental modes of graphic organization. Unpublished Phd Thesis*. Royal College of Art, London, UK
[Sellen](https://www.interaction-design.org/references/authors/abigail_sellen.html), Abigail and [Harper](https://www.interaction-design.org/references/authors/richard_h__r__harper.html), Richard H. R. (2001): *The Myth of the Paperless Office.* MIT Press
[Shneiderman](https://www.interaction-design.org/references/authors/ben_shneiderman.html), Ben and [Plaisant](https://www.interaction-design.org/references/authors/catherine_plaisant.html), Catherine (2009): *Designing the *[*User Interface*](https://www.interaction-design.org/literature/topics/ui-design)*: Strategies for Effective Human-Computer Interaction (5th ed.).* Addison-Wesley
[Spence](https://www.interaction-design.org/references/authors/robert_spence.html), Robert (2001): *Information Visualization.* Addison Wesley
[Sutherland](https://www.interaction-design.org/references/authors/ivan_e__sutherland.html), Ivan E. (1963). *Sketchpad, A Man-Machine Graphical Communication System. PhD Thesis at Massachusetts Institute of Technology, online version and editors' introduction by Alan Blackwell & K. Rodden. Technical Report 574*. Cambridge University Computer Laboratory
[Tufte](https://www.interaction-design.org/references/authors/edward_r__tufte.html), Edward R. (1983): *The Visual Display of Quantitative Information.* Cheshire, CT, Graphics Press
[Ware](https://www.interaction-design.org/references/authors/colin_ware.html), Colin (2004): *Information Visualization: Perception for Design, 2nd Ed.* San Francisco, Morgan Kaufman

**章节目录（Chapter TOC）**
[**人机交互：用户体验设计（UX Design）的基础**](https://www.interaction-design.org/courses/hci-foundations-of-ux-design)
![](https://public-media.interaction-design.org/images/courses/hds/course_72--square_thumbnail.jpg?tr=fo-auto)
人机交互：用户体验设计（UX Design）的基础
10 天后截止
已预约
查看课程

## 获取每周用户体验（User Experience, UX）洞察

加入 **314,538 位设计师** 的行列，通过我们的时事通讯（Newsletter）获取实用的 UX 技巧。
需要提供有效的电子邮件地址。

# 5.10 Ben Shneiderman 的评论

由于计算机显示器是如此强大的视觉设备（visual appliances），细心的设计者会投入大量精力来确保视觉表示（visual representation）的正确性。他们必须平衡多种任务、多样化用户以及具有挑战性的需求，例如短学习时间、快速性能、低错误率以及良好的长期记忆（retention）。设计能让用户感到愉悦甚至欣喜的美学界面（esthetic interfaces）是设计者必须满足的进一步期望。对于娱乐性和选择性任务，美学考量可能占据主导地位；但对于生命攸关的任务（life critical tasks），快速的性能和低错误率至关重要。

Alan Blackwell 对许多视觉表示问题的熟练描述为初学者提供了一个极佳的起点，即使对于经验丰富的设计者来说，其中也包含有益的提醒。视频部分提供了一种愉快的个人陪伴感，将界面设计的视觉表示与对表现主义艺术（representational art）的深刻分析联系了起来。Blackwell 的方法可以通过增加关于与具体任务相关的功能性产品设计（functional product design）中视觉表示的讨论而得到丰富。从巴黎的绘画中学习固然很好，但难道不能从机场自助服务机（airport kiosks）、汽车仪表盘或重症监护室（intensive care units）的视觉表示中学习到其他经验吗？

这些设备以及大多数图形用户界面（graphical user interfaces）和移动设备提出了关于状态变更可视化（changing state visualization）和交互动态（interaction dynamics）的额外问题。现代设计者需要做的不仅仅是显示正确的电话图标，他们还需要展示响铃、忙碌、不活跃、无网络、会议模式等状态，这可能包括颜色变化（高亮、置灰）、动画以及随附的声音。这些设计者还需要处理通过点击、双击、右击、拖拽、拖放、悬停、多选、区域选择、刷选-链接（brushing-linking）等操作实现的交互式视觉表示。

手机、相机、音乐播放器或医疗传感器等移动设备的世界是设计的新前沿，这里的视觉表示是动态的，并且与声音、触觉（haptics）以及摇晃、扭转或身体动作等新颖操作紧密集成。更具挑战性的是，人们的期望已超越了单一的观察者，转向协作（collaboration），即身处不断变化的物理环境中的多个用户共同产生新的视觉表示。

这些不断变化且具有交互性的需求，促使设计者进行与静态标志、印刷图表或诠释性艺术（interpretive art）截然不同的创造性表达。视觉表示设计者的冒险之旅在于创造一种全新的交互语言，以吸引用户、加速学习、提供可理解的反馈，并在出现危险时提供适当的警告。Blackwell 在最后的 Gapminder 示例中触及了其中一些问题，但我渴望了解更多。

# 5.11 Clive Richards 的评论

如果允许我使用一个受图形启发的比喻，Alan Blackwell 为我们提供了一幅关于名为“视觉表征（Visual Representation）”这一广阔场景的精巧速写 (Blackwell 2011)。

Robert Kosara 在他对 Stephen Few 关于“[面向人类感知的数据可视化（Data visualisation for human perception）](https://www.interaction-design.org/encyclopedia/data_visualization_for_human_perception.html)” (Few 2010) 相关文章的 [评论](https://www.interaction-design.org/encyclopedia/data_visualization_for_human_perception.html#ronald+a.+rensink) (Kosara 2010) 末尾告诉我们：“可视化（Visualisation）能提供的东西比大多数人今天意识到的要多得多”。Kosara 的观点是正确的，而 Blackwell 则勾勒出了一个广阔的领域，许多这些可视化成果就分布其中。在本评论中，我将对该领域中的一些显著特征提出几点观察：动态性（Dynamics）、图像化（Picturing）、符号学（Semiotics）和隐喻（Metaphor）。

## 动态性（Dynamics）

Ben Shneiderman 对 Blackwell 文章的批评指出，该文缺乏对“……状态变更可视化（changing state visualisations）和交互动态（interaction dynamics）等额外问题”的关注 (Shneiderman 2010)。事实上，这些额外问题所提供的可能性为交互设计师（interaction designers）带来了令人兴奋的挑战——即在动态的操作语境中，创造视觉与其他感官及运动体验之间新颖且有效的结合。Shneiderman 认为：“这些对设计师提出的变更和交互需求，促使人们进行与静态符号（static signs）、印刷图表（printed diagrams）或诠释艺术（interpretive art）截然不同的创造性表达”。在某种程度上，这可能是正确的，但在这一点上，我与 Shneiderman 的观点略有分歧。Blackwell 论文的重点恰恰在于交互设计师可用的视觉表征（visual representation）方面，在这种语境下，他强调那些极其成功但静态的视觉表征先例是非常正确的，并且指出这些先例是在哪些专业领域中发展起来的。其中一些表征方法拥有数千年的历史，并深深植根于我们的文化之中。如果忽视在印刷领域等已建立的惯例，而试图在屏幕上重新发明一切，即使这在实践上可行，也是鲁莽的。其他人也提出了支持参考历史先例的论点。例如，Michael Twyman 指出，在考虑排版线索（typographic cueing）以及“……电子时代的难题……时，我们可以从手稿时代（manuscript age）学到很多” (Twyman 1987, p5)。他提出，研究早期抄写员对颜色、间距和其他图形设备的使用，可以有效地为当今基于屏幕的文本（screen-based texts）设计提供参考。正如 Blackwell 在关于“排版与文本”的开篇部分所指出的，“计算机屏幕上的大多数信息仍然以文本形式呈现”。

人们有时也假设，动态过程的图像表征（pictorial representation）最好以动态方式呈现。然而，可以认为，漫画书中使用一系列静态帧（static frames）的惯例，在将观察者的注意力集中在过程中的关键事件上时，有时比使用动画序列（animated sequence）更有效，因为在动画序列中，关键时刻可能会被错过。当然，这并不是否认在适当的语境下，动态且可交互的视觉图像具有巨大的价值。Gapminder 图表 (http://www.gapminder.org) 就是一个典型的例子。Blackwell 有益地包含了一个这样的图表，但它是以静态呈现的方式。这些图表在模拟的时间段驱动下，通过在屏幕上移动且膨胀或收缩的气球簇，从而变得生动并真正讲述它们的故事。

在为工程师设计一个学习飞机喷气发动机油系统运行和维护的工具时，Detlev Fischer 设计了一系列名为“电影图（Cinegrams）”的交互式动画，以图表形式展示各种操作程序 (Fischer and Richards 1995)。他在一个动画序列中使用了时间压缩与扩张（time compression and expansion）的电影技术，以展示在较长时间内，油过滤器中碎屑的缓慢积累最终如何导致油流堵塞，并在瞬间触发旁路装置的开启。尽管我之前提到漫画风格在展示某些时间依赖过程方面可能具有潜在优势，但这个特定的 Cinegram 对目标用户来说非常有启发性。在交互环境中，还有许多其他类似的动态成像（dynamic picturing）被部署并产生同样良好效果的例子可以引用。

## 图像表示（Picturing）

Shneiderman 同时也评论道：“Blackwell 的方法可以通过更多关于与有意义的任务相结合的功能性产品设计（Functional Product Design）中的视觉表示（Visual Representation）的讨论而得到丰富。”我曾从事的一个研究领域是工程装配体（Engineering Assemblies）的图像表示，旨在展示那些通常被遮挡的部分。在印刷页面上实现这一目标的技巧包括“幽灵化（Ghosting）”（使遮挡部件看起来像透明的）、“爆炸图（Exploding）”（将组件分开，沿轴线按拆卸顺序排列）以及“剖切（Cutting away）”（从外壳中切掉一部分以揭示内部机制）。所有这些三维成像技术都被 Leonardo Da Vinci 所使用，甚至可能由他发明 (Richards 2006)。所有这些都可以通过交互式查看器控制（Interactive Viewer Control）来增强——这在技术文档语境下的成像目的方面，是一个进一步探索的富有成效的领域。

Blackwell 在关于“图像（Pictures）”的章节中提醒我们，在考虑成像方案时应避免“相似性谬误（Resemblance Fallacy）”，并指出了惯例（Convention）所起的作用，即使是在所谓的照片级写实图像（Photo-realistic images）中也是如此。他还指出，在“写实”图像中，偶然信息（Incidental information）可能会分散观看者对核心信息的注意力。根据我在该领域的工作经验，我知道技术插画师的综述性黑白轮廓描绘（Synoptic black and white outline depictions）被认为是引导观看者关注图像表示关键特征的最佳方式。该领域的研究表明，在使用线性透视（Linear Perspective）类图纸时，适当部署不同“线宽（Weight）”的线条，而非使用单一粗细的线条，会对观看者对所描绘内容的理解程度产生显著影响 (Richards, Bussard and Newman 2007)。这项研究专门旨在确定在屏幕上操作 CAD 对象（CAD objects）图像时的一种“易读”的视觉表示风格。结果表明，最有效的惯例是：对于构成边缘的两个平面均可见的边缘使用细线，而对于仅一个平面可见的边缘——即轮廓边缘形成物体的一种“地平线”时——使用粗线。

从表面上看，这些线宽惯例与我们通常感知世界的方式几乎没有关系，而 Blackwell 告诉我们：“一个好的图像表示不需要模拟视觉体验，就像一幅优秀的独角兽画作不需要像一只真实的独角兽一样。”而某些特定的独角兽表示法可以帮助我们理解如何利用符号学理论（Semiotic Theory）来弄清楚图像是如何被解读的，以及更重要地，有时是如何被误解的——我将在接下来的内容中对此进行描述。

## 符号学（Semiotics）

Blackwell 顺带提到了符号学（Semiotics），但它有助于揭示视觉表征（Visual representation）中的一些复杂性。Evelyn Goldsmith 利用 Charles Addams 的一幅漫画，解释了将符号学分析的“句法（syntactic）”、“语义（semantic）”和“语用（pragmatic）”层面应用于图像时的相关性 (Goldsmith 1978)。讨论的这幅漫画与 Charles Addams 的许多作品一样，没有配文。画面显示两只独角兽在倾盆大雨中站在一个小岛上，凄凉地望着方舟（Ark）向远方驶去。Goldsmith 指出，大多数观看者在解读场景中的重叠元素时不会有太大困难（例如，一只独角兽站在另一只后面），在理解海面的纹理梯度（texture gradient）代表一个后退的水平面时也不会有困难。这些代表了理解的句法层面。大多数成年人在语义层面能正确识别图像中的各种组成部分，但 Goldsmith 提出，年幼的孩子可能会将独角兽误认为马，并满足于将方舟简单地称为“船”。但在语用层面的理解中，除非观看者了解诺亚方舟（Noah's Ark）的故事，否则将无法领会其中的笑点——即无法将画中描绘的场景与独角兽的稀缺性联系起来。这进一步证明了人们不应假设对图像的理解是简单的。它远比简单的识别要复杂得多。当视觉表征涉及隐喻（metaphor）时，情况尤其如此。

## 隐喻（Metaphor）

Blackwell 关于“视觉隐喻（Visual metaphor）”的章节，本质上是对将“视觉隐喻理论”作为一种“解释传统的 Mackintosh/Windows ‘桌面（Desktop）’的方法”的批判。他的论点很有说服力，但关于视觉隐喻的使用，还有更多可以探讨的空间——尤其是如何用它来展示那些无法被直接描绘的事物。事实上，大多数图表在不描绘物理布局时，都会采用某种空间隐喻（Spatial metaphor），例如使用树的分支来表示家族内部的关系 (Richards 2002)。表征不可见事物的能力是视觉隐喻的强大之处，但其中也潜藏着危险，在此我想回顾符号学（Semiotics），特别是语用分析层面（Pragmatic level of analysis）。想要理解图像，必须先了解其背后的故事。

在我父母家中，我和两个兄弟非常喜爱的一本书是 *The Practical Encyclopaedia for Children* (Odhams 约 1948年)。书中一个跨页插图展示了大象可能的进化阶段（Evolutionary phases）。这些阶段被描绘成一群在原始沼泽兼丛林环境中的动物队列。从一条小鱼开始，经过一个爬出水面登上河岸的小型水生生物，队列经历了八个转化阶段，包括 Moeritherium 和 Paleomatodon，最后以如今非洲象这一陆地巨兽结束。最近，我的一个兄弟向我坦白，他小时候通过研究这张图形全景图（Graphical diorama），一直认为大象的生命周期（Life cycle）类似于青蛙。他意识到这个队列是对时间的隐喻，但他搞错了持续时间——偏差了几个数量级（Orders of magnitude）。他也没有意识到每个单独的描绘其实是不同的动物，而是采用了一个可以说更为复杂的概念，即这是同一只动物在个体发育的不同时间和阶段。

如果我说这个轶事清楚地说明了“看图不仅仅是眼睛所见之物”，请原谅我使用了这个陈词滥调。Blackwell 的文章为探索图像以及广义上的视觉表征（Visual representation）这一迷人领域的可能性提供了一些有用的指引。

### 参考文献

- Blackwell A 2011 '视觉表示（Visual representation）' *Interaction-Design.org*
- Few S 2010 '[面向人类感知的数据可视化（Data visualisation for human perception）](https://www.interaction-design.org/encyclopedia/data_visualization_for_human_perception.html)' *Interaction-Design.org*
- Fischer D and Richards CJ 1995 '交互式动画系统图表中的时间呈现（The presentation of time in interactive animated systems diagrams）' 载于：Earnshaw RA and Vince JA (编) *Multimedia Systems and Applications* London: Academic Press Ltd (第 141 - 159 页). ISBN 0-12-227740-6
- Goldsmith E 1978 *An analysis of the elements affecting comprehensibility of illustrations intended as supportive of text* 博士论文 (CNAA) Brighton Polytechnic
- Korsa R 2010 '[对 Stephen Few 文章的评论：面向人类感知的数据可视化（Commentary on Stephen Few's article: Data visualisation for human perception）](https://www.interaction-design.org/encyclopedia/data_visualization_for_human_perception.html#ronald+a.+rensink)' *Interaction-Design.org* Odhams c. 1949 *The practical encyclopaedia for children* (第 194 - 195 页)
- Richards CJ 2002 '图表绘制的基础设计变量（The fundamental design variables of diagramming）' 载于：Oliver P, Anderson M and Meyer B (编) *Diagrammatic representation and reasoning* London: Springer Verlag (第 85 - 102 页) ISBN 1-85233-242-5
- Richards CJ 2006 '提取信息——技术插图（Technical illustration）中的通信线（Drawing out information - lines of communication in technical illustration）' *Information Design Journal* 14 (2) 93 - 107
- Richards CJ, Bussard N, Newman R 2007 '权衡线宽：技术插图中不同线宽（Line thicknesses）的价值（Weighing up line weights: the value of differing line thicknesses in technical illustrations）' *Information Design Journal* 15 (2) 171 - 181
- Shneiderman B 2011 '对 Alan Blackwell 文章的评论：视觉表示（Commentary on Alan Blackwell's article: Visual representation）' *Interaction-Design.org*
- Twyman M 1982 '语言的图形表示（The graphic representation of language）' *Information Design Journal* 3 (1) 2 - 22

# 5.12 Peter C-H. Cheng 的评论

Alan Blackwell 为我们提供了一个关于视觉表示（visual representations）设计的极佳介绍。这篇文章很好地激励了视觉表示的初学者设计师去探索隐藏在创建有效表示之下的某些基本问题。此外，他还向我们提出了一个挑战：

**“改进当前的惯例需要深厚的技能和理解。尽管如此，交互设计师（interaction designers）在必要时应当能够发明新的视觉表示。”**

Alan 非常正确地主张，如果我们想要设计超出常见显示形式和界面形式的新型视觉表示类别，就必须考虑符号对应（symbolic correspondence）的基本原则。该报告开始让初学者视觉表示设计师理解视觉表示组件与其所代表的事物（无论是对象、动作还是想法）之间符号对应的本质。特别是，它对各种表示中对应关系如何运作进行了有用的综述，并提供了一个如何将对应系统应用于设计的系统化框架。交互式屏幕截图是一个典范的视觉表示，它生动地揭示了示例图表中各部分所使用的对应技术。

然而，假设你真的希望迎接创建新型视觉表示的挑战，那么对符号对应基础知识的掌握能让你走多远？基于我对科学史上图表作用的研究、发明新型视觉表示的经验，以及从认知科学（Cognitive Science）视角对图表问题解决和学习的研究，我认为这类知识是必要的，但对于你的尝试来说并不充分。那么，初出茅庐的视觉表示设计师还应该考虑什么？从认知科学的角度来看，至少有三个方面我们可以有效地切入。

首先，是对人类如何处理信息的知识；具体而言，是人类认知架构（human cognitive architecture）的本质。我指的不仅是视觉感知（visual perception），还包括对我们如何在心理上接收、存储、检索、转换和传输信息的理解。大脑处理每种基本信息处理方式的方式，为视觉表示的设计提供了相关的约束。例如，人类经常（甚至通常）以模式层级（hierarchies of schemas）的形式对概念进行编码，这些模式是协调描述和区分概念类别的属性的信息结构。这些模式层级支撑了我们高效地泛化（generalize）或特化（specialize）概念的能力。因此，我们可以利用这一知识来考虑特定的符号对应形式是否会辅助或阻碍我们希望表示的使用者所能做出的推理（inference）形式。例如，视觉表示中的主要符号对应是否与所考虑概念的模式关键属性一致？

其次，设计师考虑用户希望使用所设计的表示来完成的任务的更广泛性质可能会很有用。资源分配、优化、数量计算、关于可能结果的推理、分类、关于极端或特殊情况的推理以及调试：这些只是众多可能性中的几个。这些任务比文中图 27 “设计用途”列中考虑的面向信息的选项更通用。它们值得探讨，因为它们通过缩小可能采用的有效对应关系的搜索范围，为表示设计的初始阶段提供了约束。例如，如果分类学分类（taxonomic classification）很重要，那么分离和分层将是重要的对应关系；而量级计算则可能需要尺度映射（scale mapping）、欧几里得对应（Euclidian correspondences）和度量对应（metrical correspondences）。

第三个方面涉及视觉表示必须不仅支持单个任务，而且支持许多多样化任务的情况。例如，一个帮助学生学习电学的视觉表示将被用于解释电路的拓扑（topology of circuits）、进行电量计算、提供电路行为的解释（基于形式代数模型和定性因果模型）、促进故障查找或排除等活动。在这种情况下创建新型表示可能是设计师面临的最具挑战性的任务之一。那么，什么样的知识能提供帮助？在这种情况下，我主张尝试基于对目标领域知识的底层概念结构（conceptual structure）分析来设计表示。为什么？因为知识的本质在不同类别的任务中是不变的。例如，对于电学的问题解决和学习，所有任务都依赖于该领域共同的基础概念结构，这些结构将支配电学物理特性的定律与电路拓扑结合在一起。因此，通过有效的表示设计使这些概念易于获取的表示，可能会对广泛的任务产生效果。

总之，对于有志于成为视觉表示设计师的人来说，考虑符号对应是理想的，但我建议他们通过学习人类认知架构、关注设计任务的性质，以及最关键地，思考目标领域知识的底层概念结构，来更广泛地寻找灵感。

# 5.13 Brad A. Myers 的评论

许多年来，我一直向具有广泛背景的学生教授人机交互（Human-Computer Interaction, HCI）。对他们而言，学习难度最大的领域之一似乎是视觉设计（Visual Design）。学生们似乎能很快掌握诸如 Nielsen 的交互启发式原则（Nielsen's Heuristics for interaction, Nielsen & Molich, 1990）之类的规则，而视觉设计的指南则要微妙得多。Alan Blackwell 的文章提出了许多有用的观点，但设计师需要掌握的知识远不止于此！例如，虽然学生们可以熟练地实现 Nielsen 所说的“一致性和标准（consistency and standards）”，但在为信息选择合适的表征（representation）时却往往感到吃力。而且，通常只有经过专业训练的平面设计师才能创建出既美观又有效的图标。有些人拥有更好的审美能力，能够创建出更美观、更恰当的表征。因此，我的入门课程的一个关键目标，就是试图让学生意识到进行视觉设计有多么困难，以及其选择范围有多么广泛。研究 Blackwell 提供的示例将为读者在实现有效的视觉表征方面提供一个初步的起点，但这条道路需要天赋、学习，以及随后的迭代设计（iterative design）与测试，以评估并提升设计的成功率。

### 参考文献

- Nielsen, J., & Molich, R. (1990). *Heuristic evaluation of user interfaces.* Paper presented at the Proc. ACM CHI'90 Conf, Seattle, WA, 249-256.
- 另请参阅：http://www.useit.com/papers/heuristic/heuristic_list.html

## 本书章节涉及的主题：

[视觉呈现（Visual Representation）
                    ](https://www.interaction-design.org/literature/topics/visual-representation)[
                        排版（Typography）
                    ](https://www.interaction-design.org/literature/topics/typography)[
                        信息可视化（Information Visualization）
                    ](https://www.interaction-design.org/literature/topics/information-visualization)[
                        设计史（Design History）
                    ](https://www.interaction-design.org/literature/topics/design-history)[
                        人机交互（Human-Computer Interaction, HCI）](https://www.interaction-design.org/literature/topics/human-computer-interaction)
