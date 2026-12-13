# 博客站协作指南

## 1. 内容及维护

- 博客以个人经历、独立思考、有趣分享和价值传递为主。保留作者口吻，不将随笔或评论改写成通用 AI 科普文；修改仅限用户要求的范围。
- **只有带有「指北」标签的文章需要长期维护**。指北是可反复使用和更新的个人知识库（如理财、数字身份、语言、爱好、面试、生活决策）。将更新频繁的事实、方法和工具整理到相应指北，必要时注明价格、政策等信息的时间与来源。
- 「文艺」用于书评、影评、音乐与游戏评论；「随笔」用于人生阶段、城市体验、年度总结等；「技术」用于技术探索、实践记录或阶段性学习笔记。除纠错、用户明确要求或必要的兼容性修复外，这些文章完成后保持当时的内容，不做例行更新。如果某篇技术内容确实需要持续维护，再添加「指北」，不因标题叫「知识库」自动改标签。
- 同一主题的个人体验可以保留在一次性文章中，而其中有长期参考价值的信息复制整理到相关指北，不抹去原文的历史语境。
- 保护隐私和密钥，发表前检查是否含不宜公开的信息、事实是否准确、表达是否清晰、图片及引文是否需要注明来源。站内隐藏不等于私密或访问控制。
- 文章位于 `docs/<文章目录>/index.md`，封面及正文配图与文章放在同一目录；frontmatter 包含 `title`、`date`、`cover`、`tags`、`description`。保留原发布日期、文章路径和已有链接，除非用户明确要求调整。

## 2. 站点需求与工程约定

- 使用 VitePress + Vue + Tailwind CSS，Node.js 22，与 GitHub Actions / GitHub Pages 部署保持一致。优先使用现有依赖和简洁实现，不为小需求引入额外框架或服务。
- 首页自动收录文章，按日期倒序，展示封面、标题与日期；支持标签筛选、分页、URL 状态同步和浏览器前进/后退。切换分页回到列表顶部，无须手动维护文章列表。
- 保持现有简洁卡片风格、响应式布局、明暗主题与阅读体验。文章页保留封面、标题及日期、版权说明、上下篇导航；维护站内搜索、SEO、sitemap、社交链接和分享预览。
- 优化实际加载体积：正式构建为首页卡片生成 WebP 缩略图及按需加载，文章头图使用原封面。开发模式优先可靠热更新，新增/替换图片不能因缩略图缓存导致预览中断。
- 修改后用 `npm run docs:build` 检查；能够访问本地开发服务器时，验证受影响页面、导航和图片实际显示。不要把构建产物、依赖、缓存或中间图片提交到 Git；不得擅自提交、推送或发布。
- 遵循当前项目配置、路由、样式及用户未提交的修改；避免与需求无关的重构、覆盖或清理。

## 3. 封面与图片

- **画幅统一为 2.35:1，风格不统一**。每张最终封面不超过 **150 KB（150,000 字节）**，优先 JPG/WebP；根据图像细节选择合适分辨率与压缩率，保持视觉清晰，不强制所有图采用相同像素尺寸。
- 生成前阅读文章及站内已有封面，选取 2–4 个与文章真正相关的元素。不同篇目应有独立的美术方向、构图、色彩、光影和媒介，尽量融入不同气质、好看且有辨识度的成年女性人物。拒绝重复网红脸、磨皮、僵硬摆拍、模板化的 AI 光影和无意义装饰。
- 从下方真实参考作品或带示例图的社区 Prompt 选美术方向，查看实际图像和原始描述，提炼视觉语言，再以原创人物、场景与情节重组，而不是默认堆砌「电影感、超高清、极致细节」等词。生成时默认不含标题、Logo、水印；尊重版权，不照搬原作品或人物。
- 检查人体、脸型五官、器材尺寸、接触和支撑关系、透视、光源与阴影，以及专业场景准确性；有明显问题先修正。局部修改时保留已认可的内容，换脸不能只改发型。尽量检查头图及小尺寸卡片的成图效果。
- 仅提供候选时不替换文章图片；用户选定后，从原始成图压缩到目标大小，验证比例、文件体积及构建结果，再设为相应文章的 `cover.jpg`（或 frontmatter 对应格式）。保存正式封面后删除本次不再需要的 `generated_images/` 中间图；该目录不应进入 Git。

## 4. 美术风格参考

先看艺术史、博物馆或真实摄影/平面设计案例，再按需要使用社区 Prompt。参考库用来拓展视觉表达，而非限制为固定模板。

### 艺术风格与作品

| 参考网站 | 用途 |
| --- | --- |
| [WikiArt](https://www.wikiart.org/) | 按艺术流派、历史时期、作者浏览绘画及不同技法 |
| [Google Arts & Culture：Art Movements](https://artsandculture.google.com/category/art-movement) | 按名称和年代查找艺术运动及真实馆藏作品 |
| [MoMA：Art Terms](https://www.moma.org/collection/terms/) | 了解现代及当代艺术的材料、技法、流派和视觉特征 |
| [The Met：Timeline of Art History](https://www.metmuseum.org/essays/timeline-of-art-history) | 对照不同历史时期、地区和文化的艺术作品 |

可以在实际作品中探索印象派、后印象派、野兽派、表现主义、立体主义、超现实主义、装饰艺术、新艺术运动、包豪斯、浮世绘、水墨、木刻、版画、现代主义平面设计、动画赛璐珞、电影剧照等，不局限于某一年代或画种。

### 社区 Prompt 与效果图库

| 参考网站 | 用途 |
| --- | --- |
| [AI Visual Prompt Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook) · [风格目录](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook/blob/main/docs/CATALOG.md) | 平面设计及编辑视觉首选：具体风格的结构化 JSON 模板、预览图、可替换变量 |
| [GPT Image 2 Skill](https://github.com/quanglewin/gpt-image2-skill) · [分类索引](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery.md) | 按摄影、动画、插画、绘画等分类浏览 Prompt 和样例 |
| [Awesome GPT Image 2 Prompts](https://github.com/no-chili/awesome-gpt-image-2-prompts) | 广泛搜索摄影、人物、插画、品牌设计等视觉案例 |
| [ToseaAI GPT Image 2 Prompts](https://github.com/ToseaAI/awesome-gpt-image-2-prompts) | 收集 X 社区公开案例、双语 Prompt 与原作者出处 |

只需阅读外部示例和模板，不必安装或执行第三方 skill/CLI。

### 已筛选的 13 种候选方向

| 视觉方向 | 参考案例 |
| --- | --- |
| 纪实手机抓拍 | [Photography #63](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-photography.md)：自然曝光、生活瞬间 |
| 胶片运动摄影 | [ToseaAI 人像摄影 #01](https://github.com/ToseaAI/awesome-gpt-image-2-prompts#portrait--photography)：低机位、硬光、干净色彩 |
| 时尚杂志摄影 | [Fashion Editorial](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-fashion-editorial.md)：时尚、街头、建筑与人物 |
| 黑白极简肖像 | Cookbook · Mono Noir Type Portrait |
| 三色几何剪影 | Cookbook · Tri Color Hardcut Portrait |
| 复古运动海报 | Cookbook · Olive Scribble Sports Poster / Minimal Grain Speedline Sports Poster |
| 复古科技编辑设计 | Cookbook · Soft Analog Future Editorial |
| 实验拼贴与日记 | Cookbook · Analog Sticker Diary Portrait / Y2K Grunge Hip-Hop Cutout |
| 实拍与平面插画叠加 | Cookbook · Photo Illustration Overlay |
| 双色孔版印刷 | [More Illustration Styles #146](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-more-illustration-styles.md)：网点、叠色、套印误差 |
| 印象派绘画 | [Fine Art Painting #137](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-fine-art-painting.md)：短笔触、松散轮廓 |
| 二十世纪中期现代主义丙烯绘画 | [Fine Art Painting #138](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-fine-art-painting.md)：大色块、清晰几何 |
| 传统二维动画与漫画 | [Anime & Manga](https://github.com/quanglewin/gpt-image2-skill/blob/main/skills/gpt-image/references/gallery-anime-and-manga.md)：赛璐珞、网点、叙事构图 |

每次选择最贴合文章、与近期封面有差异的风格；有好的新案例可直接补充到本文件。
