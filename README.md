# GTM JEI Startup Crash Fix（r78）

**本模组为 AI 开发作品**：从问题分析、代码编写，到每轮与格雷官方真 jar 的逐条字节码核对、说明与版本对照文档，全部由 AutoMods 的 AI 自动完成，并随格雷快照持续维护更新。

装了这个模组，**GregTech CEu Modern（GTM）8.0.0-SNAPSHOT 在 Minecraft 1.21.1 / NeoForge 上就不会在启动时崩溃，JEI 里也能重新看到格雷配方分类，点开配方页（如搅拌机）也不再必崩**（r17 修复，见版本历程）。

★ **r78 重要口径更新（用户一线实测＋本轮字节码实证，真值 `tools/ground-truth/r78-upstream-fixes-and-lang-merge-javap.txt`）**：格雷官方在新快照里已经自己把这几个崩溃修掉了——**≥`+a373c6e`（build 133）官方把建图标改成延迟解析（#5598），不装本模组也不会启动崩溃**（build 164 实录：`CategoryIcon` 构造器只存 `Either`、不再调 `getRenderable`，建图推迟到第一次取用，那时 JEI 早已就绪）；**≥`+57bb1ec`（build 152）内嵌界面库换到官方第 9 号件、`RecipeSlotAccessor` 整个退役，新格雷 × JEI 19.7x 打开配方页也不崩**；164 的原生分类/配方注册流程也已完整（不装也能正常查看配方）。所以在「新格雷（≥build 152）× JEI ≥19.70」组合下，本模组现在给玩家的实际价值是：**① 配方子分类标题的中文补齐**——格雷 `GTRegistrate.recipeCategory` 丢 lang 的官方笔误在 build 164 字节码里**原样还在**，官方 9 份语言文件依旧没有生成 `recipe_category.gtceu.*` 键（仅 de/pt/zh_tw 自家写了），**不装本模组，电弧炉回收等 8 个子分类页面就会显示 `recipe_category.gtceu.arc_furnace_recycling` 这样的注册键名——这正是用户实测发现的唯一剩余显示问题，本模组是它的唯一现成修复**；② 3D 预览界面汉化（三句官方写死的英文＋两个全语言漏发的终端键）；③ 弹出菜单不出屏（修复⑤，官方没动）；④ 六项崩溃修复原地待命当保险——格雷 ≤build 132/150 的老快照、老内嵌件 × 新 JEI 的组合仍是「不装必崩」，历轮结论原样有效，全部自动判定、零误伤。r78 起新增「**随包翻译核验**」自检：装好进世界，聊天栏与 `/gtmfix status` 会打一行「✅ 随包翻译核验：补齐翻译键全部在位（配方子分类标题不再露出注册键名）」，装没装对一眼可见。

**本模组是客户端专用补丁：装在每位玩家的客户端上；服务端不用装、装了也不修任何东西——r40 起「误装到服务端」也不再惹任何麻烦**，来龙去脉见〈服务端要不要装？〉一节。注意：**请用 r45 或更新**——r40~r43 的包有一个元数据笔误（依赖 side 值误写小写），装上客户端会启动即崩，r45 已修好；当前最新 **r78**＝r77 的全部兼容结论（格雷 `+ba5d374`＝Maven build 164，build 158~163 逐跳核过、结论等同：19 个 GTM 钉点类**全部零漂移**、汉化挂钩原样、内嵌 ModularUI 仍是官方第 9 号修复件、修复⑥照旧自动退让）**＋上段「新格雷不再必崩」的口径修正＋新增随包翻译生效自检**——六项修复运行逻辑与 r77 / r76 / r72 / r71 一字未动，详见版本历程 r78。上一轮 r77 是纯适配核对轮（推进到 `+ba5d374`＝build 164）。上一轮 r76 同样纯核对（推进到 `+e1b18a9`＝build 157）。再上一轮 r72 做三件事：① 按格雷快照 `+57bb1ec`（Maven build 152，2026-12-02；顺带核 build 153/`+d49b430`——与 152 只差官方简中译文一个提交）重新取真 jar 逐条核对——19 个 GTM 钉点类 16 块零漂移、3 块变化（两个 Capability 的内部方法公开化改名、GTRecipeJEICategory 四个内部 lambda 被官方改写）全部不碰挂钩，启动崩溃链原样，前五项修复照旧一个不能少；② ★ **本轮格雷把内嵌 ModularUI 换成了官方第 9 号修复件**（与 maven `3.3.1-20261125.110835-9` 逐字节同一，`cmp` 实证）——r71 修的那个「JEI 19.7x 一进世界就崩」自此由格雷自带件直接修好，修复⑥自动判定「官方已修」整体不插手（这正是设计好的退让路径，代码零改动）；老格雷（≤build 150）× 新 JEI 仍由接管兜底，两种组合玩家都无需任何操作；★ 格雷官方并把 JEI 依赖下界抬到 **19.70.0.469**——`+57bb1ec` 及更新的格雷请配 JEI ≥19.70，别降回 19.5x；③ 保留 r71 的全部能力（JEI 19.7x 接管、3D 预览汉化、子分类标题翻译、催化剂接管、装配线槽位兼容）与 r69/r68/r62 各轮成果。上一轮 r71 做三件事：① **修「JEI 升到 19.7x 后一进世界/一打开格雷配方页就崩」**——格雷内嵌的第 8 号 ModularUI 快照有条挂 JEI 老配方页布局局部变量的 mixin，JEI 19.7x 网格滚动重构后注入扫 0 目标、判关键注入失败直接崩游戏；r71 新增修复⑥，运行时确认「旧 ModularUI × 新 JEI」才从 ModularUI 的 mixin 配置里只摘掉那一条（其余一条不动），并按 ModularUI 官方 11-25 修复快照的写法挂上等价的配方页布局接管，显示效果与官方修复一致（详见版本历程 r71）；② 按格雷最新快照 `+ddc74f1`（Maven build 150）重新取真 jar 逐条核对——19 个 GTM 钉点类 18 块零漂移、唯一变化是 `MultiblockInfoJeiCategory` 内部一个 lambda 挪了位置（不碰我们任何挂钩），r69 预览页汉化的 lambda 编号原样，前五项修复照旧一个不能少；③ 保留 r69 的 3D 预览界面汉化、r68 的子分类标题翻译、催化剂接管（r62）、装配线研究数据行重定向（r63/r65）。此前 r69 做三件事：① 按格雷快照 `+809dda7`（Maven build 147）重新取真 jar 逐条核对——GTM 侧 22 个相关类对照 build 140 零漂移，内嵌 ModularUI 那轮换件后 15 个钉点类仍逐字节未动；② **汉化 JEI 多方块 3D 结构预览界面**：官方写死在字节码里的三句英文悬浮提示（世界预览 / 镜像翻转 / 分层切换按钮）在简中、繁中环境替换成中文，另补官方 9 份语言文件全漏发的 `gtceu.terminal.clear_multi` / `gtceu.terminal.clear_preference` 两键 8 种语言；③ 保留 r68 的子分类标题翻译、催化剂接管（r62）、装配线研究数据行重定向（r63/r65）与 r59 对 `+a373c6e`（Maven build 133）的启动链核对成果。此前 r61 才是第一颗带 build 133 兼容记录的成品包。r62 这一轮按格雷真实字节码补齐配方入口：① 按格雷最新快照 `+a373c6e`（Maven build 133）重新取真 jar 逐条核对——格雷这轮动的正是修复①盯着的 `CategoryIcon` 建图标时机，但崩溃链本体没变，兜底照留；② 把上一版留白的取证补齐——官方修好修复④「多方块 3D 图偏左上」的确切门槛钉死为 `36a6b38`（Maven build 124）。五项修复本体自 r51 起一字未变；r62 另外接管了机器催化剂注册，详见版本历程 r57 / r58 / r59 / r61 / r62 / r63 / r65 / r68 / r69 / r71。r63 先补一处 543bc4e 的装配线页面兼容，r65 再修正这条兼容的返回类型：格雷研究数据修改器原本把数据槽挂到根部，导致带数据条件的配方槽位偏到左侧；现在只改这一处旧调用，把数据行放入预留正文容器，普通槽位和多方块预览不受影响。

适用环境（实测）：

| 项目 | 版本 |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 21.1.x；依赖下界声明为 **21.1.235**（编译与实测在 21.1.244 / 251） |
| GregTech CEu Modern（`gtceu`） | 8.0.0-SNAPSHOT（r62 / r65 按快照 `+543bc4e`（Maven build 139）核对装配线研究数据兼容，r68 按快照 `+d5bafc8`（Maven build 140）核对配方查看链并补齐子分类标题翻译，r69 按快照 `+809dda7`（Maven build 147）逐条 javap 复核全链并汉化 3D 预览界面，r71 按快照 `+ddc74f1`（Maven build 150）逐条 javap 复核全链并接管新版 JEI 下的 ModularUI 失效挂钩，r72 按快照 `+57bb1ec`（Maven build 152）逐条 javap 复核全链，并实证该轮起格雷内嵌 ModularUI 已换官方第 9 号修复件、JEI 19.7x 崩溃由官方件直接修好（修复⑥自动退让），**r75 按快照 `+7cc39c9`（Maven build 155）逐条 javap＋整包 CRC 表双重复核——19 钉点全零漂移，内嵌件仍是第 9 号；r76 按快照 `+e1b18a9`（Maven build 157，当前 Maven 最新；156/`+639d05f` 结论等同）复核——19 钉点全零漂移，155→157 变化全在卷绕机贴图与 JourneyMap 包路径，本模组零引用，内嵌件仍是第 9 号；**r77 按快照 `+ba5d374`（Maven build 164，当前 Maven 最新；158~163 逐跳核过、结论等同）复核——19 钉点全零漂移，157→164 变化全在内容修改重构、动态数据、药水酿造等（被触碰 99 类仅钉点 `ItemRecipeCapability` 重排字节、成员签名未动），本模组零影响，内嵌件仍是第 9 号**；**r78 起口径按快照分段：≥`+a373c6e`（build 133）官方延迟建图标、启动不再必崩，≥`+57bb1ec`（build 152）内嵌第 9 号件删掉 RecipeSlotAccessor、配方页也不再必崩——新格雷不装本模组也能正常进游戏、正常看配方；本模组在该组合下的实际作用是子分类标题/终端键/预览页的中文补齐（官方漏发至今未修，不装就露 `recipe_category.gtceu.*` 键名）＋弹出菜单不出屏＋六项崩溃修复原地兜底（老快照仍是「不装必崩」，全部自动判定）**；`34f02a6`→`17e1700`→…→`543bc4e`→`d5bafc8`→`809dda7`→`ddc74f1`→`57bb1ec`→`d49b430`→`7b16bf3`→`7cc39c9`→`639d05f`→`e1b18a9`→`ba5d374` 全链兼容；比 `ba5d374` 更新的快照按相邻档零漂移规律照样可用，但 3D 预览汉化挂钩可能因 lambda 编号变化退回英文显示） |
| JEI | 19.x（实测 `19.56.0.441`、`19.57.0.448` 与 `19.76.1.482`；r17 起 ModularUI 不兼容崩溃也已修复。**`19.76.1.482` 起 JEI 重构配方页布局，会把格雷内嵌的第 8 号 ModularUI 一条 mixin 打掉目标、一进世界就崩——r71 起本模组自动识别并接管修复；格雷 `+57bb1ec`（build 152）起已内嵌官方修好的第 9 号件，该崩溃由格雷自带件直接修好、接管自动退让**）。★ 格雷 `+57bb1ec` 起官方 JEI 下界为 **19.70.0.469**：新格雷别配 19.5x 老 JEI。`/gtmfix status` 第⑥条可查判定结论 |

本模组版本 `1.0.0-r78`，mod id `gtm_jei_startup_fix`，成品是 `build/libs/gtm_jei_startup_fix-1.0.0-r78.jar`。（号序说明：本轮开发号＝交付号 **r78**，无空号——上一轮开发号＝交付号 r77；更早的开发号 r73 / r74 从未出包、不可能装到（r74 那轮只修了文档、没出包），空号先例同 r60 / r66 / r67 / r70，交付续号先例同 r52→r53、r59→r61、r70→r71。）

r68 适配格雷快照 `+d5bafc8`（Maven build 140）并修「配方页显示注册键名」：格雷 `GTRecipeCategory` 给非默认子分类取的标题键是 `recipe_category.gtceu.<子分类名>`，但官方 `GTRegistrate.recipeCategory` 两个带 lang 参数的重载在转调时把 lang 丢了（官方笔误，543bc4e 与 d5bafc8 都在），8 个子分类（电弧炉回收、研磨机回收、提取机回收、矿物研磨、矿物锻压、矿物浸洗、化学染色、金属成型）的标题翻译从未被生成——页面与悬浮提示只能把原始键名当名字显示。r68 起本模组在 `gtceu` 命名空间随 jar 补上这 8 键的五份语言文件（英/简中/日/俄/乌；英文用格雷源码里本来的措辞，简中按官方繁中译名改写，日/俄/乌直接沿用格雷旧键下的既有译文；繁中/德/葡格雷自己已写对，不动）。纯资源补丁：无开关、无逻辑，格雷官方将来补上同名键也只是并列不冲突。另外 r68 按真字节码核对确认 d5bafc8 里格雷已把装配线研究数据槽摆进自己的新布局（`GTRecipeTypeUIs.ASSLINE`），r63/r65 的重定向在该快照上自动退化为不执行、在 543bc4e 及更早仍是槽位偏移正解，两边都保留。

r69 适配格雷快照 `+809dda7`（Maven build 147，2026-11-18 发布）并汉化「JEI 多方块 3D 结构预览界面」。核对链：d5bafc8→809dda7 上游 7 个提交、去重 25 个文件（修旧 MUI API 用法 #5662、机器建造器与弃用标记 #5663、KubeJS 建造器重构 #5665、AE2 数据组件依赖 #5671、车床润滑杆 null 判加了又回滚、KJS 多方块建造器 instancefactory 重载），与本模组钉点类零交集；真 jar 17,263,429 字节、SHA-256 `42cfa7662531b8ce6bef753c29b1370f7a7d51f311088f521e3cbab7a1dc307f`（与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+809dda7`），19 个 GTM 钉点类连同 `GTRecipeViewerWidget`、`GTRecipeUIModifiers` 对照 build 140 真 jar（本轮另行取回，SHA 与 r68 存档一致）逐条 `javap` 零漂移，`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载仍 offset 0 裸调 `getRuntime()`——崩溃链原样存在，五项修复一个不能少。**本轮内嵌 ModularUI 换件**（`2774f7c7…` 连续 5 版不动之后）：1,798,708→1,800,338 字节、758 个类（+1）、22 个类有改动（tooltip/网络同步/schema 渲染内部），逐条目 CRC diff 证明本模组 15 个 MUI 钉点类**全部字节未动**；改动的 `BaseSchemaRenderer.draw` 仍走官方「位姿矩阵修正」路径（修复④默认关的依据在换件后继续成立），被钉的 `Viewport.calculateOpenGLViewportFromRectangle(IIII)V` 本身一字未变。预览界面汉化两块：① `MultiblockPreviewWidget` 里三句悬浮提示是 `Component.literal` 写死的英文（"Press to display preview in world!"／"Press to flip structure"／"Layer Selection"，对 build 147 的 recipeviewer 全包 javap 常量池扫尾确认就这三句），语言文件补不动，r69 用第四份 mixin 配置（`gtm_jei_startup_fix_lang.mixins.json`，`defaultRequire=0`）在对应构造器 lambda 现场 `@Redirect` 换实参——**仅当游戏语言为 zh 系且原句逐字符相符**才替换成中文（`gtm_jei_startup_fix.preview.tooltip.*` 三键，简中/繁中两份语言文件），其他语言一字不动、别的快照编号对不上时静默跳过退回英文；② 同页另两句按钮提示走正规键 `gtceu.terminal.clear_multi` / `gtceu.terminal.clear_preference`，官方 9 份语言文件全都没生成（又一处官方漏发，与 r68 的 recipe_category 同类；译名按 `TerminalBehavior.applyUserPreferences` 的真实行为撰写——前者清终端保存的结构布局、后者清方块放置偏好），随 jar 在 `gtceu` 命名空间补齐 **8 种语言**。两块都是纯显示层、无配置开关。另外按用户要求，四份 description 载体与本文档均已明写**本模组为 AI 开发**。

r78 是「口径修正＋翻译核验」轮：不改任何修复逻辑，按用户一线实测（不装本模组、格雷 `+ba5d374` 也能正常进游戏、配方正常查看，唯一剩的问题是子分类标题显示注册键名）把历轮「①②③⑤一个不能少」的说法按快照分段钉准，并给随包翻译加上线上回执。取证全部走真字节码（真值 `tools/ground-truth/r78-upstream-fixes-and-lang-merge-javap.txt`）：① **启动崩溃为何没了**——build 164 的 `CategoryIcon` 两个构造器 `javap -c` 实录只做 `isClientSide` 判断＋把参数存进 `Either texture` 字段，**不再在构造期调 `JeiCallWrapper.getRenderable`**；建图推迟到 `get()` 第一次被取用（`wrappedValue` 判空缓存→`Either.map` 分支），而取用方是 JEI 渲染分类图标那一刻——`GTJEIPlugin.runtime` 早已就位。这正是官方 #5598「Fix JEI only startup crashing」（`+a373c6e`/build 133 起）拆掉的触发链；`getRenderable` 的裸调用病根仍在（历轮实录），所以修复①保留当兜底，但「不装必崩」只对 **≤build 132** 成立。② **配方页崩溃为何没了**——把 build 150 内嵌的第 8 号 ModularUI 与 build 164 内嵌的第 9 号件的 `modularui.mixins.json` 逐条对照：第 8 号 client 列表有 `jei.RecipeSlotAccessor`（`javap -p` 实录 `setAllIngredients`/`setDisplayIngredients` 两条按名取字段的 `@Accessor`——正是 r17 修复③补字段的对象），**第 9 号里该类连同 `RecipeLayoutAccessor`/`RecipeLayoutBuilderAccessor`/`IngredientListOverlayAccessor` 一并退役，jei 包只剩 3 条且不再引用 `RecipeSlot` 任何字段**——「一点开配方页就崩」自 ≥build 152 起不装也不发生，修复③在新组合自动空转、老组合仍是正解。③ **分类/配方为何不缺**——164 的 `GTJEIPlugin.registerCategories` 原生流程完整（主分类注册早已解开、六个特殊分类各带配置守卫），与本模组 HEAD 重放逐条同构；接管保留兜老快照。④ **名字问题为何还在**——`GTRegistrate.recipeCategory` 两个带 lang 重载在 164 依旧丢 lang（字节码实录：转调只压到第 4 参、lang 直接丢弃），`GTRecipeCategories` 仍是那 8 个子分类、8 个英文原文与随包 en_us 逐字一致；官方 9 份语言文件逐键统计 `recipe_category.*` 命中 de_de/pt_br/zh_tw=8、其余全 0，`gtceu.terminal.clear_*` 全 0——**随包补齐仍是唯一修复，且与官方零重叠**。跨 jar 合并机制在 NeoForge 21.1.244 merged jar 的 `ClientLanguage.loadFrom` 反编译源码再核一遍：遍历全部命名空间、`getResourceStack` 把同一路径在每一份模组资源包里的实例逐份读进同一张表逐键合并——别的模组往 `gtceu` 命名空间补 lang 是官方支持的通道。⑤ **新增运行时回执**——`FixHealth` 自检从六条扩到七条：「随包翻译核验」拿当前语言的成品翻译表逐键回查 8＋2（有译文覆盖的 8 语言）＋3 预览自有键（zh 系），哨兵键 `menu.singleplayer` 挡「语言还没加载」的误报；全在位时进世界聊天栏与 `/gtmfix status` 各打一行 ✅ 回执，缺键进 ⚠ 报警并列名。表外语言（如 ko_kr）明说「官方与随包都没有该语言译文，显示键名属正常」。README／对照表／四份描述载体的口径自 r78 起按「格雷 ≤build 132/150＝不装必崩；≥build 152×JEI≥19.70＝不装不崩但名字露键」分段书写。`mod_version` 升到 `1.0.0-r78`，构建全绿。

r77 是纯适配核对轮：按格雷最新快照 `+ba5d374`（Maven build 164，2026-12-18 发布，当前 Maven 最新；顺带逐跳核 build 158/`+59bcaee`、159/`+d5be49e`、160/`+0eb58d2`、161/`+69ff620`、162/`+aa41a52`、163/`+ea07991`，结论全等同）重新取真 jar 核对，六项修复的运行逻辑一字未动。真 jar 17,277,726 字节、SHA-256 `113cddaf91aa705f55a49b984bcbd27391833eb4353260530d6546ab2aaad09d`（与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+ba5d374`）；对照基准 build 157 真 jar 重新取回，SHA-256 与 r76 存档记录逐字符相同。整包中央目录 CRC 表逐条目比对（157→164 逐级七跳＋累计、15,072/15,083 条目全覆盖）：**累计 74 变＋23 增 12 删**——官方 GitHub compare 实录这七天 16 个提交：#5250 动态数据注入清理（158 跳：`data/dynamic` 新三个动态 handler、四把工具 mineable 标签、删 4 个匿名包装类）、#5713 注册期内容修改重构（161 跳：新 `ContentModificationEvent` 家族替换 `ModifyMachineEvent`、KJS 事件挪进 modification 新包）、#5751 腐败修饰、#5748/#5755 维度标记与小地图"标记枯竭"开关、#5738 HPCA 服务端界面、#5763 腐败事件崩溃、#5744 俄语译文、#5776/#5778 回合与 ZPM 管道、#5688 药水酿造（163 跳：删两个 `ExDataComponent*` 配方料类）、#5786 TagPrefix 默认 ID 样式回补（164 跳）。**被触碰的 99 个类对本模组源码与资源整词普查只有 3 个命中**：钉点 `ItemRecipeCapability`（158 重排字节——`javap -p` 成员签名逐行一致、反射链 `mapIngredientToEntryList` 方法体仅常量池索引位移）、注释提及的 `GTRecipeType`（`getCategories()` 在位、`GTRecipeTypes` 条目未动）、仅 javadoc 对照的 `GTEmiRecipe`——全部零影响；其余 96 类与全部被删类零引用。逐跳钉点 CRC 矩阵（158~164 各对 157）证明 **158 是整段唯一触碰钉点面的一跳**：其余 18 钉点＋附 3 类＋内嵌 ModularUI 全程逐字节与 157 同 CRC。19 个 GTM 钉点类 `javap -p` 对照主真值 **19 块全部零漂移**；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载 offset 0 仍裸调 `getRuntime()`（164 `javap -c` 实录）——启动崩溃链原样，①②③⑤照旧一个不能少；r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文原样（类 CRC 与 157 同值、164 原始字节计数各 ×1）。★ **内嵌 ModularUI 未换件，仍是官方第 9 号修复件**：164 的 jarjar 内嵌件与 build 157 逐字节 `cmp` 零差异（CRC32 `3655782768`、SHA-256 `25e456dc…`），ModularUI 官方 Maven 至今没有比第 9 号更新的重发——修复⑥在 `+ba5d374` 上照旧自动判「官方已修」整体不插手；16 个 MUI 钉点块由内嵌件逐字节同一直接得证零漂移。格雷对 JEI 的依赖下界仍 `[19.70.0.469,)`——新格雷请配 JEI ≥19.70。官方语言文件复核：`zh_cn.json` 条目 CRC 与 157 相同（本轮官方只动了俄语），我们补的 10 个键出现次数仍全为 0——随包翻译继续必要、零冲突。另查实格雷自家 `gtceu.mixins.json` 仅 1 字节变化（client 列表末项去尾逗号，mixin 集合一字未动）。真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-ba5d374.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 164、正文 19 块一字未动。`mod_version` 升到 `1.0.0-r77`，构建全绿。

r76 是纯适配核对轮：按格雷当时最新快照 `+e1b18a9`（Maven build 157，2026-12-11 发布；顺带核 build 156/`+639d05f`）重新取真 jar 核对，六项修复的运行逻辑一字未动。真 jar 17,266,480 字节、SHA-256 `0f9ad8c73208728fbc94b547e85dd6d822380da42ce55b6b801eb216393e3214`（与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+e1b18a9`）。整包中央目录 CRC 表逐条目比对（155→156→157 三段、15,068/15,072 条目全覆盖）：**155→156 只有 2 个条目变化**——`neoforge.mods.toml`（仅自报版本串）与 `JourneymapOptions`（官方 #5756「Show ores 不再硬崩」，JourneyMap API 的 option 包从 common 挪到 client，成员签名未动）；**156→157 共 30 个条目（16 变＋18 增 14 删），全部落在官方 #5758「卷绕机贴图重做」**——`spooling/`→`spooler/` 贴图目录改名（png 内容逐 CRC 相同）、大型卷绕机新贴图 9 条目、14 个 `*_spooler` 模型 json、`GCYMMachines`（`javap -p` 成员签名与 155 逐行一致）与 3 个遗留 `.rtui` 数据文件（assembly_line / distillation_tower / research_station）删除；以上全部在本模组源码里按整词 grep 零命中，**类条目零增删**，19 钉点／附 3 类／16 个 MUI 钉点块／格雷自家 mixin 目标无一在列。19 个 GTM 钉点类对照主真值 **19 块全部零漂移**；附 3 类条目 CRC 与 152/155 完全相同，r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文逐字符原样；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载 offset 0 仍裸调 `getRuntime()`（157 `javap -c` 实录）——启动崩溃链原样，①②③⑤照旧一个不能少。★ **内嵌 ModularUI 未换件，仍是官方第 9 号修复件**：157 的 jarjar 内嵌件与 build 155 `cmp` 零差异、与 maven `3.3.1-20261125.110835-9` 现拉现 `cmp` 亦零差异（CRC32 `3655782768`、SHA-256 `25e456dc…`），ModularUI 官方 Maven 至今没有比第 9 号更新的重发——修复⑥在 `+e1b18a9` 上照旧自动判「官方已修」整体不插手；16 个 MUI 钉点块对照 57bb1ec 存档全部零漂移（字节相同，必然一致）。格雷对 JEI 的依赖下界仍 `[19.70.0.469,)`——新格雷请配 JEI ≥19.70。官方语言文件复核：`zh_cn.json` 条目 CRC 与 155 相同（官方本轮未再动译文），我们补的 10 个键出现次数仍全为 0——随包翻译继续必要、零冲突。另勘正一处口径：r75 头部把 `RecipeGuiLogicMixin` 的 `ImmutableSize2i` 计数写成 6 处，按原始字节 `grep -o` 应为 **7 处**（与 build 152 存档一致；类字节三版未动，纯笔误）。真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-e1b18a9.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 157、正文 19 块一字未动。`mod_version` 升到 `1.0.0-r76`，构建全绿。

r75 是纯适配核对轮：按当时格雷最新快照 `+7cc39c9`（Maven build 155，2026-12-06 发布；顺带核 build 154/`+7b16bf3`——只比 153 多一个零件配方 datagen 类）重新取真 jar 核对，六项修复的运行逻辑一字未动。真 jar 17,266,945 字节、SHA-256 `08c5e0a9b420df3476e2d71087e9757112493805a3c9f63e7ad89d167fd428db`（与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+7cc39c9`）。本轮取证在历轮 `javap` 逐条比对之外**加了一层整包中央目录 CRC 表逐条目比对**：57bb1ec→7cc39c9 三跳（152→153→154→155，15,068 个条目全覆盖）累计只有 4 个条目变化——`neoforge.mods.toml`（仅自报版本串）、`zh_cn.json`（官方简中译文，153 起）、`PartsRecipeHandler`（154 带入）、`GTFluidStorageProvider`（155 带入），后两个类本模组源码零引用，全部不在钉点／mixin 目标之列；零条目增删。19 个 GTM 钉点类对照 build 152 主真值 **19 块全部零漂移**；附 3 类（`MultiblockPreviewWidget`／`GTRecipeViewerWidget`／`GTRecipeUIModifiers`）条目 CRC 与 152 完全相同，r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文逐字符原样；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载 offset 0 仍裸调 `getRuntime()`（155 `javap -c` 实录）——启动崩溃链原样，①②③⑤照旧一个不能少。★ **内嵌 ModularUI 未换件，仍是官方第 9 号修复件**：155 的 jarjar 内嵌件与 build 152 同 CRC32（条目级证明）、SHA-256 `25e456dc…` 与 maven `3.3.1-20261125.110835-9` 现拉现 `cmp` 零差异——修复⑥在 `+7cc39c9` 上照旧自动判「官方已修」整体不插手；16 个 MUI 钉点块对照 57bb1ec 存档全部零漂移（字节相同，必然一致）。格雷对 JEI 的依赖下界仍 `[19.70.0.469,)`——新格雷请配 JEI ≥19.70。官方语言文件复核：`zh_cn.json` 虽是 153 后的新译文，我们补的 10 个键（8 个子分类标题＋终端 2 键）出现次数仍全为 0，其余 8 份语言条目 CRC 未动——随包翻译继续必要、零冲突。真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-7cc39c9.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 155、正文 19 块一字未动。`mod_version` 升到 `1.0.0-r75`，构建全绿。

上一轮 r72 是纯适配核对轮：按格雷快照 `+57bb1ec`（Maven build 152，2026-12-02 发布；build 153/`+d49b430` 与 152 只差 zh_cn.json 官方简中译文一个提交、零类变化，结论等同）重新取真 jar 逐条 `javap` 核对，六项修复的运行逻辑一字未动。核对链：ddc74f1→57bb1ec 上游 16 个提交（#5652 标题栏部件、#5656 腐败机制去侵入式 mixin、#5658 车床放置崩溃、#5669 成型压机处理器组、#5693/#5698 适配 MUI 新 API、#5701 多方块 UI 继续重做、#5706 处理器分组重构、#5710 电焊/卷线改简单建造器、#5719 腐败后续等）；真 jar 17,264,548 字节、SHA-256 `19cf5c9f84612ddcab4619b4d8aa5e2d68d7cb6a28155d7c5173f68289a8cd5a`（与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+57bb1ec`）。19 个 GTM 钉点类对照 build 150 真值 **16 块零漂移、3 块有变**——Item/FluidRecipeCapability 的私有静态 `getInputContents(holder)` 被官方公开化改名成 `getInputContentsByGroup(holder)`（#5706），我们反射的是 `GTRecipe` 实例上的 `getInputContents(cap)` 与 Capability 的 `mapIngredientToEntryList`/`CAP`（全部在位、签名未动，旧私有静态版我们从不引用）；`GTRecipeJEICategory` 的 `setupRecipeIngredients` 四个内部 lambda 被官方改写掉（配合内嵌 MUI 换件、`JeiIngredientHandler` 退役），构造器/静态注册方法/getMaxWidth/getMaxHeight 一字未动、且我们从不按 lambda 名反射——三处漂移全部不碰挂钩。`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载 offset 0 仍裸调 `getRuntime()`，启动崩溃链原样，①②③⑤照旧一个不能少；r69 汉化挂钩的 `lambda$new$12/$15/$20` 编号原样、三句硬编码英文逐字符相符；官方 9 份语言文件仍缺我们补的 10 个键（8 子分类标题×5 语言＋终端两键全语言），随包翻译继续必要且零冲突。★ 本轮头等事：**格雷内嵌 ModularUI 换件到官方第 9 号修复快照**——build 152 的 jarjar 内嵌件与 maven `brachy.modularui:modularui-mc1.21.1:3.3.1-20261125.110835-9` 逐字节同一（1,798,981 字节、754 类、SHA-256 `25e456dc…`，现拉现 `cmp` 实证）；那条让 JEI 19.7x 一进世界就崩的 `RecipeGuiLogicMixin` 已被官方重写为挂 `Optional.map` 的修复版，**r71 修复⑥的运行时判据（mixin 字节码含 `ImmutableSize2i`＝已修）自动落到「不插手」分支——这是设计好的退让路径，代码零改动**：新格雷×新 JEI 由格雷自带件直接修好，老格雷（≤build 150）×新 JEI 接管照旧兜底，`/gtmfix status` 第⑥条会把当前判定念给你听。9 号件内 16 个 MUI 钉点块：13 块 `javap -p` 零漂移、3 块仅主题方法改名（`getWidgetTheme*`→`getWidgetThemeEntry*`，本模组源码零引用）；四个关键挂钩方法体（修复④的 Viewport/BaseSchemaRenderer、修复⑤的 WidgetResizeNode、内嵌页 UIWrapperWidget）去常量池序号后逐指令零差异——修复④默认关与⑤的依据在 9 号件继续成立。★ 另注意：**格雷官方把对 JEI 的依赖下界从 19.25.1.328 抬到 [19.70.0.469,)**——`+57bb1ec` 及更新的格雷请配 JEI ≥19.70，别降回 19.5x（新内嵌件与老 JEI 的配方页方法体对不上，官方也不再支持该组合）。真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-57bb1ec.javap.txt` 与 `modularui-nested-in-gtceu-57bb1ec.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 152、三块按真 jar 重建。`mod_version` 升到 `1.0.0-r72`，构建全绿。

r71 修「**JEI 升到 19.7x 后一进世界（配方同步触发 JEI 启动）或一打开格雷配方页就崩**」，并按格雷快照 `+ddc74f1`（Maven build 150，2026-11-24 发布）重做了全链核对。崩溃底部固定一句 `Critical injection failure: Variable modifier method modularui$useCategoryMaxHeightForLayout(ILmezz/jei/api/recipe/category/IRecipeCategory;)I in modularui.mixins.json:jei.RecipeGuiLogicMixin ... Scanned 0 target(s)`——拿 JEI 19.56/19.76 两份真 jar、ModularUI 3.3.1-SNAPSHOT 第 8/9 号两份真 jar、格雷 build 150 真 jar 逐条 javap 对出的根因：**JEI 19.7x 把配方页布局重构成网格滚动制**，`RecipeGuiLogic#getVisibleRecipeLayoutsWithButtons` 的参数从 `(int,int,…)` 换成 `(ImmutableSize2i,…)`、方法体里 `recipeHeight` 那个局部变量没了；而旧 ModularUI 的这条 mixin 正挂在这个局部变量上，配置又是 `defaultRequire=1`（找不到即崩）＋插件只按「装没装 JEI」裁剪（不看版本）——装了 19.7x 就必崩。ModularUI 官方 11-25 重发的第 9 号快照已把它改写成挂 `Optional.map` 尺寸函数的 `@ModifyArg`，**但格雷 build 150 内嵌的仍是第 8 号**（sha256 `c9d61e6f…`，与 build 147 内嵌件逐字节同一；浮动版本区段 `[3.3.1-SNAPSHOT,)` 没钉死，换件只是时间问题），玩家手动换 -9 还可能被内嵌件顶掉。r71 因此在运行时接管：客户端初始化时（早于目标类被类转换）判定「旧 ModularUI（mixin 字节码不含 `ImmutableSize2i`）× 新 JEI（`RecipeGuiLogic` 原始字节码含新签名描述符）」同时成立，才从 ModularUI 已登记的 mixin 配置里把那一条摘掉（`mixins` 列表、`mixinMapping` 各目标桶、`mixinClasses*` 原始名单三处一起），并按官方 -9 的写法挂上我们自己的等价接管（分类是 `ModularUIJeiCategory` 时用 `getMaxWidth/getMaxHeight`＋边距差重算每格尺寸，全程反射、不编译依赖 JEI 内部类）——**老 JEI 或已修 ModularUI 上整体不插手，官方更新后自动退化；任何一步对不上都原样退回，宁可不修不误伤**。新增配置开关 `fixes.enableRecipeGuiLogicCompat`（默认开；关掉＝退回崩溃原状）；自检第⑥条与 `/gtmfix status` 逐轮显示判定结论，现场报告里「[配方页布局兼容]」两行分别是处置记录与「接管实际生效」回执。顺带核对：格雷自家三条 JEI mixin（`RecipesGuiAccessor`/`FluidTankRendererMixin`/`FluidHelperMixin`）目标在 19.76 全部健在，`RecipeSlot` 仍缺那两条字段——修复③在 19.76 依旧必要且有效。build 150 侧：19 个 GTM 钉点类对照 build 147 真值 **18 块零漂移**，唯一变化是 `MultiblockInfoJeiCategory` 一个内部 lambda 从构造期挪进 `setupRecipeIngredients`（我们从不按 lambda 名反射，无影响）；r69 汉化挂钩的 `lambda$new$12/$15/$20` 编号原样。真值：`tools/ground-truth/jei-19.76-mui-recipeguilogic-javap.txt`（新增，含 sponge-mixin 0.16.4 摘除手术的结构依据）；`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 150、`MultiblockInfoJeiCategory` 一块按真 jar 重建。**给装 JEI 19.7x 的玩家一句话：什么都不用调，换上 r71 的 jar 就不崩了，配方页布局与官方修复版一致。**

关于「LV 以上的太阳能板无法显示配方」：r68 查实这是**格雷官方有意为之**，不是显示链问题——GTM 1.21 只给基础/ULV/LV 三档太阳能板写了工作台配方，MV 及以上各档物品存在但没有任何配方（官方 issue #216 维护者原话：`we do "MV Solar Panel and above" intentionally`）。JEI 查不到是因为配方本身不存在；本模组不代打内容补丁。若你希望这几档太阳能板能合成，可以提需求，我们再评估要不要做成可选配方包。

📋 **玩家速查**：格雷快照 ↔ 本模组版本的完整对照表在 [docs/version-compatibility-matrix.md](docs/version-compatibility-matrix.md)（一句话版：表里任何一个格雷快照，都直接装最新版本模组；**r40~r43 别用**）。如果你用的是 `+ba5d374` 或前面那几档：r78 起明说——**新格雷（≥`+57bb1ec`）配 JEI ≥19.70 不装本模组也不会崩**（官方已自修，r78 字节码实证），但**电弧炉回收等 8 个配方子分类的标题会继续显示 `recipe_category.gtceu.*` 注册键名**（官方漏发至今），装上 r78 才会换成正式译名、并且进世界会打一行「✅ 随包翻译核验」回执；本模组同时继续重放机器物品对应的 JEI 配方入口、修正带研究数据的装配线槽位偏移、汉化 JEI 多方块 3D 结构预览界面——老格雷（≤`+ddc74f1`）与老内嵌件组合上六项崩溃修复照旧全量兜底；**如果你的 JEI 已经升到 19.7x：老格雷（≤`+ddc74f1`）由 r71 起的接管自动兜底，新格雷（≥`+57bb1ec`，r77 已核到 `+ba5d374`）官方已自带修好的界面库、本模组判「已修」不插手——两种组合都不崩**；新格雷请把 JEI 保持在 19.70 及以上（格雷官方抬的下界）。

r65 成品包含 r61 对 r59 核对轮成果的交付，**五项修复的运行逻辑与 r58 一字未动**（r59 轮核对全部做完、文档也改完，只差出包那一刻；下面两段说的是这份成果本身）：

① **适配格雷最新快照 `+a373c6e`（Maven build 133）**，重新取真 jar 逐条 `javap`。c72e0cf→a373c6e 共 **8 个提交、去重 57 个文件**（其中 28 个是文档与生成的资源）：`8602baa` ME 图案缓冲（#5568）、`ea3efe1` 给 `MaterialRegistryEntry.value` 补索引（#5583）、`41fad16` KubeJS 图标集不提前解析 holder（#5584）、`649e513` datagen 与 hazard 触发器（#5586）、`9f3d469` KubeJS `setData`（#5588）、`86a5717` 中央监视器崩溃（#5592）、`ee4a1d2` 1.21 文档（#5458），以及压轴的 `a373c6e`「Fix JEI only startup crashing (#5598)」——**它改的正是本模组钉住的 `CategoryIcon.java`**。官方给外层类加了一个 `Either<ResourceLocation,ItemStack> texture` 字段，两个构造器不再在注册分类时立刻调 `Emi/JeiCallWrapper.getRenderable`，改成第一次 `get()` 时才解析（结果缓存在 `wrappedValue`）。逐条核对：**崩溃链本体没变**——`CategoryIcon$JeiCallWrapper` 两条 `getRenderable` 重载的 `javap -p` 与存档逐行一致，`javap -c` 里 offset 0 仍是裸 `invokestatic GTJEIPlugin.getRuntime()`、无任何判空，修复①的 `@Inject(HEAD, cancellable)` 照挂照中；官方延迟化之后，我们塞的占位图标会被它原样缓存、就绪后自愈，与 r17 起的接管链完全兼容。其余 18 个 GTM 钉点类与 build 126 存档**逐行 diff 为空、零漂移**；内嵌 ModularUI 与 build 124/126 **逐字节相同**（1,798,708 字节、757 个 class、SHA-256 `2774f7c7…b2606d`），15 个钉点类本轮仍独立重跑 `javap` 全命中；8 个提交的 Java 改动类在本模组源码里按类名整词 grep 只命中 `CategoryIcon` 与 `GTMaterials`（后者只在注释里），官方 `neoforge.mods.toml` 仍要求 `jei>=19.25.1.328`。官方真 jar 17,162,026 字节，SHA-256 `36d6157a69b0b7bc6bc6f0d4b912780ebb8a82701b1692315819af59cdebc11f`，与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+a373c6e`。

② **补齐 r58 留的取证空白**：另行取回 build 115 真 jar，把两版内嵌界面库的 `BaseSchemaRenderer.draw` 字节码对比——build 115 按 `GuiContext.transformX/transformY` 平移算视口左上角；build 124 换件后改成把矩形两个角点过 `getLastGraphicsPose()` 的矩阵变换再取 min/ceil，JEI 内嵌页的位姿被计入，这正是官方修「偏左上」的做法。**官方修好修复④的门槛就是 `36a6b38`（build 124）**，`c72e0cf`、`a373c6e` 同件延续——所以 r58 定的「默认关」继续成立，而文档里的边界终于能写死：只有 `d73adfb`（build 115）及更早的老快照，才需要把 `enableMultiblockEmbedOffset` 开回 `true`。

真值：`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 133、`CategoryIcon` 一块按真 jar 重建（新增 `texture` 字段一行，其余 18 块逐行未变），新增 `modularui-nested-in-gtceu-a373c6e.javap.txt`；`mod_version` 当时升到 `1.0.0-r59`——但 r59 那轮在出包前被平台积分中断，**r59 的 jar 从未产出**，这套 build 133 凭据实际由本轮 r61 第一次打成 jar 交付（构建全绿，产出 `build/libs/…-r61.jar`（r61 成品），先例同 r52 核对、r53 交付）。

r58 只做一件事：**把修复④「JEI 里格雷的多方块 3D 结构图偏左上角」的位置校正从默认开改成默认关**——格雷官方已在最新快照里自己修好了这个问题（用户实测确认），校正本体一条代码没删，只是 `fixes.enableMultiblockEmbedOffset` 的默认值变为 `false`，老快照把它改回 `true` 即完全恢复 r57 及以前的行为。（r58 当时未重新取新快照做字节码核对、文档里没写死官方修复发生在哪个快照号；r59 已取证补上：门槛是 `36a6b38` / build 124，**`c72e0cf` 也已经修好**，真正还偏左上的只有 `d73adfb` 及更早。）两个刻意的设计：① **捕获端挂钩不受该开关影响、照常运行**——那份「正在画 JEI 内嵌界面」的现场状态同时是修复⑤的第二道闸（r31 起），跟着关会把⑤的保护漏掉；闸门只设在 `MultiblockEmbedOffset.x()/y()` 出口，开关关着时加进 GL 视口的偏移恒为 0，等效原样透传。② **配置文件会回填旧值**：装过 r34～r57 的机器里这行已经白纸黑字写着 `= true`，换新 jar 并不会自动改成 `false`——升到官方已修复的格雷后，开着④等于位移补两次、图会反过来偏向右下角，所以 `config/gtm_jei_startup_fix.toml` 注释、`fixesSummary`、`/gtmfix status`、进世界聊天与自检结论五处都会点名提醒这件事（`/gtmfix reload` 改完立刻生效）。其余①②③⑤四项修复与所有周边能力一字未动；`mod_version` 升到 `1.0.0-r58`，构建全绿。

r57 只做一件事：**适配格雷最新快照 `+c72e0cf`（Maven build 126）**，五项修复与 r51 以来所有能力一字未动。36a6b38→c72e0cf 是 **5 个提交、去重 377 个文件**：AOE 配置 UI 层数显示（#5559）、材料注册延迟机制重构（#5414，154 文件）、模块化护甲大改（#5516，236 文件）、消音器/维护仓/蒸汽排气阀报错显示（13 文件）、机械臂修复（#5581，3 文件）——与官方逐提交 `.patch` 文件头逐条比对。随后从格雷官方 Maven 取到 build 126 真 jar（17,158,893 字节，SHA-256 `4027c15b…fd317a6`，与目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+c72e0cf`），逐条 `javap` 复核七条 Mixin 挂钩、19 个 GTM 钉点类与内嵌 ModularUI 的 15 个钉点类。**本轮值得跟玩家说清楚一句**：格雷这次真的动了我们钉过的类——`GTRegistries`（配方分类注册表所在的那个类）被上游重构，删掉了它自带的延迟注册缓冲管线（`register` / `actuallyRegister` 等四个内部方法与两个私有字段），还新增了护甲模块注册表。但逐条核对下来**对我们的修复零影响**：本模组对这个类的唯一用法是反射读 `RECIPE_CATEGORIES` 这一个公开字段，它的类型与签名在两个版本之间逐字节一致，注册填充照样发生在 JEI 加载之前的启动阶段。其余 18 个 GTM 钉点类与 build 124 存档**逐行 diff 为空**；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链原样存在，五项修复继续全部需要。内嵌 ModularUI 与 build 124 **逐字节相同**（1,798,708 字节，SHA-256 `2774f7c7…b2606d`，上一轮那次换件之后没有再换件），15 个钉点类本轮仍独立重跑 `javap` 全命中。源码 24 个格雷/MUI 类名串在 build 126 逐个验存在性（21 命中，唯三 MISS 仍是既有有意反证）。真值：`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 126、正文 `GTRegistries` 一块按真 jar 重建（这份存档自建档以来正文第一次有内容变化，其余 18 块逐行未变）、新增 `modularui-nested-in-gtceu-c72e0cf.javap.txt`；`mod_version` 升到 `1.0.0-r57`，构建全绿。

r55 只做一件事：**适配格雷最新快照 `+36a6b38`（Maven build 124）**，五项修复与 r51 以来所有能力一字未动。d73adfb→36a6b38 是 **10 个提交、去重 22 个文件**：两份 lang 翻译（俄中各一）、堆叠标签过滤器防「量子纠缠」（#5486，7 个过滤器类 + 过滤仓 + 磁化行为）、旋转炉贴图两处、GT 矿石幸运掉落的**可选**配置（#5552，在 `ConfigHolder.GameplayConfigs` 里纯新增布尔字段 `enableOreFortune`，默认关——本模组反射只读 `compat.hideOreProcessingDiagrams` 与 `machines.doBedrockOres` 两个键，与此零交集）、Spooler/Welder/HSS-E 配方补漏、`isStackDataItem` 误判、维护仓 UI 文本、AE2 染色喷壶色序——与官方逐提交 `.patch` 文件头逐条比对，**本模组钉的 19 个 GTM 类里唯一被动的是 `ConfigHolder.java`，且只是上面那个纯新增**。随后从格雷官方 Maven 取到 build 124 真 jar（16,919,208 字节，SHA-256 `057f8e97…031a1011`，与目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+36a6b38`），逐条 `javap` 复核七条 Mixin 挂钩、19 个 GTM 钉点类与内嵌 ModularUI 的 15 个钉点类：GTM 侧与 build 115 存档**逐行 diff 为空、零漂移**；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链原样存在，五项修复继续全部需要。本轮**唯一真正的变化发生在格雷 jar 的内嵌界面库里**：ModularUI 自 build 101 起连续 6 版逐字节相同后**第一次换件**（格雷的依赖声明没动，是 ModularUI 上游重发了同版本号的浮动快照；1,798,556 → 1,798,708 字节）。我们把新旧两份内嵌件做了 899 条目逐项 diff：类不多不少（757 个），内容有变的只有 7 个类（ModularUI 自己的配置两件套、`TextureRegistry`、`BaseSchemaRenderer` 及其三个内部类），**没有一个落在我们的钉点上**；15 个钉点类在两版内嵌件上 `javap -p` 逐行一致，三个 Mixin 锚点方法按精确描述符全命中；连变得最多的 `BaseSchemaRenderer` 也仍在恰好一处调用我们挂钩的那个视口方法（挂在被调方法入口、偏移量运行时实测，不受调用方内部改动影响）。真值：`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 124（正文 19 块逐行未变）、新增 `modularui-nested-in-gtceu-36a6b38.javap.txt`（换件逐条目 diff 全记录）；`mod_version` 升到 `1.0.0-r55`，构建全绿。

r53 只做两件事，**五项修复的运行逻辑与 r51 / r52 一字未动**：① 把上一轮按格雷最新快照 `+d73adfb`（Maven build 115）重做的核对凭据**第一次打进真正的 jar**——r52 那轮只改了说明文字与 javap 存档、没出包，所以装了 `+d73adfb` 的玩家手上最新的可用包就是 r53；② 修好 `README.md` 里两处上一轮编辑留下的排版伤：版本历程表 r52 那一行的结尾误把「这几段经验一句话总结：Mixin 的错要分成三种……」那段的开头吞进了同一个单元格（表格行与正文糊成一行），以及正文里 r46 上面多出一行只有「r46 只做一件事」的残句——两处都按原文拆回 / 删掉，一字未增删。核对凭据沿用 r52 的真值存档（`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 头部为 build 115、`modularui-nested-in-gtceu-d73adfb.javap.txt`），本轮未重新取 jar、未重跑 `javap`；成品 jar 的版本号由构建时统一盖章为 `1.0.0-r53`，`compileJava` 全绿。

r52 只做一件事：**适配格雷最新快照 `+d73adfb`（Maven build 115）**，五项修复与 r51 的所有能力一字未动。d208a65→d73adfb 是 **6 个提交、去重 84 个文件**：多方块可扩展结构的图案构建器（cherry-pick #5500）、`GTRecipeType` 一处（#5541「XEI 重新显示自定义配方逻辑」）、无线充电器机器与其 13 档电压方块（#5501，一个提交就占 49 个文件）、空机器里设程序电路（只改 `GTMuiWidgets`）、流体与工具提示等一批（cherry-pick #5537/#5531，含格雷自己的 EMI/JEI mixin 与 `gtceu.mixins.json`）、curios 标签转 datagen（#5542）——与官方逐提交文件清单逐条比对，**本模组钉的 19 个 GTM 类一个都不在里面**（上一版 r51 唯一被动过的 `ConfigHolder.java` 这轮也没再动），改动涉及的 30 个 Java 类在本模组源码里按类名整词搜索全部零命中。随后从格雷官方 Maven 取到 build 115 真 jar（16,915,183 字节，SHA-256 `647c53c8…d31b39a6`，与目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+d73adfb`），逐条 `javap` 复核七条 Mixin 挂钩、19 个 GTM 钉点类与内嵌 ModularUI 的 15 个钉点类：GTM 侧与 build 109 存档**逐行 diff 为空、零漂移**，内嵌 ModularUI **逐字节相同**（1,798,556 字节，自 build 101 起连续 6 版没变过）。`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链仍存在，五项修复继续全部需要；本轮没有改运行逻辑，只更新核对凭据与说明（**这一轮没有打出 jar**，同一份凭据随 r53 一起交付）。

r51 只做一件事：**适配格雷最新快照 `+d208a65`（Maven build 109）**，五项修复与 r50 的所有能力一字未动。4157773→d208a65 是格雷的大合并「Port 1.20 to 1.21, September edition (#5477)」等 **19 个提交、85 个文件**（多方块谓词体系重构、程序电路 -1/0 语义、磁化金萝卜与易腐食物、数据组件与管道改动等）——与官方逐提交文件清单逐条比对，本模组的钉点里只有 `ConfigHolder.java` 被动了 **1 行注解**（`RecipeConfigs.enchantedTools` 的重启限制从 MAIN_MENU 改成 GAME_RESTART，字段与签名都没动，本模组也不引用该项）。随后从格雷官方 Maven 取到 build 109 真 jar（16,885,779 字节，SHA-256 `66a81bf5…2b4f3fae`，与目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+d208a65`），逐条 `javap` 复核七条 Mixin 挂钩、19 个 GTM 钉点类与内嵌 ModularUI 的 15 个钉点类：GTM 侧与 build 106 存档**逐行 diff 为空、零漂移**，内嵌 ModularUI **逐字节相同**（自 build 101 起连续 5 版）。`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链仍存在，五项修复继续全部需要；本轮没有改运行逻辑，只更新核对凭据与说明。

r50 只做一件事：**适配格雷最新快照 `+4157773`（Maven build 106）**，五项修复与 r49 的所有能力一字未动。4a05735→4157773 之间的官方上游改动只涉及配方/材料数据、AE2 机器定义、流体存储工具提示和量子罐存档；本模组不引用这些类。随后从格雷官方 Maven 取到 build 106 真 jar，逐条 `javap` 复核七条 Mixin 挂钩、19 个 GTM 钉点类与内嵌 ModularUI 的 15 个钉点类，目标签名全部仍在。`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链仍存在，五项修复继续全部需要；本轮没有改运行逻辑，只更新核对凭据与说明。

r46 只做一件事：**适配格雷最新快照 `+d2ef26f`（maven build 101）**，五项修复与 r45 的所有能力一字未动。从格雷官方 maven 取到该构建真 jar（16,801,266 字节，内嵌 `neoforge.mods.toml` 自报 `version = "8.0.0-SNAPSHOT+d2ef26f"`，sha256 `d24ae3fa…aa0d7`），把七条 mixin 挂钩与全部反射钉点重新逐条 `javap`：GTM 侧 19 个钉点类、格雷内嵌 ModularUI 的15 个钉点类，输出与 `+3a1493f`（build 100）真值存档**逐行 diff 为空、零漂移**（顺带更正一处笔误：r43 文字写的「22 个钉点类」，其列举与 javap 存档实际都是 19 项，本轮起按实数标注）；`3a1493f→d2ef26f` 上游只有 **1 个提交改 1 个文件**——`api/multiblock/Predicates.java`（+2/-1，#5485「fix machines predicate not having a nonnull filter」），本模组源码不引用该类也不引用 `api.multiblock` 包（全量 grep 零命中），接触面零交集（官方 compare 全量清单核对）。崩溃链在 build 101 里**原样存在**——`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍是裸的 `invokestatic GTJEIPlugin.getRuntime()`（`javap -c` 确证），一个修复都不能少。真值存档：`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 101（正文逐行未变），新增 `tools/ground-truth/modularui-nested-in-gtceu-d2ef26f.javap.txt`（与 3a1493f 内嵌件逐行一致，并首次为内嵌 jar 记 sha256 指纹）。

r45 只做一件事：**修掉 r40~r43 打包里的一个致命笔误，其余行为相对 r43 零改动**。`neoforge.mods.toml` 中
gtceu/jei 两条依赖的 `side` 值曾写成小写 `client`，而加载器（FML）解析该字段走**大小写敏感**的枚举
`valueOf`——对用户实跑的 loader-4.0.42 反汇编确证：只有 `type` 字段带先转大写的归一化，`side`/`ordering`
都没有，枚举常量仅 `CLIENT/SERVER/BOTH`。小写值让整个 jar 在模组**扫描阶段**就抛
`No enum constant ...DependencySide.client`、被判「不是有效模组文件」——装了 r40~r43 的客户端启动即崩
（2026-09-30 用户日志）。r45 起写大写 `CLIENT`，依赖语义与 r40 的设计意图一字不差（客户端仍强制要求
格雷+JEI、专用服务端按侧跳过），五项修复本体一字未动，3a1493f（build 100）兼容结论继续有效。
连带的守门员失职也补了：`check_mod_metadata.py` 曾把小写错值写死成「正确形态」，现改为对**所有**
依赖块的 side/ordering 逐字节断言枚举常量名（真值：`tools/ground-truth/loader-4.0.42-modinfo-enum-parsing-javap.txt`）。

r43 只做一件事：**适配格雷最新快照 `+3a1493f`（maven build 100）**，五项修复与 r40 的所有能力一字未动。
从格雷官方 maven 取到该构建的真 jar（内嵌 `neoforge.mods.toml` 自报 `version = "8.0.0-SNAPSHOT+3a1493f"`），
把七条 mixin 挂钩与全部反射钉点重新逐条 `javap`：GTM 侧 22 个钉点类、格雷内嵌 ModularUI 的 15 个钉点类，
输出与 `+01bda09`（r39 基线）存档**逐行一致、零漂移**；两快照之间上游共 4 个提交 20 个文件
（滤筒过滤器数据组件化、工具 AOE 数据组件清理、LDPL 管道贴图、矿石研磨配方统一修复），
和本模组的接触面零交集（官方 compare 全量清单核对）。崩溃链在 build 100 里**原样存在**——
`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的第一条指令仍是裸的
`invokestatic GTJEIPlugin.getRuntime()`（`javap -c` 确证），一个修复都不能少。
真值存档：`tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt` 重建为 build 100，
新增 `tools/ground-truth/modularui-nested-in-gtceu-3a1493f.javap.txt`（与 01bda09 内嵌件逐行一致）。

r40 只做一件事：**把「服务端」这件事从头到尾说清、并修掉打包里一个真问题**（五项修复本体一字未动）。
用户质疑「模组装在服务端难道就没有兼容性问题吗，怎么可能不用装」——拿真字节码逐条查证：
要修的五项毛病在专用服务端上**物理不可能触发**（格雷 `CategoryIcon` 构造第一句就是 `isClientSide`，
服务端直接 return；JEI 的插件加载整体关在 `Dist.isClient()` 之后），「不用装」成立；
但 r39 及以前把 `gtceu`/`jei` 依赖声明成 `side="BOTH"`＋required——服务器普遍不装 JEI，
误装本模组的服务器会被依赖检查当场挡死开服，**这个兼容性问题真实存在、用户说对了**。
r40 把这两条依赖改为仅客户端侧（FML 按物理侧过滤依赖校验，javap 实证；值须写大写 `CLIENT`——
r40~r43 误写小写导致客户端启动即崩，r45 修正，见版本历程），给构造函数加
专用服务端分支（只留一句「本模组闲置、可安全移除」的日志），三份说明文字与 README 同步，
全部依据存 `tools/ground-truth/server-side-noop-javap.txt`。详见〈服务端要不要装？——r40 说透〉一节。

r39 只做一件事：**适配格雷最新快照 `+01bda09`（maven build 96）**，五项修复与 r38 的所有能力一字未动。
拿与用户实装同一份 jar 全量 `javap`，把七条 mixin 挂钩与全部反射钉点逐条复核——签名零漂移；
build 95→96 官方源码 diff 只有 5 个文件（AE2 存储总线 ×3、Jade 提示 ×2），和本模组的接触面零交集；
`CategoryIcon` 抢跑 `GTJEIPlugin.getRuntime()` 的启动崩溃链在 01bda09 里**原样存在**，一个修复都不能少。
额外收获：这次把格雷 jar 内嵌的 `modularui-mc1.21.1-3.3.1-SNAPSHOT.jar` 的字节码也拿到了本地，
muicompat 三条界面校正的证据等级由「官方仓库源码」升为「运行时同一份字节码 javap 确证」
（真值存档 `tools/ground-truth/gtceu-8.0.0-snapshot.javap.txt`、
`tools/ground-truth/modularui-nested-in-gtceu-01bda09.javap.txt`）。

r38 新增**配置防呆**（`ConfigGuard`），修复本体依旧一字未动：手改 toml 把某项填坏（`abc`、带引号的 `"40"`、
`4.5`、超范围、键名拼错、整份语法写坏）时，NeoForge 原本全是静默处理——悄悄回默认、悄悄夹边界
（`-5` 会被夹成 `-1`「一份都不删」，**不是**回默认 20！）、悄悄删行、甚至把整份文件备份成 `.bak` 后重建回
全默认。现在模组在游戏动手纠正**之前**用它自己的判据把玩家原文过一遍，凡没被原样采用的项，逐条明说
「**这一项看不懂，本次按默认 X 走**」，并写进逐行日志、现场报告、进世界聊天栏与 gtmfix 的 status/reload 回显。
实测判据与行为记录：`tools/ground-truth/neoforge-1.21.1-config-correction-facts.md`。

r36 **五项修复本体一字未动**，只加了三样「坏了会自己说」的排查能力（无新配置项、无新命令参数）：
① **静默失效自检**（`FixHealth`）——界面校正的 mixin 配置是 `defaultRequire=0`，注入目标找不到时宁可跳过
不崩，代价是格雷 / ModularUI / JEI 一更新、校正就**一声不响地不干活**。现在每条校正两道判据：
反射预检「钉住的目标类与方法还在不在」＋运行时数「挂钩真跑过没有」（弹出菜单那条再加一道：
显示过任何 ModularUI 界面而挂钩一次没跑＝大概率没落地）；结论逐条写进现场报告与启动日志
（`[校正自检]` 行），可疑时进世界聊天栏加一条 `⚠` 并教你把哪份文件发回来。
② **本模组版本出现在所有输出里**——逐行日志头部新增「本模组版本」一行（原先只有 Java/系统版本），
`/gtmfix status` 也明写；并且自动扫 `mods` 文件夹：装了不止一份 `gtm_jei_startup_fix*.jar`
就在报告/status/聊天里提醒「只留最新那一份」（多份同名 jar 会同时打补丁，行为不可预测；
若扫到比正在运行的还新的 r 号，还会明说你可能装反了）。
③ **上次是不是崩了**——进程退出时日志会补一行「进程退出」收尾；下次启动反查最近一份旧日志末尾
有没有这行，没有＝上次硬崩/被强杀（或上次游戏没关），进世界提醒与 status 直接点破，
并给出那份文件的绝对路径和它最后停在的行。

r34 把配置文件从两项扩成**四组**，并新增游戏内命令 `/gtmfix`（注释全部中英双语，见下面「配置文件」一节）：
① `[fixes]`——五个修复（启动崩溃 / 格雷分类补注册 / RecipeSlot 字段 / 多方块 3D 预览 / 弹出菜单不出屏）
**各给一个独立开关**，默认全 `true`＝行为与 r32 一字不差；将来官方修好哪一个，就只关掉那一条；
② `[logs] writeStartupLog` 与 `[report] enabled`——两个**写文件总开关**：关掉后模组照样干活，
本次启动一个字节都不往游戏目录里写（整合包发布给别人时用）；
③ `/gtmfix status｜reload｜report`——不开作弊就能敲：看各开关现状、改完配置立刻重读生效、
拿现场报告与启动日志的完整路径。
r32 的两项（`messages.joinChatReminder` 与 `logs.startupLogKeep`）原样保留；r31 及以前的五项修复，
这一版几何/注册逻辑一字未动（只是各自多了一道配置判断，开关默认全开）。

（r31 那一版重写的是**「弹出菜单不出屏」**：拿格雷与 ModularUI 两边源码取到真凭据——那份缺失部件
列表是可滚动的，而滚动从不写进子部件坐标，菜单照的是一份「没滚动」的位置，r28/r30 少的就是这一个量；
同时删掉「实在放不下就往屏幕边贴」的兜底（「顶到左上角」就是这么来的）和一条目标类根本不存在的死挂钩。
详见「问题四」。r24/r28/r30/r31 那几项几何逻辑这一版都没再动。）

先解释几个名词（后面还会用到）：

- **Mixin**：在运行时给别人的代码打补丁的机制。
- **JEI**：游戏内查看「这个物品怎么做出来」的模组（默认按 R 看用途、U 看来源）。
- **NPE（空指针异常）**：代码拿到一个 `null`（空）却直接当对象用，游戏因此崩溃。
- **描述符（descriptor）**：JVM 里精确描述一个方法「参数是什么类型、返回什么类型」的字符串；Mixin 用它来认方法。

## 这个模组修四件事

1. **启动崩溃**：GTM 的 `GTRecipeCategories` 在静态初始化时就构造分类图标，图标当场调用 `GTJEIPlugin.getRuntime()`，而 JEI 要到初始化的最后才把运行时交给 GTM，于是拿到的是 `null` → NPE，游戏起不来。
2. **JEI 里看不到格雷配方分类**：GTM 这个快照把 `registerCategories` 里注册主分类的那一行**自己注释掉了**，只注册 6 个特殊分类（多方块信息、矿脉图等）。配方还在交，但 JEI 对「没有分类的类型」直接丢弃，玩家就一个格雷分类都看不到。
3. **JEI 里格雷的多方块 3D 结构图偏左上角**（r24 修复；**r58 起默认关**——格雷官方自 `36a6b38`（build 124）起已修好此问题，`d73adfb` 及更早的老快照把 `fixes.enableMultiblockEmbedOffset` 改回 `true` 即可继续用本校正）：页面里的槽位、按钮、滑块都长在正确位置，只有中间那张结构图整体往左上角跑，鼠标点到的和看到的也对不上。根因在 ModularUI——那张图是真用 OpenGL 视口渲的，而 GL 视口不跟 `GuiGraphics` 的位姿走。见下面「问题三」。
4. **控制器里「可使用的类型」那排方块开到屏幕外面**（r28 引入，r30、r31 两次重写摆法）：机器结构没长对时，控制器界面逐行列出缺失的方块（一份**可滚动**的列表），鼠标放到某行旁边的小按钮上就展开「这个位置能用哪些方块」。**越往下的行，展开出来的位置也越往下，最后整个开出屏幕外**，看不见也就点不着，玩家以为「查配方」这个功能没了。根因有两层：弹出菜单的方向在 ModularUI 里是写死的（永远开在按钮下方，全库没有自动翻转），而它锚的是那份**不含滚动位移**的按钮坐标。r31 的摆法是「先把滚动位移减掉，按按钮在屏幕上真正的位置放，放不下就翻到按钮上方；任何一环认不准就完全不动」。见下面「问题四」。

## 问题一：启动崩溃（r5 的修法，一直在生效）

GTM 的 `GTRecipeCategories` 静态初始化时会构造一批分类图标，每个图标当场调用 `GTJEIPlugin.getRuntime().getJeiHelpers()...`。JEI 是在自己初始化的**最后**才把运行时（`IJeiRuntime`）交给 GTM 的，这条链发生时 `getRuntime()` 还是 `null` → NPE 崩在启动路上。

r5 的做法：未就绪时不返回 `null`，而是返回一个**会自动恢复的占位图标**（尺寸与真值一致）。GTM 会把它存进自己的字段，JEI 注册分类时缓存的也是这个占位对象；等 JEI 就绪后，占位对象在**被用到的那一刻**换成真实图标，之后透明转发。恢复不依赖时机先后——只要有人用到它，它就自愈。


## 问题二：JEI 里看不到格雷分类（r6 起补注册，r8 修对目标类）

GTM 这个快照的 `registerCategories` 源码长这样（本模组核对的是与实装同一构建的快照）：

```
for (GTRecipeCategory category : GTRegistries.RECIPE_CATEGORIES) {
    if (category.shouldRegisterDisplays()) {
    }
    // registry.addRecipeCategories(new GTRecipeJEICategory(jeiHelpers, category));   ← GTM 注释掉了
}
```

也就是说：研磨、分离、化学合成……这些主配方分类一个都没进 JEI。**r8 修的正是这里最关键的一步**：GTM 的 `GTRecipeJEICategory` 实际在 `com.gregtechceu.gtceu.integration.recipeviewer.jei.recipe` 包下（注意最后多一层 `recipe`），r6/r7 按 `...jei` 包名去找，所以补注册从来没命中过——这才是「格雷分类补不上」的真正缺口。r8 改成正确包名，并把取 `RecipeType` 的方式钉死。

补分类时以「JEI 里已有分类的 uid 集合」去重，GTM 已注册的一个不碰；每条补录单独 try/catch，单个失败不影响其它分类，更不影响启动。

## 分工：谁做什么（r8 的行为）

| 事情 | 谁做 | 说明 |
| --- | --- | --- |
| 格雷配方分类页面 | **本模组补** | 用 GTM 自己 `memoize`（把函数结果缓存起来，同样输入永远返回同一个实例）的 `GTRecipeJEICategory.TYPES` 拿 `RecipeType`，保证与 GTM 后续交配方、交机器定位用的是**同一个实例**，天然对接 |
| 配方内容 | **GTM 自己提交**（默认） | 本模组只在检测到「同时装了 EMI，且 GTM 被它自己的 `isEMILoaded()` 守卫整体跳过」时才代交，通常什么都不做 |
| 机器定位（催化剂） | **GTM 自己登记** | 催化剂就是 JEI 里「哪台机器能看这个分类」的小图标；本模组不再重复登记（旧版重复登记会出双份） |

## 问题三：JEI 里格雷的多方块 3D 结构图偏左上角（r24）

打开 JEI 的「多方块结构信息」页（电力高炉、蒸馏塔那一类），中间那张可以转可以缩的结构图会整体偏到左上角，
而同一页里的部件列表、滑块、按钮都在原位。

**渲染链（三方源码逐段核对）**：

```
GTM  MultiblockPreviewWidget（200x180 的 ModularUI 部件树，页面尺寸由 getMaxWidth/getMaxHeight 给出）
 └─ MUI  SchemaWidget.draw()
     └─ MUI  BaseSchemaRenderer.draw(context, x, y, w, h, theme)
         └─ MUI  Viewport.calculateOpenGLViewportFromRectangle(x', y', w, h)
             └─ RenderSystem.viewport(...)      ← 直接设 GL 视口
```

JEI 画一张配方页的约定是：先把 `GuiGraphics` 的位姿**平移到配方页在屏幕上的绝对位置**，再把鼠标坐标
**减去**这个位置、以「页内相对坐标」交给部件去画（JEI 19.56 源码 `RecipeLayoutDrawableErrored`、
`OffsetJeiInputHandler` 两处都是这个写法）。于是走位姿的 2D 内容自然落在正确位置。

但 GL 视口是**窗口像素级**状态，不吃位姿：格雷那张 3D 图的位置全靠 MUI 自己的坐标栈算，
而那份页面是一个 `UIType.EMBED` 的「虚拟屏」——主面板 `pos(0,0)`、屏幕区域原点也是 `(0,0)`，
MUI 3.3.1 里负责告诉它「你被摆在屏幕哪里」的 `EmbedHandler.EmbedWrapper.updateGuiArea(Rectangle)`
**是个空方法**。于是视口按「页面左上角 = 窗口左上角」来算，图整体偏左上角，
偏移量正好等于配方页在屏幕上的原点。

**r24 的修法**（两条客户端 mixin，独立配置 `gtm_jei_startup_fix_muicompat.mixins.json`，`defaultRequire = 0`）：

| 位置 | 做什么 |
| --- | --- |
| `ModularUIJeiCategory$UIWrapperWidget#drawWidget` 的 HEAD | 读 `GuiGraphics` 位姿的平移分量＝这块内嵌界面在屏幕上的真实原点，写进 `MultiblockEmbedOffset`；TAIL 收回 |
| `schema/Viewport#calculateOpenGLViewportFromRectangle` 的第 0/1 个入参 | 把上面那个原点加进去（MUI 自己那套「乘 GUI 缩放、Y 轴翻转」的逻辑一字未动） |

刻意只做「读＋加」，**不碰 JEI 传给 MUI 的鼠标坐标**：MUI 在 JEI 里的整套部件坐标本来就是页内相对的，
槽位悬停、提示、按钮点击都自洽，改了反而会全坏。结构图的射线拾取用的是同一个视口矩形做换算，
视口摆正后「看到的方块」和「点到的方块」自然对上。

三道保险：读数不像屏幕坐标（负数、超过一屏）就整帧不做位移；捕获连续失败 20 次就彻底停用；
偏移只在内嵌绘制的 100 毫秒有效期内非 0，所以玩家在自己机器里点开多方块主控方块的那个 3D 预览
（走的同一个渲染方法）偏移恒为 0，行为与没打补丁时一字不差。

**r58 变更：默认关**。格雷官方已自己修好了这个偏左上问题（r58 当时只按玩家实测确认、没取证具体
快照号；r59 补上了）——新版格雷上这份校正若还开着，等于位移补两次，图会反过来偏向右下角。
所以 `fixes.enableMultiblockEmbedOffset` 的默认值改为 `false`。r59 取 build 115 与 build 133 两份真 jar
对比 `BaseSchemaRenderer.draw` 字节码，把官方修复的门槛钉死为 **`36a6b38`（Maven build 124）**：
只有 `d73adfb`（build 115）及更早的老快照仍偏左上角，这类玩家把它改回 `true` 即可，校正本体一条没删。
两个实现细节：① 闸门只设在 `x()/y()` 出口上，
**捕获端 Mixin 不受开关影响照常挂**——它的 `inside` 状态同时是修复⑤的第二道闸（r31 起），
跟着关会漏掉⑤的保护；② **老配置文件会回填旧值 `true`**（装过 r34～r57 的机器换 jar 不会自动改），
升到已修复的格雷后请手动改回 `false` 或删文件重建——模组在配置文件注释、`/gtmfix status`、
进世界聊天与自检结论里都会点名提醒这两种情况。

## 问题四：控制器里「可使用的类型」菜单越往下越往下，甚至开出屏幕外（r28 引入，r30、r31 两次重写）

机器结构没长对时，控制器的界面里逐行列出「缺了哪些方块」，每行右边一个小按钮（格雷的 `ContextMenuButton`），
鼠标放上去展开「这个位置可以用哪些方块」。现象是：**行越靠下，展开出来的那排方块位置也越靠下，最后整个开到
屏幕外面**——看不见，也就点不着（玩家的说法是「配方查询功能修没了」）。

### 真正的根因：两层，缺一层都修不好（r31 用两边源码逐行确证）

```
第一层（r28 就查到的）：方向写死
  MUI  AbstractMenuButton.getMenu() → menu.resizer().relative(this)   // 菜单的「排版父」＝那个按钮
       默认 Direction.DOWN → resizer.topRel(1f)                        // 永远开在按钮下方，不会自动翻面

第二层（r30 的现场日志才暴露出来的）：菜单锚的是一份「没滚动」的坐标
  GTM  WorkableMultiblockMachine.getMainTextPanel
        → new ListWidget<>().width(166).height(130)          ← 缺失部件列表：130 高的可滚动视口
  MUI  AbstractScrollWidget.transformChildren(stack)
        → stack.translate(-getScrollX(), -getScrollY())      ← 滚动只是绘制/命中时的矩阵平移
  MUI  ListWidget.layoutWidgets
        → child.getArea().setRelativePoint(axis, p)          ← 子部件坐标按内容空间累加，永远不含滚动位移
```

合起来：玩家把列表**滚**到下面那些行（靠滚动它们是看得见的），菜单却按**没滚动**的坐标摆。
玩家日志里那句「按钮 306..324、可视区 0..240」就是铁证——按钮的绝对坐标确实在窗口外，可它在屏幕上看得见。
**少的就是这一个滚动位移。**

顺带确证的几条（都不是猜的）：

- 菜单是 `Menu<>().widthRel(1f).coverChildrenHeight()`，`widthRel(1f)` 相对的是「排版父」＝按钮 →
  **菜单宽永远等于按钮宽**（日志里的 18 就是它），`maxSize(40)` 是竖向滚动区的高度上限 → 高固定 40；
- 格雷在控制器界面里一次都没调用过 `direction(...) / openUp() / openDown() / openCustom()`
  （只在 JEI 预览页的智能过滤器封面上用 `openRightDown()`），所以清一色是默认 DOWN；
- MUI 的 `Direction` 只有一组静态定位器，全库 grep `fitToScreen / clampToScreen / restrictToScreen`
  一个都没有——它压根不问屏幕多大；
- `WidgetResizeNode` 确实自己声明了 `postFullResize()`，而 **`brachy.modularui.widget.WidgetNode`
  这个类在该版本（525 个 java 文件全量清单）里根本不存在** → r28~r30 那条「同类保险」mixin
  从来没命中过一次，r31 删除。

### r28 与 r30 各错在哪（为什么玩家看到「一律跑到同一个位置」「顶到左上角」）

| 版本 | 规则 | 后果 |
| --- | --- | --- |
| r28 | 越出可视区多少就往回挪多少（贴屏幕边） | 落点只由「可视区远端 - 菜单高」决定，越界 1 像素和 200 像素都落到同一个位置 |
| r30 | 按按钮矩形摆（4 个竖向候选位），放不下就翻面 | 按钮矩形仍然是**没滚动**的：「原样位」和「翻面位」**全都**在屏幕外 → 只能走兜底 `可视区远端 - 菜单高`，玩家日志 8 条清一色「比可视区高,尽量贴行」钉死在 y=196；窗口再小一点，兜底退回 `可视区近端` = **左上角** |
| r30 另一处 | 「宽≥600 或高≥400 才算面板」这种绝对像素阈值来认按钮 | 小窗口里整块面板都比这阈值小 → 把**面板**当成按钮摆，同样会把菜单推到角落 |

r30 还有一个已经修掉的隐患（保留在代码里，别再改回去）：MUI 的 `rx/ry` 在一次排版里会被**换两种含义**——
`Area.applyPos(px,py)` 把它当「相对排版父（按钮）」的规格读，紧接着 `StandardResizer.applyPos` 又改写成
「相对部件父（那块 `MenuPanel`）」，而 `InternalWidgetTree.resize` 里
`isSelfFullyCalculated() || resize(...)` 让已算过的节点**不会**重算规格。所以「往 `ry` 上加位移」等于
把位移喂给下一轮当规格读走。r28 看着稳定只是因为贴边位恰好是那个反馈的不动点。r30/r31 一律写绝对值。

### r31 的修法

挂钩位置仍然只有一条：`WidgetResizeNode#postFullResize` 的 TAIL（整棵树绝对坐标刚算完、还没开画那一拍）。
后面做的事：

1. **认锚点**：`menu.resizer().getParent()` 上的部件必须是 `AbstractMenuButton` 的实例（按类名
   `Class.forName` 判，字节码里不出现任何 MUI 类型）。不再用尺寸阈值猜。
2. **补滚动**：从按钮沿 `getParent()` 走到根，把沿途每个可滚动部件的 `getScrollX()/getScrollY()` 累加；
   对菜单自己走同一条链再累加一次，**两者相减**——父子共同的滚动自动抵消，不会重复补偿。
   认「谁平移了子部件」用的是特征（有一对返回 `int` 的 `getScrollX/getScrollY`），不认类名：
   MUI 里只有 `AbstractScrollWidget` 重写了 `transformChildren`，接口默认实现是空的。
3. **验坐标空间**：这张界面必须是「窗口本身那张屏」——读 MUI 自己的结构标记
   `screen.getContext().getUIType().isScreen`（`MODULAR_SCREEN=true`、`EMBED=false`），再叠一道「此刻不在 JEI 内嵌绘制中」。
   虚拟屏的坐标与窗口不同源（而且 `createEmbed` 存进去的还是**建页那一刻**的窗口尺寸），摆不准 → **整个菜单不动**，报告里留一条取证。
   这条链万一读不到，才退回「可视区与真实窗口尺寸重合」的兜底比对。
4. **摆位置**：竖向 4 个候选位、横向 4 个候选位（一一对应 `Direction` 的真实写法）。先用**没补偿**的
   按钮矩形把「原方向＋模组自己加的 offset」认出来，再把这套方向作用到**补偿后**的矩形上：
   原样位放得下就用原样位（通常等于一个字节不动），放不下就翻到按钮另一侧（往上开）。
5. **写绝对值**：`x/y = 目标`，`rx/ry = 目标 - 部件父原点`（绘制与命中走 `rx/ry` 变换链）。

### 「宁可不摆」具体是哪些情况

r31 把 r28/r30 那条「实在放不下就往屏幕边贴」的兜底**整条删掉**了。以下情况一律保持 ModularUI 原样，
一个字节不改：

- 认不出那一行的按钮（锚点不是 `AbstractMenuButton`、或拿不到排版父）；
- 按钮本体就在可视区外（补偿完还在界外，说明我们对这份坐标的理解不对）；
- 竖向／横向的朝向对不上任何候选位（别的模组用 `openCustom()` 自己摆过坐标）；
- 原样位和翻面位**都**放不进可视区（菜单比可视区还长）；
- 这张界面不是「窗口本身那张屏」（JEI 里的内嵌虚拟屏，`UIType.EMBED`）；
- 位移幅度超过 4096 像素（比任何真实屏幕都大，只能是我们算错）；
- 同一块面板里挂着两层菜单（父菜单＋子菜单）——父子各挪各的会断线。

每一种都会累计进聊天栏那行摘要（`完全没动 N 次／其中 K 次是因为那张界面不是窗口本身…`），
前两类还会各留最多 2 条现场报告，好让下一轮判断「闸是不是卡错了」。

**教训（三条，都别再犯）**：

1. 修「越界」不能只看落点在不在界内，还要看它**还属不属于原来那个控件**；而"属于"的判据必须是
   控件**在屏幕上真正的位置**，不是它在内容空间里的坐标。
2. 往别人的排版字段里「加位移」之前，得先确认这个字段在下一个周期会不会被它自己当成规格值读回去。
3. 拿不准就**不动**。给用户一个「原版那样的越界」远好过给一个我们凭空算出来的位置——
   前者他知道是模组的问题，后者会以为我们把别的功能弄坏了。

## JEI 多方块 3D 结构预览界面的汉化（r69）

格雷在 JEI 里给每台多方块机器都配了一页「结构预览」：左边是可旋转、可分层的 3D 结构图，
右边是图案字母与部件清单；从 GT 终端（GTM 的终端物品）里也能打开同一页。这一页上原来有两类英文残留：

1. **三句写死在字节码里的悬浮提示**（鼠标停在按钮上才会出现）：
   - 世界预览按钮（图标：世界标记＋屏障）：`Press to display preview in world!`
   - 镜像翻转按钮（图标：搅拌机进度条）：`Press to flip structure`
   - 分层按钮（图标：当前层号 A/1/2…）：`Layer Selection`
   它们是 `MultiblockPreviewWidget` 构造器 lambda 里 `Component.literal("英文原句")` 的实参，
   **不经过任何翻译键**——语言文件补不动，官方自己也没打算翻（对整个 recipeviewer 包的字节码常量池
   扫尾确认，硬编码英文句就这三句）。r69 用第四份 mixin 配置 `gtm_jei_startup_fix_lang.mixins.json`
   （`injectors.defaultRequire = 0`）在三个 lambda（`lambda$new$12/$15/$20`，d5bafc8 与 809dda7
   逐字节一致）现场把这一次 `Component.literal` 调用换成 `PreviewTextZh` 的判断：
   仅当**游戏语言以 zh 开头**且**原句逐字符相符**才换成 `translatable(gtm_jei_startup_fix.preview.tooltip.*)`
   （简中/繁中两份语言文件给了正式中文），其他语言、其他措辞、别的快照编号对不上时全部原样透传——
   非中文玩家和不生效场景与没装本模组一字不差。首次替换成功会往现场报告与启动日志写一行
   「3D 预览页文字汉化挂钩：本次已生效」，方便核对。纯显示层，无配置开关。

2. **两句官方漏发的翻译键**：同一页从 GT 终端打开时多出三个清理按钮，其提示用
   `gtceu.terminal.clear_multi`（清掉终端里保存的多方块结构布局——依据
   `TerminalBehavior.applyUserPreferences` 清 `MULTI_SCHEMA_INFO` 数据组件的真实行为撰写译名）与
   `gtceu.terminal.clear_preference`（清掉方块放置偏好）。这两个键在官方 jar 的**全部 9 份语言文件
   里一条都没有**（build 147 真 jar 验证；又一处官方漏发，性质同 r68 的 `recipe_category.gtceu.*`，
   页面上会直接把键名当提示显示）。r69 随 jar 在 `gtceu` 命名空间为这两键补齐 8 种语言
   （en_us/zh_cn/zh_tw/de_de/pt_br/ja_jp/ru_ru/uk_ua）；走的是 FML 跨 jar 语言文件合并机制
   （r68 已按 1.21.1 真字节码核实：`ClientLanguage.loadFrom` 对每个命名空间取全资源栈逐文件合并，
   并集不覆盖、与格雷既有键零重叠），纯资源、无开关，官方将来补上也只是并列不冲突。

## 安装

1. 把 `build/libs/gtm_jei_startup_fix-1.0.0-r78.jar` 放进**客户端**的 `mods` 文件夹。
2. **删掉所有旧的同名 jar**（手上有的话最多到 r72——r52、r59 和 r60 / r66~r67、r70 这几轮都没有出包，所以你不可能装到它们；尤其注意 r40~r43 这四份在客户端**启动即崩**、必须换 r45；以及 r28/r30 那两份带弹出菜单摆法的）：多个版本会同时打补丁，行为不确定。
   r36 起这一步模组自己会盯着——`mods` 里发现多份时会提醒你把旧的删掉。
3. **换 r58 及之后的包（当前 r78）时看一眼配置**：`config/gtm_jei_startup_fix.toml` 里 `enableMultiblockEmbedOffset` 那行，
   旧存档会回填着 `true`。格雷已是官方修复过偏左上问题的新版 → 手动改成 `false`（或删掉整个文件让游戏重新生成）；
   格雷还是老快照且结构图确实还偏左上 → 保持 `true` 就是对的。分不清就进游戏敲 `/gtmfix status`，它会把两种情况和后果念一遍。

本模组把 `gtceu` 与 `jei` 声明为**客户端侧**必需依赖（`neoforge.mods.toml`，r45 起为
大写 `side="CLIENT"`——该字段由加载器按枚举常量名大小写敏感地解析，小写会让整个 jar 被判无效，
r40~r43 正是栽在这里）：客户端上缺任意一个都没有可打补丁的目标，模组会拒绝加载并明说原因；
专用服务端则不检查这两条（详见下一节）。

## 服务端要不要装？——r40 说透

结论一句话：**不用装；装了也不修任何东西；而 r39 及以前「装了」确实有兼容性问题——这正是 r40 修的。**

- **为什么服务端没有这些毛病可修**（拿与用户实装同一份格雷 jar `javap` 的字节码，
  全文见 `tools/ground-truth/server-side-noop-javap.txt`）：
  - 格雷 `CategoryIcon` 构造函数的**第一道判断**就是 `GTCEu.isClientSide()`
    （即 `FMLEnvironment.dist.isClient()`）——专用服务端上直接 `return`，
    启动崩溃那条 `JeiCallWrapper.getRenderable → GTJEIPlugin.getRuntime()` 链**永远走不到**；
  - JEI 的插件加载与运行时分发（`registerCategories` / `onRuntimeAvailable` 这一整串）
    被 JEI 自己整个关在 `Dist.isClient()` 闸门之后——服务端从不实例化任何 `IModPlugin`；
  - 剩下三项（配方页 `RecipeSlot`、多方块 3D 预览视口、弹出菜单排版）目标全是 GUI/渲染类。
    五项毛病在服务器上没有一项能触发，**没有东西可修**。
- **「服务端不装、客户端装了会不会进不去服？」不会。** NeoForge 1.21.1 的进服协商
  按**网络通道**逐条对账，早就不做「两端模组列表整表比对」（FML 4.0.43 连 `displayTest`
  这个键都不再解析——真 jar 实证）。本模组一个 payload 通道都不注册、不碰存档、不碰注册表，
  所以：客户端装了、服务器没装 → 照常进服；服务器装了、客户端没装 → 也照常进服
  （但那个客户端自己该崩还是崩——修复是给客户端装的）。
- **「装在服务端完全没影响」这话在 r39 及以前是假的**——这正是用户指出来的点：
  r39 把 `gtceu`/`jei` 依赖写成了 `side="BOTH"`＋required，而服务器普遍**不装 JEI**
  （JEI 官方就允许服务器不装，连格雷自己都把 jei 声明为 optional）。
  谁把本模组误放进这样的服务器，服务端加载它时依赖检查当场失败，
  「Missing or unsupported mandatory dependencies: jei」**把整个服务器挡在开服门外**——
  修复模组自己制造了一次开服事故。**r40 修正**：依赖改为仅客户端侧（FML 的依赖校验
  第一步就是 `DependencySide#isCorrectSide()` 按物理侧过滤，javap 实证；r40~r43 把值误写成
  小写 `client`、连同「客户端行为不变」这半句一起不成立——该字段大小写敏感，装了就启动崩，
  r45 改回大写 `CLIENT` 才真正落地，见版本历程 r45 行），
  并给构造函数加了专用服务端分支——服务器上现在只会看到一句清楚的日志
  「本模组是纯客户端补丁，闲置于此，从 mods 删掉即可」，不再刷六段客户端文案。
- **单机/LAN 顺带说清**：单人存档与「对局域网开放」跑的是整合端，和客户端同一个进程、
  同一份 jar 加载，本模组照常生效，不需要任何额外操作。

## 说明文字分别在哪（改修复时别漏）

「本模组做了什么」这句话在项目里有**四份**载体，各自给不同的人看，很容易只改一处：

| 文件 | 谁读它 | 写作约束 |
| --- | --- | --- |
| `README.md`（本文件） | 看源码 / 网页的人 | 无约束，写得越细越好；标题带当前 r 号，〈安装〉一节的 jar 文件名必须是最新 r 号 |
| `src/main/resources/META-INF/neoforge.mods.toml` 的 `description` | 游戏内「模组列表」、NeoForge 系启动器 | 三段引号的字面量字符串，可换行 |
| `src/main/resources/META-INF/mods.toml` 的 `description` | 只认旧文件名的 HMCL | **必须是单行普通字符串，且整份文件不能有任何注释**，否则老解析器会读挂 |
| `src/main/resources/mcmod.info` 的 `description` | PCL2 社区版 | 必须是**合法 JSON**（一个逗号/引号错了整份就没了），也是单行 |

另有一份**只给玩家看的版本对照表** `docs/version-compatibility-matrix.md`，每轮出新包都要同步它，
漏改会被玩家当成「文档还停在旧版」（r72 之后就栽过一次：第三节举例的 jar 名一直写着 `…-r65.jar`，
玩家据此以为最新版是 r65）。它的固定更新点是五处：① 开头 ★「一眼结论」那一行的 r 号与格雷快照；
② 「本表最后更新」的 r 号；③ 〈一〉第 1 条「目前 rXX」；④ 〈二〉表头的「现在用 rXX」列名＋新快照一行；
⑤ 〈三〉表的最后一行（新 r 号）＋举例 jar 名＋〈三〉上面那句「当前最新的一颗」。**历史行里的旧 r 号一律不动**
（那是流水账），但任何**指向当前版**的位置都必须换新号。

前三份的 `version` 字段都写的是 `${mod_version}`，由 `build.gradle` 的 `processResources` 从
`gradle.properties` 现读——所以**改版本只改 `gradle.properties` 一处**，日志、报告、聊天摘要里显示的
版本（`FixReport.selfTag()` 也是从模组元数据现读）永远和 jar 文件名一致。
`description` 则是四份各写各的，改完记得四份一起过一遍（r29 就是补这一课）。

## 配置文件（r32 新增，r34 扩成四组）

第一次进游戏之后，游戏根目录会出现 **`config/gtm_jei_startup_fix.toml`**（和 `mods` 文件夹同级的
`config` 里）。它由 NeoForge 自带的配置系统自动生成，**每个选项上面的注释都是中英双语**，
直接用记事本改就行。r34 起一共管四组：

| 组 · 选项 | 默认 | 管什么 |
| --- | --- | --- |
| `fixes.enableStartupCrashFix` | `true` | 修复①：启动崩溃（JEI 未就绪时先给占位图标）。⚠ 关掉＝老崩溃回来，确认 GTM 官方修好再关 |
| `fixes.enableCategoryBackfill` | `true` | 修复②：JEI 里格雷配方分类的补注册 |
| `fixes.enableRecipeSlotCompat` | `true` | 修复③：RecipeSlot 缺字段补丁（以第一次打开配方页前的取值为准，改动重启才彻底重算） |
| `fixes.enableMultiblockEmbedOffset` | **`false`**（r58 起） | 修复④：JEI 里多方块 3D 结构图的位置校正。**r58 起默认关**——格雷官方自 `36a6b38`（build 124）起已修好这个偏左上问题（r59 取证确认），开着反而双重补偿（图偏右下）；只有 `d73adfb`（build 115）及更早的老快照、图仍偏左上角时才改成 `true` |
| `fixes.enableMenuKeepOnScreen` | `true` | 修复⑤：「可使用的类型」弹出菜单不出屏幕 |
| `messages.joinChatReminder` | `true` | 每次进入游戏时聊天栏弹的那几行提醒发不发。填 `false` 就一个字都不发 |
| `logs.startupLogKeep` | `20` | `gtm_jei_logs/` 里保留几份启动日志。填 40 只留最近 40 份；填 `-1` **一份都不删** |
| `logs.writeStartupLog` | `true` | （r34 新增）建不建这些逐行日志文件。填 `false`＝本次启动一个字都不写 |
| `report.enabled` | `true` | （r34 新增）写不写根目录那份 `gtm_jei_fix_report.txt`。填 `false`＝本次启动那个文件一个字都不变（已存在的旧文件不会被删） |

文件结构（**四个组 `[fixes]` `[messages]` `[logs]` `[report]` 一定都在，但组与组、选项与选项的
先后顺序不保证**——r34 拿成品 jar 离线真跑了一遍 `ModConfigSpec.correct(...)` 才发现落盘是
按配置库的映射顺序（本次输出竟是 report → messages → fixes → logs），与代码里的定义顺序不同；
这只影响观感，不影响任何功能。每个选项上方都带完整的中英双语注释，下面只放一条示意）：

```toml
[fixes]
	#修复开关 / Fix switches
	#这个模组一共在修 5 个 bug，这里每个各给一个开关。
	#r58 起默认：①②③⑤ 为 true，④多方块预览校正为 false（官方新版已修复，开着反而双重补偿）。
	enableStartupCrashFix = true
	enableCategoryBackfill = true
	enableRecipeSlotCompat = true
	# 默认 false；老快照（d73adfb / build 115 及更早）图仍偏左上角才需要 true
	enableMultiblockEmbedOffset = false
	enableMenuKeepOnScreen = true

[messages]
	#……（中英双语注释）
	joinChatReminder = true

[logs]
	# Default: 20
	# Range: -1 ~ 10000
	startupLogKeep = 20
	writeStartupLog = true

[report]
	enabled = true
```

几点要说清楚的：

- **开关默认值（r58 起）**：①②③⑤ 四条默认开，④「多方块预览校正」默认**关**（官方自 `36a6b38`（build 124）起已修复该问题，见「问题三」末段）。①②③⑤ 保持默认时，这几项行为与以前版本一字不差。⚠ 装过 r34～r57 的机器配置文件里 ④ 那行已回填着旧值 `true`，换新 jar **不会自动改成 false**——升到已修复的格雷后请手动改回。配置到手那一刻，
  两份日志里会各记一行 `[修复开关] …哪几个开着、哪几个被关了…`，出问题时一眼能看出是不是开关惹的。
- **关掉聊天提醒不损失任何排查能力**：`gtm_jei_fix_report.txt`、`gtm_jei_logs/` 那份逐行日志、
  游戏日志全都照写；报告里还会多一行 `[进世界提示] 已按配置关闭…`，用来证明这个开关确实读到了。
- **`writeStartupLog` / `report.enabled` 填 false 时是「本次启动一个字节都不写」**：因为 NeoForge
  在模组构造之后才读配置，日志与报告的落盘都被推迟到「配置读到那一刻」再决定（读不到时 5 秒后按
  默认值放行，诊断能力在最坏情况下不打折）。
- **份数改完不用重启**：配置被重新读到时会自动再清一次，并在本次启动日志里记一行
  `[日志保留] 配置已重新读取：… 现有 N 份，按「留 M 份」删掉了 K 份更早的`。
- **本次正在写的这一份永远不会被删**（所以 `0` 的含义是「只留这一次」，不是「删光」）。
- **填错有防呆（r38 起会明说）**：类型不对/超范围/键名拼错/整份语法坏掉，游戏都不会崩，但它是
  **静默**处理的：看不懂的写法回默认、超范围的数字夹到边界（`-5` 会被夹成 `-1`「一份都不删」——
  **不是**回默认 20！）、`4.5` 会被悄悄截成 `4` 用、拼错的键整行删掉、语法坏得离谱时原文备份成
  `gtm_jei_startup_fix-1.toml.bak` 再重建全默认。现在模组会在读配置时拿游戏自己的判据把原文先过
  一遍，每一条没被原样采用的项都喊一句「**这一项看不懂，本次按默认 X 走**」（超范围那条会特别
  注明夹到的是边界值），逐行日志、现场报告、进世界聊天栏、gtmfix 的 status 与 reload 回显四处同步。
- 删掉这个文件不影响任何东西，下次启动自动生成默认值。

**为什么清理旧日志、建日志文件、报告落盘都不在「构造模组」那一刻做**（这是个真坑，改回去就会误删/误写）：
NeoForge 21.1 的加载顺序是「构造模组 → 加载配置 → 注册 → CommonSetup」，构造函数里配置**还没读到**，
`ConfigValue#get()` 甚至直接抛 `IllegalStateException: Cannot get config value before config is loaded.`
（用 21.1.244 真 jar 跑过确认）。所以 r32 起取值一律走 `FixConfig` 的兜底方法（未加载时返回默认），
清理动作挂在 `ModConfigEvent.Loading/Reloading` 上，r34 起「建逐行日志」与「报告落盘」也推迟到同一时刻。
否则玩家把 20 改成 40，启动瞬间会先按 20 删掉一批——越改越少；说好不写文件的也会被先建半份。

## 游戏内命令 `/gtmfix`（r34 新增）

注册在 NeoForge 的**客户端命令表**上（`RegisterClientCommandsEvent`）：单机不开作弊能用、服务器上
普通玩家能用，因为它根本不走服务端权限。三条子命令：

| 命令 | 干什么 |
| --- | --- |
| `/gtmfix status` | 只读不改：五个修复开关、聊天提醒/日志份数/两个写文件开关、配置读到没有、多方块预览与弹出菜单校正各自的实时战况、各方块模组版本；**r36 起还念**：本模组版本一行、校正自检逐条结论（可疑时多一条 ⚠）、`mods` 里多份同名 jar 的提醒、上次启动是不是正常退出 |
| `/gtmfix reload` | 记事本改完配置保存后敲一下：强制 NeoForge 立刻重读（走它自己 `ConfigWatcher` 的同一内部路径），按新值把该重挂的钩子/清理重做一遍，再把结果念给你。不用重进世界，更不用重启游戏 |
| `/gtmfix report` | 打出「现场报告」「本次启动逐行日志」「配置文件」三份文件的**绝对路径**和存在状态，反馈问题时照着复制 |

说明两点：① 其实 NeoForge 自己一直盯着配置文件（保存后约一秒自动重读并广播
`ModConfigEvent.Reloading`），本模组的挂钩全都挂在这些事件上，所以 `reload` 更多是「不想等那一秒 +
要一句人话回显」；反射不到某些魔改过的 FML 内部结构时它会如实说明，不影响任何东西。
② 每条输出同时 `LOGGER.info` 一份，latest.log 与本模组的启动日志里都查得到。

## 启动日志在哪（r16 起）

游戏根目录（就是 `mods` 文件夹所在那一层）里会有**两处**现场记录：

| 位置 | 是什么 | 会不会被下一次启动顶掉 |
| --- | --- | --- |
| `gtm_jei_fix_report.txt` | 最新一次启动的完整现场（r9 起就有） | 会。整份重写，只留最新 |
| `gtm_jei_logs/startup-20260924-162009.log` | **每次启动一份**的逐行日志（r16 新增），文件名就是启动时刻 | **不会**。上一次、上上次的都原样留着 |

`gtm_jei_logs/` 里每一份的规则：

- **一次启动一个文件**，名字 `startup-yyyyMMdd-HHmmss.log`；同一秒内重开游戏会自动加 `-2`、`-3` 后缀，绝不覆盖已有文件。
- **每行前面带 `HH:mm:ss.SSS` 时间戳**，能看出「挂钩命中」和「补分类」之间隔了几秒、卡在哪一步之后就再没有下文。
- **文件头**记录启动时刻、游戏目录绝对路径、**本模组版本（r36 新增，与 jar 文件名一致）**、Java 版本、操作系统与架构、最大堆、运行侧（客户端/专用服务端）＋各模组版本；**文件尾**由 JVM 关闭钩子补一行「进程退出」，所以文件停在哪儿就说明现场到哪儿为止——r36 起这一行还被**下一次启动**反查：缺了它＝上次没走到收尾就没了（硬崩/强杀/没关游戏），进世界与 status 会明说并指路那份文件。
- **行到即落盘**（写完立刻 flush）：崩溃、强杀、手机启动器直接关掉，已经发生的那几行都还在。
- **保留几份由配置文件决定**（r32 起，见上面「配置文件」一节）：默认与以前一样留最近 20 份，超出的自动删最旧——且只删自己创建的 `gtm_jei_logs/startup-*.log`，绝不碰别的文件；填 `-1` 就一份都不删，填 40 就留 40 份。**本次正在写的这一份永远不参与删除。**
- 两边内容一致，写不进去时（目录只读等）自动只保留根目录那份与聊天摘要，不影响游戏。

反馈问题时发哪份：默认发**最新那份**（两份任选其一，内容一样）。要说「上次能进、这次进不去」，就把 `gtm_jei_logs/` 里**前后两次启动**的两份一起发。

不想要这个文件夹：直接删掉即可，下次启动会重建；它不影响任何修复逻辑。

## 构建

- 编译需要 JEI 官方 api jar，已经放在 `libs/` 下（离线也能编译），与用户实装同版本 `19.56.0.441`：
  - `jei-1.21.1-common-api-19.56.0.441.jar`（约 152 KB）
  - `jei-1.21.1-neoforge-api-19.56.0.441.jar`（约 2.7 KB）
  - 下载地址：https://modmaven.dev/mezz/jei/
- 这两个 jar 只用于**编译期**（`compileOnly`），**绝不打包进成品**。好处是让编译器替我们把关类名：名字写错直接编译不过（r7 的崩溃根源就是少了这一步）。
- 自检命令：`python3 tools/check_mixin_descriptors.py`。它查两件事：
  1. Mixin 回调方法的描述符是否与真实签名**逐字节一致**；
  2. 我们 class 里引用的每一个 `mezz/**` 类型是否**真实存在于 `libs/` 的 JEI api jar 里**（这一条专门拦 r7 那种「接口名凭印象写」的错）。
- 自检命令（r29 新增）：`python3 tools/check_mod_metadata.py`。专门拦「代码改了、说明没跟着改」这一类：
  1. 三份元数据的 `${...}` 占位符是否都能在 `gradle.properties` 里找到（Gradle 的 `expand` 只认这张表）；
  2. 字符串定界是否合法——`'''` 是否闭合、HMCL 兼容副本有没有混进 `#` 注释或多行字符串、`mcmod.info` 展开后是否仍是**合法 JSON**；
  3. 每一项**已发布**的修复，是否在三份 `description` 里都提到了（漏哪份报哪份，r29 就是被这条抓出来的）；
  4. README 的标题/成品名/版本历程行、以及 `.blockforge-deliverable.json` 的 `path`，是否都和 `gradle.properties` 里的 `mod_version` 对齐；
  5. `[[mixins]]` 声明的三份 mixin 配置文件是否真实存在（声明了但文件不在＝补丁静默不生效）。
  它是**结构检查**不是通用 TOML 解析器：运行环境是 Python 3.10 且没有 `tomllib`/`tomli`，所以按我们实际用到的写法逐条核对；
  唯一真解析的是 `mcmod.info`（走标准库 `json`）。**教训**：这脚本第一次跑就报了 2 条 FAIL，查下来是被检查的文件没错、
  **检查器自己错了**（`re.search` 带了 `re.S`，`(.+)$` 一路吃到文件结尾，后面的定界符判断全失真）——
  报警先怀疑报警的人，别顺手去改真相。
- 事实依据放在 `tools/ground-truth/` 的几份 javap 摘要里（哪份来自哪个 jar、哪个版本，都写在文件头）：
  - `gtceu-8.0.0-snapshot.javap.txt`：与实装同一构建的 GTM 快照（r39 起重建为 `+01bda09` / maven build 96；
    r43 再重建为 `+3a1493f` / maven build 100；r46 再重建为 `+d2ef26f` / maven build 101；r47 再重建为
    `+e297c53` / maven build 103；r48 再核对 `+4a05735` / Maven build 104；r50 再核对 `+4157773` / Maven build 106；r51 再核对 `+d208a65` / Maven build 109；r52 再核对 `+d73adfb` / Maven build 115（r53 沿用这份凭据，未重新取 jar、未重跑 `javap`）；r55 再核对 `+36a6b38` / Maven build 124（头部重建为 build 124、正文 19 块逐行未变）；r57 再核对 `+c72e0cf` / Maven build 126（头部重建为 build 126，正文 `GTRegistries` 一块按真 jar 重建——本档正文自建档以来第一次有内容变化，其余 18 块逐行未变；文件头写明每轮核对结论与 jar 的 SHA-256）；r58 **未重新取 jar**，沿用 build 126 这份凭据——本轮只把修复④的默认开关改成关，不碰任何挂钩，故无需新取证（官方修复④发生在比 `c72e0cf` 更新的快照，具体快照号本轮未取证，文档一律不写死）；r59 再核对 `+a373c6e` / Maven build 133（头部重建为 build 133，`CategoryIcon` 一块按真 jar 重建——新增 `texture` 字段一行，其余 18 块逐行未变；同时取回 build 115 真 jar 与 build 133 的内嵌件做 `BaseSchemaRenderer.draw` 字节码对比，把官方修复④的门槛钉死为 `36a6b38` / build 124）；
  - `modularui-nested-in-gtceu-01bda09.javap.txt`：格雷 jar 内嵌的 ModularUI 3.3.1-SNAPSHOT 字节码
    （r39 新增——muicompat 三条挂钩与 MenuKeepOnScreen 反射链自此有了运行时同款确证）；
  - `modularui-nested-in-gtceu-3a1493f.javap.txt`：同一内嵌件在 build 100 里的复核存档（r43 新增，
    与 01bda09 版逐行一致）；
  - `modularui-nested-in-gtceu-d2ef26f.javap.txt`：同一内嵌件在 build 101 里的复核存档（r46 新增，
    与 3a1493f 版逐行一致；头部新记内嵌 jar 的 sha256 指纹，供后续快照做字节级对照）；
  - `modularui-nested-in-gtceu-e297c53.javap.txt`：同一内嵌件在 build 103 里的复核存档（r47 新增，
    与 d2ef26f 版逐行一致，且内嵌 jar 本体 sha256 与 build 101 逐字节相同）；
  - `modularui-nested-in-gtceu-4a05735.javap.txt` / `-4157773.javap.txt`：同一内嵌件在 Maven build 104 /
    106 里的复核存档（r48 / r50 新增，内嵌 jar 本体与 build 101 起逐字节相同）；
  - `modularui-nested-in-gtceu-d208a65.javap.txt`：同一内嵌件在 Maven build 109 里的复核存档（r51 新增，
    内嵌 jar 本体与 build 101 起连续 5 版逐字节相同，15 个钉点类成员无漂移）；
  - `modularui-nested-in-gtceu-d73adfb.javap.txt`：同一内嵌件在 Maven build 115 里的复核存档（r52 新增，
    内嵌 jar 本体与 build 109 逐字节相同、自 build 101 起连续 6 版；15 个钉点类成员无漂移，
    并把旧档里「`Menu` 声明 `getMenu()`」这一处笔误按实况更正——该成员在 `AbstractMenuButton` 上）；
  - `modularui-nested-in-gtceu-36a6b38.javap.txt`：同一内嵌件在 Maven build 124 里的复核存档（r55 新增——
    自 build 101 起连续 6 版逐字节相同后**首次换件**：1,798,556 → 1,798,708 字节、SHA-256
    `57bd7acc…` → `2774f7c7…`；899 条目逐项 diff 仅 7 个类有变（`ModularUIConfig` 两件套、
    `TextureRegistry`、`BaseSchemaRenderer` 及其三内部类），无一在钉点上；15 个钉点类两版
    `javap -p` 逐行一致，`BaseSchemaRenderer.draw` 仍恰好一处调用被挂钩的视口方法）；
  - `modularui-nested-in-gtceu-c72e0cf.javap.txt`：同一内嵌件在 Maven build 126 里的复核存档（r57 新增——
    与 build 124 换件后的内嵌件**逐字节相同**（1,798,708 字节、SHA-256 `2774f7c7…`），本轮仍独立
    重跑 15 个钉点类的 `javap` 复核全命中、`WidgetNode` 反证依旧成立）；
  - `modularui-nested-in-gtceu-a373c6e.javap.txt`：同一内嵌件在 Maven build 133 里的复核存档（r59 新增——
    与 build 124/126 **逐字节相同**（1,798,708 字节、757 个 class、SHA-256 `2774f7c7…`，即连续三代同一件），
    15 个钉点类独立重跑 `javap` 全命中；另外记了 build 115 与 build 133 两版 `BaseSchemaRenderer.draw`
    的字节码对比，作为「官方修复④的门槛＝build 124 / `36a6b38`」的取证）；
  - `server-side-noop-javap.txt`：「五项毛病在专用服务端上物理不可能触发」与
    「依赖按物理侧过滤、进服按通道协商」的字节码依据（r40 新增——CategoryIcon 构造的
    `isClientSide` 早退、JEI 插件加载的 `Dist.isClient` 闸门、FML `DependencySide#isCorrectSide`、
    FML 4.0.43 不再解析 displayTest，四段反汇编原文连同素材 jar 逐条记录）；
  - `loader-4.0.42-modinfo-enum-parsing-javap.txt`：用户实跑的 FML 加载器对依赖枚举字段
    的解析方式（r45 新增——`side`/`ordering` 直接 `valueOf` **大小写敏感**、仅 `type` 有
    toUpperCase 归一化；`javap -p/-c/-v` 三段原文，r45「小写 client 启动即崩」的实证依据）；
  - `jei-19.27.0.340.javap.txt`：与实装同版本的 JEI api。

## 版本历程（都是真踩过的坑）

| 版本 | 干了什么 | 结果 |
| --- | --- | --- |
| r5 | 用「会自动恢复的占位图标」顶住 JEI 就绪前的空运行时 | 游戏能启动了 |
| r6 | 给 GTM 的注册流程挂尾巴，但 Mixin 回调参数写成了 `Object` | 与目标方法的字节码描述符不符 → 启动期 `InvalidInjectionException`，模组加载失败 |
| r7 | 把回调参数类型换成「凭印象写的 JEI 接口名」，其中 `mezz.jei.api.registration.ICatalystRegistration` 与 `IMenuCategoryDataRegistrar` 在 JEI 19 里根本不存在（前者现名 `IRecipeCatalystRegistration`，后者已移除） | 转换 Mixin 自己的类时就要解析回调里出现的每个类名（连局部变量表都要解析），解析不到直接抛 `ClassMetadataNotFoundException` → 模组加载失败。**这一步跟「目标方法有没有匹配上」无关，所以 `require = 0` 救不了它** |
| r8 | 编译期直接依赖 JEI 官方 api jar（`libs/` 下两个 jar，与实装同版本 `19.27.0.340`，`compileOnly`、绝不打包），类名写错就编译不过；三条注入描述符逐条对照与实装同一构建的 GTM jar 核实后钉死；另外修掉 `GTRecipeJEICategory` 包名找错（实际在 `...jei.recipe` 包下）这个真正的功能 bug | — |
| r9 | 现场报告（游戏根目录 `gtm_jei_fix_report.txt`）+ 进世界聊天摘要 + 轮询兜底诊断；编译期 JEI api 对齐用户实装的 `19.56.0.441` | 第一次能拿到用户机器的真实结论 |
| r12 | 版本号从模组元数据现读（日志/报告与 jar 文件名一致） | 现场报告揭示真相：分类/配方两条 **TAIL 挂钩永不命中**（同一 Mixin 的催化剂 TAIL 正常命中），JEI 里 GTM 特殊分类 0 个 |
| r13 | 用与用户同一构建的 GTM 官方 sources jar + JEI 19.56 实现字节码钉死根因：**GTM 这两个方法的方法体运行期中途抛异常，永远走不到结尾**（快照自己注释掉了主分类注册 → 分类缺失又让配方阶段第一句就抛「Recipe type not registered」→ JEI 19.56 的 `PluginCaller` 把插件的 RuntimeException 吞掉只记日志）。修法：`registerCategories/registerRecipes` 改在 **HEAD 接管**——`ci.cancel()` 后由本模组按 GTM 原顺序重放（6 个特殊分类逐个带配置守卫构造注册、主配方分类挂页、配方逐分类代交、程序电路内联补上），每步独立 try/catch，成败与真实异常逐条写进现场报告；兜底分类页补槽位底、动画箭头、耗时/EU·t 文本（治「页面变暗」「箭头没有」）；修诊断抢跑（注册流程没跑完前不许下「挂钩未命中」结论） | — |
| r14 | 适配 GTM 快照 17e1700：官方已自行恢复主分类注册，接管时**优先放行格雷原生页面类**，构造失败（老快照是抽象类）才退回本模组兜底页——新老快照都拿最优表现；程序电路页两种形态兼容；报告新增「格雷原生 X 页 + 本模组兜底 Y 页」账目 | 当前支持 34f02a6 与 17e1700 两个快照 |
| r15 | NeoForge 依赖下界与编译版本解耦（`gradle.properties` 新增 `neo_version_range`），运行要求从 `[21.1.244,)` 放宽到 **`[21.1.235,)`**：本模组用到的全部 NF 接口在 21.1.x 全系列零变化，放宽无兼容风险 | — |
| r16 | **每次启动留一份独立日志**：游戏根目录新建 `gtm_jei_logs/`，一次启动一个文件（`startup-yyyyMMdd-HHmmss.log`，同秒重开自动加 `-2` 后缀，绝不覆盖），逐行带 `HH:mm:ss.SSS` 时间戳、行到即落盘；文件头写启动时刻/Java/系统/最大堆/运行侧，尾部由关闭钩子补「进程退出」一行；只保留最近 20 份（仅删本模组自己的 `startup-*.log`；这个 20 从 r32 起变成配置项 `logs.startupLogKeep`，默认值仍是 20）。根目录 `gtm_jei_fix_report.txt` 照旧保留为「最新一份」 | — |
| r17 | **修「一点开配方页就崩」**：崩溃根因不在格雷也不在 JEI 本体——ModularUI 3.3.1 是对着 JEI 19.25 编译的，它的 `RecipeSlotAccessor` 按名字往 `RecipeSlot.allIngredients / displayIngredients` 两个 List 字段写数据；JEI 19.3x 起重构掉了这两个字段（用 modmaven 的 19.25/19.27/19.56/19.57 真 jar 逐版 javap 核对），`@Accessor` 定位失败在 sponge-mixin 里是硬错误 → `MixinApplyError` 崩游戏。本模组用独立 mixin 配置（`gtm_jei_startup_fix_jeicompat.mixins.json`，**priority 900：Mixin 自然顺序是数字小的先应用**——反编译 NeoForge 实用的 sponge-mixin 0.15.2 字节码 + 官方 `@Mixin` javadoc 双重核实，别凭直觉写更大的数；且查实单写配置 `priority` 不会传进 `MixinInfo.readPriority`，必须同时配 `mixinPriority`/注解 `priority`）+ 插件 `preApply`，在 `RecipeSlot` 类转换的最早时机用 ASM 把缺字段补回去；老 JEI（字段还在）原样跳过，没装 ModularUI 不补，任何异常只记日志不抛出。**教训**：sponge-mixin 分阶段应用——所有 mixin 的 `preApply` 先整体跑完，`@Accessor` 的字段定位在最后 ACCESSORS 阶段且读实时 `ClassNode`，所以补字段必然赶得上 | — |
| r18–r20 | 启动器封面一揽子：jar 根目录放 `logo.png` 并把 `logoFile` 指到它（游戏内 Mods 列表与各启动器都读得到）；额外写一份**无注释、无多行字符串**的 `META-INF/mods.toml` 兼容副本给只认旧文件名的 HMCL（已反汇编 FML 4.0.43 确认它不会因此把本模组判成 Forge 模组）；再补一份 `mcmod.info` 给 PCL2 社区版（官方 PCL2 根本不打开 jar，只按 sha1 联网配图，这一点已如实告知用户） | 启动器里能看到封面 |
| r24 | **修「JEI 里格雷的多方块 3D 结构图偏左上角」**：先按「JEI 把页面居中」的猜想用常量近似位移，用户实测仍有残留；改回按现场取值——从 `GuiGraphics` 位姿直接读出这块内嵌界面在屏幕上的真实原点，加到 MUI 设 GL 视口的入参上。**教训**：几何错位这种问题，拿常量去凑＝把「我算出的值」当成「游戏里真正用的值」，游戏分辨率一改变量就全变；凡是在绘制现场，就读现场的值（位姿、视口、窗口尺寸），不要猜常量 | — |
| r28 | **修「控制器里越靠下的缺失方块，展开『可使用的类型』那排方块越靠下、甚至超出屏幕」**：根因是 ModularUI 3.3.1 的弹出菜单方向写死（`Direction.DOWN → resizer.topRel(1f)`），全仓库没有任何贴屏幕边界/自动翻转的逻辑（`fitToScreen / clampToScreen / restrictToScreen / autoSize` grep 全为空），格雷也从不改方向，于是菜单顶边＝按钮底边，跟着行号一路开出屏幕。修法：在 MUI 排版链最后一拍 `postFullResize()` 的 TAIL 读现场值——菜单 `Area` 的 `x/y/width/height` 对比 `ModularScreen.getScreenArea()` 的**原点＋尺寸**（不是窗口尺寸），上/下/左/右四条边越出多少就挪多少，且**绝对坐标与相对偏移同步改**（绘制与鼠标命中都走 `rx/ry` 变换链，画面和点击一起回来）。同面板里有两层菜单时整块不动；连子节点列表都拿不到时整块停用。**另外两个教训**：① javadoc 里写 `LEFT_*/RIGHT_*` 这种含 `*/` 的字符串会**提前把注释关掉**，后面每个中文标点都变成 `illegal character`，一百条报错只指回一行——类型检查放过它，只有真编译能拦；② 「这个方法声明在哪一层」在没有 jar 可 `javap` 时属于**单一来源的事实**（ModularUI 是格雷 jar 里的 jar-in-jar），所以同一个回调向 `WidgetResizeNode` 与其父类 `WidgetNode` 各钉一条（钳位幂等，双命中无副作用），并在自检脚本里把没确证的那条如实报成「未确证（require=0）」，而不是为了输出好看塞进真值表 | — |
| r29 | **只改说明文字**：启动器与游戏内模组列表读的那三段 `description`（`neoforge.mods.toml` / HMCL 兼容副本 `mods.toml` / `mcmod.info`）里根本没提 r24 和 r28 这两项修复，玩家在游戏里看到的还是「修了启动崩溃和分类缺失」——补全为五项；顺带修掉描述里一句 r13 之前的旧说法（写的是「在 GTM 注册流程**出口**补齐」，而 r13 起早已改成**进门口 HEAD 接管**，因为原方法体半路抛异常根本走不到出口）。另在本文件新增「说明文字分别在哪」一节，列出这四份载体的格式约束（HMCL 那份不能带注释、mcmod.info 必须是合法 JSON），避免以后再漏。**另外加了一条自动闸门**：新脚本 `tools/check_mod_metadata.py`，专拦「修复改了、描述没跟着改」和「三份元数据格式被改坏」这两类（详见「构建」一节） | 修复逻辑与字节码一字未动；仍升版本号，因为描述文字打进 jar，不升就会出现「同名不同货」 |

| r30 | **重写「弹出菜单不出屏」的摆法**（两条 mixin 的挂钩位置一字未动）：r28 的规则是「越出可视区哪条边就往回挪多少」，落点只由「可视区远端 - 菜单高」决定 → 底部那一行的菜单顶边从 y=362 被挪到 y=309，**离自己那一行 37 像素，而且越界 1 像素和 200 像素都落到同一个位置**，玩家反映「越往下的行越是固定飘到一处」。r30 改成按**那一行的按钮**摆：从 `menu.resizer().getParent().getArea()` 拿按钮矩形（MUI 里 `relative(按钮)` 就是 `setParentOverride(按钮的节点)`），竖向四个候选位、横向两个——原样放得下就一个字节不动，放不下就翻到按钮另一侧（往上开），现场与候选位的差当作模组自己的 offset 保留。同时**改成写绝对值**（`y = 目标`、`ry = 目标 - 部件父.y`）：查清 MUI 的 `Area.applyPos` 用「排版父」把 `ry` 换算成 `y`，`StandardResizer.applyPos` 紧接着又把 `ry` 改写成「部件父」的相对值，而 `InternalWidgetTree.resize` 里 `isSelfFullyCalculated() \|\| resize(...)` 会让已算过的节点跳过规格重算——于是我们加进 `ry` 的位移会被下一次排版当成规格读走再推一遍；r28 看着稳定只是因为「贴边位恰好是那个反馈的不动点」。认不出朝向（`openCustom()` 自摆、父节点是整块面板）时退回 r28 的越界回挪，最坏情况与上一版一字不差；`resizer()/getParent()/getParentArea()` 也改成取不到只是不用这个能力，不再让 `Class.forName` 抛出去把整块校正停掉。**教训**：① 修「越界」不能只看落点在不在界内，还要看它**还属不属于原来那个控件**——脱离锚点的位置照样是 bug；② 往别人的排版字段里「加位移」之前，得先确认这个字段在下一个周期会不会被它自己当成规格值读回去，否则改的是反馈量不是位置 | — |
| r31 | **第二次重写「弹出菜单不出屏」**，并且第一次拿到两边的源码级凭据（格雷 `GregTechCEu/GregTech-Modern` 分支 `1.21`＝用户那个 `17e1700` 构建；ModularUI `brachy84/ModularUI-Modern` 分支 `1.21.1`＝`3.3.1-SNAPSHOT`）：缺失部件列表是一个 **130 高的可滚动 `ListWidget`**，而 `AbstractScrollWidget.transformChildren` 只做 `stack.translate(-scrollX, -scrollY)`，**滚动永远不写进子部件的绝对坐标**，菜单又正是照那份没滚动的坐标摆的 —— r28/r30 少的都是这一个量，所以两版都把菜单钉死在屏幕边同一个位置（r30 日志 8 条「比可视区高,尽量贴行」→ y=196），窗口小一点还会退回「可视区近端」= 玩家说的**顶到左上角**。r31：① 沿父链累加可滚动部件的 `getScrollX/getScrollY`（菜单自己那条链也累加一次再**相减**，共同父辈自动抵消）算出按钮**在屏幕上真正**的矩形；② 锚点改用类型判据（必须是 `AbstractMenuButton` 的实例，不再用「宽≥600 或高≥400」这种绝对像素阈值——小窗口里面板都比这阈值小）；③ 只承认「窗口本身那张屏」（读 MUI 自己的 `UIType.isScreen`，读不到才退回尺寸比对），JEI 里的内嵌虚拟屏一概不动；④ **删掉「往屏幕边贴」的兜底**，认不准就一个字节不改；⑤ 删掉目标类 `brachy.modularui.widget.WidgetNode` 的第二条挂钩（该版本 525 个 java 文件里查无此类，从 r28 到 r30 一次都没命中）。另给 r24 那条「读数不像屏幕坐标就不校正」的判据加上现场取证（最多 3 条，带当时的窗口尺寸）。**教训**：见「问题四」末尾三条 | — |
| r32 | **新增配置文件 `config/gtm_jei_startup_fix.toml`（注释中英双语）**，把玩家提的两件事变成可设置：① `messages.joinChatReminder` = 每次进入游戏时聊天栏弹的那几行提醒发不发（默认 true；关掉只影响聊天栏，报告与两份日志照写）；② `logs.startupLogKeep` = `gtm_jei_logs/` 保留几份启动日志（默认 20，也就是 r16～r31 一直写死的那个值；填 40 留 40 份，**填 -1 一份都不删**；本次正在写的这一份永远不参与删除）。用 NeoForge 自带的 `ModConfigSpec`（`net.neoforged.neoforge.common.ModConfigSpec`）而非自己解析文本：文件由游戏自动生成、注释由 `comment(...)` 写进 TOML、填错类型/超范围会被自动纠正而不是崩。**踩到并绕开的真坑**：NeoForge 21.1 的加载顺序是「构造模组 → 加载配置 → 注册 → CommonSetup」（反汇编 `net.neoforged.neoforge.internal.CommonModLoader` 看到 `loadConfigs(CLIENT)`/`loadConfigs(COMMON)` 在 `load()` 阶段），也就是**构造函数里配置还没读**，此时 `ConfigValue#get()` 直接抛 `IllegalStateException: Cannot get config value before config is loaded.`（用 21.1.244 真 jar 实测）。所以：取值全部走带兜底的方法（未加载返回默认），清理旧日志从「建日志文件时」改到 `ModConfigEvent.Loading/Reloading` 回调里做——否则玩家把 20 改成 40，启动瞬间会先按默认 20 删掉一批，越改越少；另外再留一条轮询兜底，防哪天事件不来。`ModConfigEvent` 是 `IModBusEvent`，只能站在模组总线上收（反汇编 `ModConfig#setConfig` 确认它走 `ModContainer.acceptEvent`），故 `@Mod` 构造函数改为注入 `IEventBus` | 只加配置与两处开关接线；五项修复的几何/注册逻辑一字未动 |
| r36 | **排查三连升级（五项修复本体一字未动）**：① **静默失效自检**（新 `FixHealth`）——`muicompat` 配置 `defaultRequire=0` 的本意是「注入目标找不到不许崩、宁可跳过」，副作用是格雷/MTM/ModularUI 一更新、界面校正就**一声不响地不干活**。现在每条校正两道判据：反射预检钉住的目标类与方法还在不在（`WidgetResizeNode#postFullResize`、`ModularUIJeiCategory$UIWrapperWidget#drawWidget`、`Viewport#calculateOpenGLViewportFromRectangle`、`GTJEIPlugin#registerCategories`——只 `loadClass` 不初始化，零副作用；mixin 本来也是在类加载那一刻应用，预检不会改变任何时序），加运行时「挂钩第一次真跑过」计数；修复⑤另加一条强判据：客户端轮询里探测玩家显示过任何 `ModularUI` 界面（屏幕类继承链里有 `brachy.modularui.screen.ModularScreen`）而挂钩没跑过 → 大概率没落地。结论进现场报告/逐行日志（`[校正自检]`），可疑时进世界聊天栏一条 ⚠：「界面校正本次可能未生效……请把日志发给作者」。② **版本号出现在所有输出里**——逐行日志头部新增「本模组版本」（此前那里只有 Java/系统/堆栈）；`/gtmfix status` 明写一次并**扫 `mods` 文件夹**：多份 `gtm_jei_startup_fix*.jar` 并存时提示只留最新（文件名 r 号比在跑的那份还新时点破「可能装反了」）。③ **上次退出反查**（`StartupLog.inspectPreviousRun()`，构造时跑、趁清理之前）——最近一份旧日志末尾缺「进程退出」收尾行＝上次硬崩/被强杀（或上次没关游戏）；进世界聊天与 status 直接指路那份文件的绝对路径和最后停在的行；第一次装、上次关了写日志、日志放了 30 天以上——一律中性一句，绝不瞎报警 | 只加诊断与提示，无新配置项；默认行为除「多说的这几行」外与 r34 一字不差 |

| r34 | **配置扩成四组 + 游戏内命令**：① `[fixes]` 给五个修复各一个独立开关（默认全 true＝行为与 r32 一字不差；崩溃修复关掉时日志/状态里带⚠警告），配置到手那一刻两份日志各记一行「[修复开关] 本次哪几个开着」；② `[logs] writeStartupLog` 与 `[report] enabled` 两个**写文件总开关**——为兑现「关掉＝本次一个字节都不写」，逐行日志的**创建**与报告的**落盘**都从构造时推迟到配置读到那一刻（期间行先攒内存，决定「写」时按原时间戳补写；5 秒轮询兜底防配置事件不来，最坏情况退回 r32 的照写行为）；③ 客户端命令 `/gtmfix status｜reload｜report`（`RegisterClientCommandsEvent`，不开作弊可用）：看开关与实时战况、强制立刻重读配置生效（反射走 FML 自己 `ConfigWatcher → ConfigTracker.loadConfig` 同一条内部路径，反射不到就如实说明——反正 NeoForge 本来就监视该文件，保存后约一秒自动重读）、打印三份文件绝对路径。`ModConfigs.getModConfigs` 登记表拿 `ModConfig` 与真实路径（r34 反汇编 loader 4.0.43 核实：`loadConfig` 是包私有 static、`Reloading(ModConfig)` 构造器与 `lock` 字段也是包私有，全部反射＋setAccessible，任何失败只降级） | 五个修复本体一字未动，只在入口各加一道配置判断；默认全开，不配置＝r32 行为 |

| r38 | **配置防呆（新 `ConfigGuard`，修复本体依旧一字未动）**：用户提的痛点——手改 toml 把 `startupLogKeep` 填成 `abc` 或负数时「静默退回默认值，你以为生效了其实没有」。先用反编译 21.1.233 的 `ModConfigSpec`/`ConfigTracker` ＋ 拿 night-config 真 jar 跑实测钉死游戏行为（记录在 `tools/ground-truth/neoforge-1.21.1-config-correction-facts.md`）：读文件后 FML 先问注册 spec `isCorrect(玩家原文)`，不通过才「备份 -1.toml.bak → 逐值纠正 → 写回」；看不懂的写法回**默认**，**超范围的数字夹到边界**（`-5`→`-1`＝一份都不删，不是回 20！），`4.5` 能过 `test` 于是连文件都不改、运行时被 `getInt` 截成 `4` 静默用，键名拼错的行被整行删掉，语法坏掉则整份重建回全默认。防呆实现＝注册给 FML 的 spec 包一层旁观：`isCorrect` 那一刻用 `ValueSpec.test/correct` 与 `ConfigValue.getRaw`（与运行时同一个取法）把原文过一遍，翻成人话「这一项看不懂，本次按默认 X 走」写进逐行日志/现场报告/进世界聊天栏/status/reload 回显；陌生键名给最接近的正确拼写；「整份读挂」用「本次 load 没被问过 isCorrect＋文件此前存在」判定并点破 .bak 位置；游戏纠正后自己写回文件触发的回声重载用 15 秒窗口保护，提示不会被冲掉 | 默认行为与 r36 一字不差；只在「有项没被原样采用」时多这几行提示 |
| r39 | **适配格雷最新快照 `+01bda09`（maven build 96），五项修复与所有能力一字未动**：从格雷官方 maven 取到与用户实装**同一构建**的 jar（内嵌件自报 `version = "8.0.0-SNAPSHOT+01bda09"`），把七条 mixin 挂钩与全部反射钉点逐条 `javap` 复核——`GTJEIPlugin` 四方法、`CategoryIcon$JeiCallWrapper` 两静态方法、`GTRecipeJEICategory`（具体类形态＋`TYPES`/`machineType`/静态注册口）、六个特殊分类构造器、`ConfigHolder` 两个开关字段、能力类 `CAP`/`of`/`mapIngredientToEntryList`、`GTRecipe` 取数链路，**全部一字未变**；build 95→96 官方源码全量 diff 只有 5 个文件（AE2 存储总线 ×3、Jade 提示 ×2），与本模组接触面零交集；启动崩溃链（`CategoryIcon` 抢跑 `getRuntime()`）原样存在——修复一个不能少。**顺带解除 r28/r31 记录的「本机局限」**：格雷 jar 里内嵌的 `modularui-mc1.21.1-3.3.1-SNAPSHOT.jar` 类名未重定位，muicompat 三条挂钩与 `MenuKeepOnScreen` 反射链的全部目标成员（含 `WidgetResizeNode.postFullResize()`、`UIType.isScreen`、`AbstractScrollWidget.getScrollX/Y`，以及「`WidgetNode` 查无此类」的反证）第一次拿到**运行时同款字节码**确证；两份 javap 真值重建/新增进 `tools/ground-truth/`。`require = 0` 与 `defaultRequire = 0` 按约定保留（防的是将来再变） | 装了 01bda09 的玩家换上 r39 即全套生效；行为与 r38 一字不差，变的是「核过的快照」与证据等级 |
| r40 | **回应「服务端难道不用装吗」的质疑——查证 + 修掉一个真存在的开服事故（五项修复本体一字未动）**。用户质疑「装在服务端肯定也有兼容性问题，怎么可能不用装」。逐条拿真字节码查证（全部反汇编原文存 `tools/ground-truth/server-side-noop-javap.txt`）：① 五项毛病在**专用服务端物理上不可能触发**——格雷 `CategoryIcon` 构造函数第一条指令就是 `GTCEu.isClientSide()`（即 `FMLEnvironment.dist.isClient()`）为假直接 `return`，那条 `getRenderable→getRuntime()` 崩溃链永远走不到；JEI 自己把插件发现与运行时分发整个关在 `Dist.isClient()` 之后（服务端从不实例化 `IModPlugin`）；`RecipeSlot`/ModularUI 全是 GUI 渲染类——所以「不用装」本身成立。② **但 r39 及以前的打包在服务器上确有个真兼容性 bug**：`gtceu`/`jei` 依赖写成 `side="BOTH"`+`required`，FML 的依赖校验第一步就是 `DependencySide#isCorrectSide()` 按物理侧过滤（javap 实证），于是任何装了本模组的**专用服务端**都被强制要求装 JEI——而服务器普遍不装 JEI（JEI 官方就允许服务端不装，格雷自己也把 jei 声明为 optional）。谁把这 jar 误放进没 JEI 的服务器，`Missing or unsupported mandatory dependencies: jei` 当场挡死开服。③ 进服握手不背这个锅：FML 4.0.43 已**不解析** `displayTest`（Forge 那套整表对账在 NeoForge 1.21.1 不存在），进服兼容性按**网络 payload 通道**协商；本模组零通道注册，两端装不装都不影响进服。**改**：`gtceu`/`jei` 依赖 → 仅客户端侧声明（`neoforge.mods.toml`，注释详列依据；当时值写成小写 `side="client"`——r45 反汇编实证该字段大小写敏感、必须大写 `CLIENT`，此笔误令 r40~r43 在客户端启动即崩，见 r45 行）；构造函数加**专用服务端分支**——只登记配置 + 一句明确的「本模组闲置于此、删掉即恢复原样」日志/报告行，不再刷六段客户端「修复已就位」文案;`check_mod_metadata.py` 新增 `check_dependency_sides()` 死盯这条回归（BOTH 直接 FAIL）;三份 description + README + gradle.properties 同步「服务端要不要装」说明 | 客户端行为按 r40 设计应与 r39 一字不差（客户端仍强制要求 gtceu+jei，缺则拒绝加载不变）——但小写 side 笔误使 r40~r43 的包在客户端**启动即崩**，设计意图到 r45 才真正落地；变化只在服务端：误装不再拖垮开服、日志不再误导 |
| r43 | **适配格雷最新快照 `+3a1493f`（maven build 100），五项修复与所有能力一字未动**：从格雷官方 maven 取到该构建真 jar（内嵌 `META-INF/neoforge.mods.toml` 自报 `version = "8.0.0-SNAPSHOT+3a1493f"`，16,801,219 字节），把七条 mixin 挂钩与全部反射钉点逐条 `javap` 复核——**GTM 侧 22 个钉点类**（`GTJEIPlugin`、`CategoryIcon`＋`CategoryIcon$JeiCallWrapper`、`GTRecipeJEICategory`、`GTRecipeCategory`、`GTRecipe`、`Item/FluidRecipeCapability`、`GTRegistries`、`ConfigHolder` 三件、`GTCEu$Mods`、六个特殊分类含 `ProgrammedCircuitJeiCategory`）与**内嵌 ModularUI 侧 15 个钉点类**（`ModularUIJeiCategory$UIWrapperWidget`、`Viewport`、`WidgetResizeNode`、`ModularScreen`、`Menu`、`AbstractMenuButton`、`IWidget`、`Area`、`UIType`、`AbstractScrollWidget`、`GuiContext`、两个 `EntryList` 等）的 javap 输出与 `+01bda09`（r39 基线）存档**逐行一致、零漂移**；`01bda09→3a1493f` 上游共 4 个提交 20 个文件（滤筒过滤器数据组件化、工具 AOE 数据组件清理、LDPL 管道贴图、矿石研磨配方统一修复——官方 compare 全量清单核对），与本模组接触面零交集；启动崩溃链原样存在——`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的 offset 0 仍是裸 `invokestatic GTJEIPlugin.getRuntime()`（`javap -c` 确证），一个修复都不能少。内嵌 `modularui-mc1.21.1-3.3.1-SNAPSHOT.jar` 与 01bda09 同版本同形态（1,798,556 字节、757 个 class、`WidgetNode` 依旧查无此类）。`gtceu-8.0.0-snapshot.javap.txt` 重建为 build 100，新增 `modularui-nested-in-gtceu-3a1493f.javap.txt`；`require = 0`/`defaultRequire = 0` 按约定保留 | 装了 3a1493f 的玩家换上 r43 即全套生效；行为与 r40 一字不差，变的是「核过的快照」标注与真值存档——但 r40~r43 共同携带的小写 side 笔误让这三版在客户端启动即崩（见 r45 行），真正「全套生效」从 r45 起 |
| r45 | **紧急修正：小写 `side="client"` 是致命笔误——r40~r43 的包装了客户端就启动崩（五项修复本体一字未动）**。用户实录：换 r43 后启动即崩，加载器在扫描阶段就报 `is not a valid mod file`（报错文件正是本模组那份 r43 jar，异常原文 `No enum constant net.neoforged.neoforgespi.language.IModInfo$DependencySide.client`）。拿用户**实跑的** loader-4.0.42 反汇编确证（真值：`tools/ground-truth/loader-4.0.42-modinfo-enum-parsing-javap.txt`）：`ModInfo$ModVersion` 构造器对三个枚举字段解析方式不一致——`type` 先 `toUpperCase(Locale.ROOT)` 归一化再 `valueOf`（所以小写 `required` 侥幸没炸），`ordering` 与 `side` **直接** `valueOf`、大小写敏感，而 `DependencySide` 常量只有 `CLIENT/SERVER/BOTH`。小写值在模组**扫描阶段**就抛异常，整个 jar 被判无效——依赖按侧跳过的 r40 设计从未真正生效过。**改**：`neoforge.mods.toml` gtceu/jei 两条 `side` → 大写 `CLIENT`（语义与 r40 设计意图一字不差）；`check_mod_metadata.py::check_dependency_sides()` 从「断言 r40 约定」升级为对**所有**依赖块的 side/ordering 逐字节断言枚举常量名——此前这条自检把小写错值写死成「正确形态」，守门员自己放行了，教训记进 docstring；两份 toml 的 description、主类 javadoc、gradle.properties 同步；README 安装节加「r40~r43 必须换 r45」警示 | r40~r43 用户**必须**换 r45（旧包启动即崩）；r45 相对 r43 除修好这个笔误外行为零改动，3a1493f（build 100）兼容结论与五项修复全部继续有效 |
| r46 | **适配格雷最新快照 `+d2ef26f`（maven build 101），五项修复与所有能力一字未动**：从格雷官方 maven 取到该构建真 jar（16,801,266 字节，内嵌 `META-INF/neoforge.mods.toml` 自报 `version = "8.0.0-SNAPSHOT+d2ef26f"`，sha256 `d24ae3fa…aa0d7`），把七条 mixin 挂钩与全部反射钉点逐条 `javap` 复核——**GTM 侧 19 个钉点类**（`GTJEIPlugin`、`CategoryIcon`＋`CategoryIcon$JeiCallWrapper`、`GTRecipeJEICategory`、`GTRecipeCategory`、`GTRecipe`、`Item/FluidRecipeCapability`、`GTRegistries`、`ConfigHolder` 三件、`GTCEu$Mods`、六个特殊分类含 `ProgrammedCircuitJeiCategory`；r43 行写的「22」系枚举计数笔误，列举与实际存档都是这 19 项，本轮起按实数标注）与**内嵌 ModularUI 侧 15 个钉点类**的 javap 输出与 `+3a1493f`（build 100）存档**逐行 diff 为空、零漂移**；`3a1493f→d2ef26f` 上游仅 **1 个提交 1 个文件**——`api/multiblock/Predicates.java`（+2/-1，#5485 machines predicate nonnull 过滤修复，官方 compare 全量清单核对），本模组源码不引用该类与该包（全量 grep 零命中），接触面零交集；启动崩溃链原样存在——`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载的 offset 0 仍是裸 `invokestatic GTJEIPlugin.getRuntime()`（`javap -c` 确证），一个修复都不能少；源码中出现的全部格雷/MUI 类名（含 @Mixin targets 与反射字符串）在 build 101 逐个 javap 过存在性（唯二 MISS 是 JeiDiagnostics 有意试探的旧包名候选与 GtRegistrationBackfill 的包名前缀常量，均非钉点）。内嵌 `modularui-mc1.21.1-3.3.1-SNAPSHOT.jar` 与 3a1493f 同尺寸同形态（1,798,556 字节、757 个 class、`WidgetNode` 依旧查无此类），首次为其记 sha256 指纹（`57bd7acc…8a3b29`）。`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 101（正文逐行未变），新增 `modularui-nested-in-gtceu-d2ef26f.javap.txt`；`require = 0`/`defaultRequire = 0` 按约定保留 | 装了 d2ef26f 的玩家换上 r46 即全套生效；行为与 r45 一字不差，变的只有「核过的快照」标注与真值存档 |
| r49 | **适配格雷快照 `+4a05735`（Maven build 104），五项修复与所有能力一字未动**：官方 jar 16,847,735 字节，SHA-256 `b07125188cecd410b834e2365cdcaa03c17e2f1056e0338229b844c9dcd5abb8`，内嵌 ModularUI 仍为 1,798,556 字节、SHA-256 `57bd7acc…8a3b29`；GTM 19 个钉点类、ModularUI 15 个钉点类逐条 `javap` 全部零漂移，七条挂钩与反射成员无需改动；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载在 build 104 仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，启动崩溃链仍存在，五项修复继续全部需要。上一版 r47 的完整历史记录仍保留在下方提交记录中。| 装了 4a05735 的玩家换上 r49 即可；本轮只更新快照核对凭据，运行逻辑与 r47 一字不差 |
| r50 | **适配格雷最新快照 `+4157773`（Maven build 106），五项修复与所有能力一字未动**：4a05735→4157773 上游共 2 个提交——`b955bb8`「Cherry Pick Rare Earth Line + ME Part Changes (#5519)」（材料/配方数据与 AE2 机器定义等 17 个文件）与 `4157773`「fix fluid storage tooltips & quantum tanks not saving data (#5508)」（`GTMachines`/`GTMachineUtils`/`QuantumTankMachine` 共 3 个文件）；本模组不引用这些类（源码全量 grep 零命中），接触面零交集（官方逐提交文件清单核对）。从格雷官方 Maven 取到 build 106 真 jar（16,849,622 字节，SHA-256 `df1d305a6da159adf0e70491cab67c829f6e7e223f10fc633d3096198f38d24a`，与目录 .sha256 一字对上），GTM 19 个钉点类与内嵌 ModularUI 15 个钉点类逐条 `javap` 复核——与 build 104 真值存档逐项一致、零漂移；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载在 build 106 仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，崩溃链原样存在，五项修复一个都不能少。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 106，新增 `modularui-nested-in-gtceu-4157773.javap.txt` | 装了 4157773 的玩家换上 r50 即可；本轮只更新快照核对凭据，运行逻辑与 r49 一字不差 |
| r51 | **适配格雷最新快照 `+d208a65`（Maven build 109），五项修复与所有能力一字未动**：4157773→d208a65 是格雷的大合并「Port 1.20 to 1.21, September edition (#5477)」等 **19 个提交、85 个文件**（多方块谓词体系重构、程序电路 -1/0 语义、磁化金萝卜与易腐食物、数据组件与管道改动等）。与官方逐提交文件清单逐条比对，本模组钉点内仅 `config/ConfigHolder.java` 被动 1 行——`RecipeConfigs.enchantedTools` 的注解值 `MAIN_MENU`→`GAME_RESTART`，字段与方法签名都没动，本模组也不引用该项（全源码 grep 零命中）。从格雷官方 Maven 取到 build 109 真 jar（16,885,779 字节，SHA-256 `66a81bf552282366e81810d180b3c295b9b21ef8cd78aab5eebb147e2b4f3fae`，与目录 .sha256 一字对上，jar 内自报 `8.0.0-SNAPSHOT+d208a65`），GTM 19 个钉点类逐条 `javap` 与 build 106 存档**逐行 diff 为空、零漂移**；内嵌 ModularUI 与 build 106 **逐字节相同**（1,798,556 字节、SHA-256 `57bd7acc…8a3b29`，自 build 101 起连续 5 版）；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载在 build 109 仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，崩溃链原样存在，五项修复一个都不能少。源码全部格雷/MUI 类名串在 build 109 逐个验存在性，唯三 MISS 仍是既有有意反证（旧包名候选、包名前缀常量、查无此类的 `WidgetNode`）。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 109，新增 `modularui-nested-in-gtceu-d208a65.javap.txt` | 装了 d208a65 的玩家换上 r51 即可；本轮只更新快照核对凭据，运行逻辑与 r50 一字不差 |
| r52 | **适配格雷最新快照 `+d73adfb`（Maven build 115），五项修复与所有能力一字未动**：d208a65→d73adfb 共 **6 个提交、去重 84 个文件**——`8901ec60`「Cherry Pick #5500 (#5539)」多方块可扩展结构图案构建器（6 文件，新增 `PatternBuilderUtils`）、`223ccf7a`「Fix XEI's to display custom recipe logic again (#5541)」只改 `api/recipe/GTRecipeType.java`（与本模组钉的 `api/recipe/GTRecipe` 是两个类）、`2d44bb7a`「Wireless Chargers. (#5501)」无线充电器机器＋13 档电压方块（49 文件，Java 侧只碰 `GTMachines`/`LangHandler`/`MetaTileEntityLoader`）、`9e79187c`「Fix Setting Programmed circuits in empty machine」只改 `common/mui/GTMuiWidgets.java`、`ce6d17f9`「Cherry Pick #5537 #5531 (#5538)」流体/工具提示/格雷自己的 EMI 与 JEI mixin（23 文件）、`d73adfb4`「Moved curios tags into datagen (#5542)」标签搬家（6 文件）。与官方逐提交文件清单逐条比对，**本模组 19 个 GTM 钉点类一个都没被碰过**（上一轮 r51 唯一被动过的 `config/ConfigHolder.java` 本轮不在清单里），改动涉及的 30 个 Java 类在本模组源码里按类名整词 grep 全部零命中。从格雷官方 Maven 取到 build 115 真 jar（16,915,183 字节，SHA-256 `647c53c83faead28470cbb299472aea604254c20bcc5fb3cda1612e8d31b39a6`，与目录 .sha256 一字对上，jar 内自报 `8.0.0-SNAPSHOT+d73adfb`，其 toml 仍要求 `jei>=19.25.1.328`），GTM 19 个钉点类逐条 `javap` 与 build 109 存档**逐行 diff 为空、零漂移**；内嵌 ModularUI 与 build 109 **逐字节相同**（1,798,556 字节、SHA-256 `57bd7acc…8a3b29`，自 build 101 起连续 6 版）；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载在 build 115 仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，崩溃链原样存在，五项修复一个都不能少。源码 24 个格雷/MUI 类名串在 build 115 逐个验存在性（21 命中，唯三 MISS 仍是既有有意反证：旧包名候选、包名前缀常量、查无此类的 `WidgetNode`）；老包装类 `ProgrammedCircuitJeiCategory$GTProgrammedCircuitWrapper` 依旧查无此类，代码本就走 catch 退回 `new Object()`。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 115（正文逐行未变），新增 `modularui-nested-in-gtceu-d73adfb.javap.txt`（顺手更正旧档「`Menu` 声明 `getMenu()`」的笔误——该成员在 `AbstractMenuButton` 上，本模组对 `Menu` 只做类型判据与排版链，行为零差异） | 装了 d73adfb 的玩家换上 r52 即可；本轮只更新快照核对凭据，运行逻辑与 r51 一字不差 |
| r53 | **把 `+d73adfb` 兼容第一次打成可用的 jar，并修好 README 的两处排版伤；五项修复的运行逻辑与 r51 / r52 一字未动**：上一轮 r52 只更新了核对凭据与说明文字、**没有打出包**（`build/libs/` 里当时只到 r51），所以装了 `+d73adfb` 的玩家需要的是 r53。本轮改动全在文档与打包：① 版本历程表 r52 那行的单元格结尾误接了正文段落「这几段经验一句话总结：**Mixin 的错要分成三种……**」的开头，两者糊成同一行——已按原文拆回；② 正文 r46 段落上面残留一行只有「r46 只做一件事」的残句——已删。核对凭据沿用 r52 存档（`gtceu-8.0.0-snapshot.javap.txt` 头部为 Maven build 115、`modularui-nested-in-gtceu-d73adfb.javap.txt` 记内嵌 ModularUI 1,798,556 字节与 SHA-256 `57bd7acc…8a3b29`），本轮未重新取格雷 jar、未重跑 `javap`；源码侧只把主类注释头里的 r 号从 r52 就地改成 r53（同一行内改字、行数不变，注释不进字节码，所以这颗 jar 与当前源码完全一致，编译后 type-check 也再过了一遍）。`mod_version` 由 `1.0.0-r52` 升到 `1.0.0-r53`，构建全绿，产出的 r53 jar 文件名由构建按版本号统一盖章（与〈安装〉一节当时写的成品名一致） | 装了 `+d73adfb` 的玩家换上 r53 即可（这就是第一颗带 d73adfb 兼容凭据的 jar）；行为与 r51 一字不差 |
| r55 | **适配格雷最新快照 `+36a6b38`（Maven build 124），五项修复与所有能力一字未动**：d73adfb→36a6b38 共 **10 个提交、去重 22 个文件**——两份 lang 翻译（#5511/#5536）、堆叠标签过滤器防「量子纠缠」（#5486，9 文件：`api/cover/filter/` 七类 + `ItemFilterCover` + `ItemMagnetBehavior`）、旋转炉贴图两处（#5543/#5553）、GT 矿石幸运掉落可选配置（#5552：`ToolHelper`/`ToolEventHandlers`/`ConfigHolder`/`MixinHelpers`，`ConfigHolder.GameplayConfigs` **纯新增**布尔字段 `enableOreFortune=false`，无删改；本模组反射只读 `compat.hideOreProcessingDiagrams` 与 `machines.doBedrockOres` 两键，与此零交集）、Spooler/Welder/HSS-E 配方补漏（#5556）、`isStackDataItem` 误判（#5555）、维护仓 UI 文本（#5565）、AE2 染色喷壶色序（#5566）。与官方逐提交 `.patch` 文件头逐条比对，19 个 GTM 钉点类里唯一被动的是 `ConfigHolder.java`（即上述纯新增），其余改动类在本模组源码里按类名整词 grep 全部零命中。官方真 jar 16,919,208 字节，SHA-256 `057f8e97…031a1011`，与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+36a6b38`，其 toml 仍要求 `jei>=19.25.1.328`。GTM 19 个钉点类逐条 `javap` 与 build 115 存档**逐行 diff 为空、零漂移**；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，崩溃链原样存在，五项修复一个都不能少。★ 本轮唯一真正的变化：**内嵌 ModularUI 自 build 101 起连续 6 版逐字节相同后首次换件**（格雷依赖声明未动，MUI 上游重发同版本号浮动快照；1,798,556→1,798,708 字节、SHA-256 `57bd7acc…`→`2774f7c7…`）。新旧内嵌件 899 条目逐项 diff：class 计数 757 不变，内容有变仅 7 个类（`ModularUIConfig` 两件套、`TextureRegistry`、`BaseSchemaRenderer` 及其三内部类），**无一在 15 个 MUI 钉点上**；15 个钉点类两版 `javap -p` 逐行一致、三个 Mixin 锚点按精确描述符全命中；`BaseSchemaRenderer.draw` 仍恰好一处调被挂钩的 `Viewport.calculateOpenGLViewportFromRectangle(IIII)V`，本模组挂被调方法入口、偏移量运行时实测，不受影响。源码 24 个格雷/MUI 类名串在 build 124 逐个验存在性（21 命中，唯三 MISS 仍是既有有意反证）；老包装类 `ProgrammedCircuitJeiCategory$GTProgrammedCircuitWrapper` 依旧查无此类。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 124（正文逐行未变），新增 `modularui-nested-in-gtceu-36a6b38.javap.txt`。`mod_version` 由 `1.0.0-r53` 升到 `1.0.0-r55`，构建全绿，产出 r55 成品 jar | 装了 `+36a6b38` 的玩家换上 r55 即可；行为与 r51 一字不差 |
| r57 | **适配格雷最新快照 `+c72e0cf`（Maven build 126），五项修复与所有能力一字未动**：36a6b38→c72e0cf 共 **5 个提交、去重 377 个文件**——AOE 配置 UI 层数显示（#5559，1 文件）、**材料注册延迟机制重构**（#5414，154 文件：格雷把 `GTRegistries` 自带的 TO_REGISTER 缓冲表与 register/actuallyRegister/onUnfreeze/onFreeze/init(IEventBus) 一整套内部注册管线删掉，改为空体 init()）、模块化护甲大改（#5516，236 文件：另给 `GTRegistries` 纯新增 `ITEM_MODULES` 注册表字段）、消音器/维护仓/蒸汽排气阀报错显示（13 文件）、机械臂修复（#5581，3 文件）。★ 本轮 GTM 侧出现自 r39 建立真值以来的**第一次签名漂移**：钉点类 `GTRegistries` 如上被删改。逐条核对：本模组对该类的唯一用法是反射读 `public static final RECIPE_CATEGORIES`（GtRegistrationBackfill 内两处），该字段两版签名逐字节一致（`Registry<GTRecipeCategory>`）；注册填充在新机制的注册事件阶段完成、远早于 JEI 插件加载，读到的一直是填好的注册表，行为零影响；被删的六项全是格雷内部管线、本模组零引用（全源码 grep 复核），新增 ITEM_MODULES 不引用。另一被碰钉点 `GTBedrockFluidInfoCategory` 只是构造器体内 `GTMaterials.Oil` 取法一行，javap -p 输出与存档逐行一致。其余 17 个 GTM 钉点类与 build 124 存档逐行 diff 为空；官方真 jar 17,158,893 字节，SHA-256 `4027c15b8f681fa19134d1528c33a83a2be4a1ca43afd18de98346689fd317a6`，与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+c72e0cf`，其 toml 仍要求 `jei>=19.25.1.328`。`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载在 build 126 仍从 offset 0 裸调 `GTJEIPlugin.getRuntime()`，崩溃链原样存在，五项修复一个都不能少。内嵌 ModularUI 与 build 124 逐字节相同（1,798,708 字节、SHA-256 `2774f7c7…b2606d`），15 个 MUI 钉点类本轮仍独立重跑 `javap` 全命中、`WidgetNode` 反证依旧成立。266 个改动 Java 类在本模组源码按类名整词 grep 仅 5 命中：上述两个钉点用法与三个只出现在注释里的名字；源码 24 个格雷/MUI 类名串在 build 126 逐个验存在性（21 命中，唯三 MISS 仍是既有有意反证）；老包装类 `ProgrammedCircuitJeiCategory$GTProgrammedCircuitWrapper` 依旧查无此类。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 126、正文 `GTRegistries` 块按真 jar 重建（本档正文自 r39 建档以来第一次改动），新增 `modularui-nested-in-gtceu-c72e0cf.javap.txt`。`mod_version` 由 `1.0.0-r55` 升到 `1.0.0-r57`（中间 **r56 为空号**——构建时号段自增跳空，与历轮 r44 / r48 / r54 同类，属正常），构建全绿，产出 `build/libs/…-r57.jar`（r57 成品） | 装了 `+c72e0cf` 的玩家换上 r57 即可；行为与 r51 一字不差 |
| r58 | **修复④「JEI 里多方块 3D 结构图偏左上角」默认改关，其余一字未动**：格雷官方已在 `c72e0cf` 之后的最新快照里自己修好了这个偏左上问题（用户实测确认），r58 把 `fixes.enableMultiblockEmbedOffset` 的默认值由 `true` 改为 `false`——新版格雷上开着这份校正等于位移补两次，图会反过来偏右下。校正本体两条 Mixin 一条没删：闸门只设在 `MultiblockEmbedOffset.x()/y()` 出口（开关关着时偏移恒为 0、等效透传），**捕获端 Mixin 不受开关影响照常挂**——它的 `inside` 状态同时是修复⑤ `MenuKeepOnScreen` 的第二道闸（r31 起），跟着关会漏掉⑤的保护。老快照（`d73adfb` / build 115 及更早；r59 取证后更正）图仍偏左上角的玩家把该项改回 `true` 即完全恢复旧行为。配置文件注释、`fixesSummary`、`/gtmfix status`、进世界聊天与自检结论五处同步改写，并点名「老配置会回填旧值 true、换 jar 不会自动改」这个升级坑。本轮未重新取格雷 jar、未重跑 `javap`（只关开关、不碰挂钩，凭据沿用 r57 的 build 126），真值档一字未动。`mod_version` 由 `1.0.0-r57` 升到 `1.0.0-r58`，构建全绿 | 装了官方已修复的格雷新版：换上 r58 并保持默认（老配置里那行 `true` 记得手动改回 `false`）；还在更老快照（`d73adfb` / build 115 及更早）：换上 r58 后把 `enableMultiblockEmbedOffset` 改 `true`，其余照旧 |
| r59 | **适配格雷最新快照 `+a373c6e`（Maven build 133）并补齐 r58 留的取证空白；五项修复与所有能力一字未动**：c72e0cf→a373c6e 共 **8 个提交、去重 57 个文件**（28 个是文档与生成的资源）——`8602baa` ME 图案缓冲（#5568）、`ea3efe1` `MaterialRegistryEntry.value` 索引（#5583）、`41fad16` KubeJS 不提前解析 holder（#5584）、`649e513` datagen 与 hazard 触发器（#5586）、`9f3d469` KubeJS `setData`（#5588）、`86a5717` 中央监视器崩溃（#5592）、`ee4a1d2` 1.21 文档（#5458），以及 `a373c6e`「Fix JEI only startup crashing (#5598)」。★ 最后一提交**动的正是本模组钉住的 `CategoryIcon.java`**：外层类新增 `Either<ResourceLocation,ItemStack> texture` 字段，两个构造器不再立刻调 `Emi/JeiCallWrapper.getRenderable`，改成第一次 `get()` 时才解析并缓存进 `wrappedValue`——直白说，官方绕开了修复①拦的那条「注册分类时建图标必 NPE」的主触发路径。但**崩溃链本体一字未变**：`CategoryIcon$JeiCallWrapper` 两条 `getRenderable` 重载的 `javap -p` 与存档逐行一致，`javap -c` 里 offset 0 仍是裸 `invokestatic GTJEIPlugin.getRuntime()`、无判空，修复①的 `@Inject(HEAD, cancellable)` 照挂照中；官方延迟化后我们塞的占位图标会被它原样缓存、就绪后自愈，与 r17 起的接管链兼容。其余 18 个 GTM 钉点类与 build 126 存档**逐行 diff 为空**；内嵌 ModularUI 与 build 124/126 **逐字节相同**（1,798,708 字节、757 个 class、SHA-256 `2774f7c7…b2606d`），15 个 MUI 钉点类独立重跑 `javap` 全命中、`WidgetNode` 反证成立。8 个提交的 Java 改动类在本模组源码按类名整词 grep 只命中 `CategoryIcon` 与 `GTMaterials`（后者仅注释）。官方真 jar 17,162,026 字节，SHA-256 `36d6157a…cdebc11f`，与 Maven 目录 `.sha256` 一字对上，jar 内自报 `8.0.0-SNAPSHOT+a373c6e`，toml 仍要求 `jei>=19.25.1.328`。**取证补白**：另行取回 build 115 真 jar，对比两版内嵌件的 `BaseSchemaRenderer.draw` 字节码——build 115 按 `GuiContext.transformX/transformY` 平移算视口左上角，build 124 起改为把矩形两角过 `getLastGraphicsPose()` 的矩阵变换再取 min/ceil，JEI 内嵌页的位姿被计入；**官方修复④的门槛就此钉死为 `36a6b38`（build 124）**，`c72e0cf`、`a373c6e` 同件延续，故 r58 的默认关继续成立，且玩家文案里「老快照」的边界更正为 `d73adfb`（build 115）及更早。真值：`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 133、`CategoryIcon` 一块按真 jar 重建（新增 `texture` 字段一行，其余 18 块逐行未变），新增 `modularui-nested-in-gtceu-a373c6e.javap.txt`。`mod_version` 由 `1.0.0-r58` 升到 `1.0.0-r59`；**但 r59 这一轮在出包前被平台积分中断，r59 的 jar 从未产出**——这套 build 133 凭据随下一行 r61 第一次打成成品交付（先例同 r52 核对、r53 交付） | （r59 是核对轮、没有成品包；玩家实际要装的 r59 内容就是下面的 r61） |
| r61 | **第一颗带 `+a373c6e`（build 133）核对凭据的成品包：本轮不碰任何运行逻辑、挂钩与真值存档**——r59 轮把核对与文档全做完了，只差出包那一刻被平台积分中断；本轮把 r59 的成果真正打成 jar 交付，并按 r52→r53 的先例把全部文档里「最新版 / jar 文件名」字样与版本历程按实对齐（r59 核对、r61 交付）。平台按轮次续号，`mod_version` 由 `1.0.0-r59` 升到 `1.0.0-r61`（**r60 是空号**——那一轮同样没出包，与历轮 r44 / r48 / r54 / r56 同类，属正常）；构建全绿，产出 `build/libs/…-r61.jar`（r61 成品），平台试启动（专用服务端）通过——日志里几条 `@Mixin target … was not found` 告警是客户端专用模组在无 GTM/JEI 客户端类的服务端环境下的预期噪音，历轮文档早已说明，不是本轮新问题 | 文档里看到 r59 没等到包的：直接装 r61，它就是你要的 r59；其余玩家不分格雷快照档位一律换 r61（`d73adfb` 及更早且图仍偏左上的，把 `enableMultiblockEmbedOffset` 改 `true`），并删掉旧的只留一份——r59 从未出包，不可能装到那个号 |
| r62 | **适配格雷最新快照 `+543bc4e`（Maven build 139）并修复部分物品配方无法查看**：重新取官方 build 139 真 jar（17,178,917 字节，SHA-256 `78f214aadcac0a9d7b21fa0289fe48750d860e89f4e16b3aedfad5c73cea8191`），逐条核对 `MACHINES → MachineDefinition.getRecipeTypes() → GTRecipeType.getCategories() → GTRecipeJEICategory.machineType()` 的真实链路。543bc4e 前后的配方类型经历过延迟解析与无序集合阶段，部分机器物品的 JEI 催化剂会漏登或错配；r62 在 `GTJEIPlugin#registerRecipeCatalysts` 的 HEAD 接管中逐机器、逐类型、逐分类重放，并补回大型化学反应器与程序电路两个固定入口；缺目标时逐项跳过并写入现场报告，不截断后续机器。目标方法名和链条在此前快照不存在时会自然降级，兼容 543bc4e 及前面出现同类问题的快照；新增真值存档 `tools/ground-truth/gtceu-8.0.0-snapshot-543bc4e.javap.txt` |
| r63 | **修正带研究数据的装配线配方槽位偏移**：格雷 `GTRecipeUIModifiers.RESEARCH_INFO` 原本把研究数据行直接挂到 `GTRecipeViewerWidget` 根部，带数据条件的装配线配方会把数据槽挪到页面左侧；本轮通过独立兼容字节码插件，只匹配 `GTRecipeViewerWidget.child(IWidget)` 这一处旧调用，将研究数据行放入 `textComponents` 正文流布局。普通输入、流体、输出、多方块预览与不带研究数据的配方不受影响；格雷已经修好的快照会自动跳过 |
| r65 | **修正 r63 研究数据行重定向的返回类型**：补回原调用需要的 `IParentWidget` 类型，避免 LV 以上太阳能板等带研究数据的配方页面因类型校验失败而不显示；其余配方查看、启动崩溃、分类补注册等修复保持不变 |
| r68 | **适配格雷最新快照 `+d5bafc8`（Maven build 140）并修复配方子分类页面显示注册键名**：取官方 build 140 真 jar（17,263,175 字节，SHA-256 `522e9a35ac6695e9a551a6bc6dcdec9abb910f671ccd46adcdddb0af2aec82a2`，jar 内自报 `8.0.0-SNAPSHOT+d5bafc8`；内嵌 ModularUI 与 build 124/126/133/139 逐字节相同）逐条 `javap` 复核七条 mixin 挂钩、GTM 钉点、特殊分类构造器、固定催化剂链与重定向锚点——全部命中、崩溃链原样存在，五项修复一个都不能少。543bc4e→d5bafc8 共 39 个提交 166 个文件，其中 `bd12057`（#5604）把配方页布局整体重做：装配线改用官方自己的 `GTRecipeTypeUIs.ASSLINE` 自定义布局、研究数据槽由格雷摆进正文，`ResearchCondition.modifyUI()` 改空、`RESEARCH_INFO` 成死代码——r63/r65 的重定向在新快照上命中但永不执行（自动退化），在 543bc4e 及更早仍是槽位偏移正解，两边保留。**本轮唯一新增行为**：随 jar 补 `gtceu` 命名空间 lang，8 个配方子分类（电弧炉回收/研磨机回收/提取机回收/矿物研磨/矿物锻压/矿物浸洗/化学染色/金属成型）的标题键 `recipe_category.gtceu.*` 官方从未生成（`GTRegistrate.recipeCategory` 带 lang 的重载转调时丢 lang，官方笔误），页面与提示只能显示原始键名——补 en_us（格雷源码原措辞）/zh_cn（按官方 zh_tw 译名简化）/ja_jp/ru_ru/uk_ua（沿用格雷旧键既有译文）五份；de_de/pt_br/zh_tw 格雷自己写对、不动。合并机制经 1.21.1 真字节码核对（`ClientLanguage.loadFrom` 对每个命名空间取全资源栈逐文件合并，跨模组 lang 并集不覆盖、与格雷既有键零重叠）。另按官方 issue #216 查实：**MV 及以上太阳能板在 GTM 里根本没有配方（维护者原话 "we do `MV Solar Panel and above` intentionally"）**，JEI「无法查看」不是显示链缺陷，本模组不代打内容补丁。真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-d5bafc8.javap.txt`。`mod_version` 由 `1.0.0-r65` 升到 `1.0.0-r68`，构建全绿 |
| r69 | **适配格雷最新快照 `+809dda7`（Maven build 147）并汉化 JEI 多方块 3D 结构预览界面**：d5bafc8→809dda7 上游 7 个提交、去重 25 个文件（#5662/#5663/#5665/#5671、车床 null 判加回滚、KJS 多方块建造器重载），与 19 个 GTM 钉点类零交集；取官方 build 147 真 jar（17,263,429 字节，SHA-256 `42cfa766…b307f`，与目录 `.sha256` 一字对上，自报 `8.0.0-SNAPSHOT+809dda7`）并另行取回 build 140 真 jar 做基准，19 个 GTM 钉点类＋`GTRecipeViewerWidget`/`GTRecipeUIModifiers` 逐条 `javap` 零漂移，崩溃链原样存在。★ 内嵌 ModularUI 换件（`2774f7c7…` 连续 5 版之后）：1,798,708→1,800,338 字节、758 类（+1）、22 类改动；逐条目 CRC 证明 15 个 MUI 钉点类全部字节未动，`BaseSchemaRenderer.draw` 官方位姿修正路径仍在位（修复④默认关依据继续成立）、被钉 `Viewport` 方法一字未变。★ 新增行为一：预览页三句**字节码写死**的英文悬浮提示（世界预览／镜像翻转／分层按钮，`Component.literal`，语言文件补不动）由第四份 mixin 配置 `gtm_jei_startup_fix_lang.mixins.json`（`defaultRequire=0`）在 `MultiblockPreviewWidget` 的 lambda$new$12/$15/$20（140/147 逐字节一致）现场替换——仅 zh 系语言、原句逐字符相符才换中文，其他情形原样，其他快照静默跳过。★ 新增行为二：同页官方翻译键 `gtceu.terminal.clear_multi`/`clear_preference` 在官方 9 份语言文件全漏发（又一处官方漏发，取证 build 147），随 jar 在 gtceu 命名空间补齐 8 种语言。★ 四份 description 载体与全部文档明写「本模组为 AI 开发」。五项修复运行逻辑一字未动；真值：新增 `tools/ground-truth/gtceu-8.0.0-snapshot-809dda7.javap.txt` 与 `modularui-nested-in-gtceu-809dda7.javap.txt`，`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 147 并顺手把正文 `GTRecipeCategory` 块对齐真 jar（补上 build 139 起 recipeType 延迟化为 Supplier 的历史漂移）。`mod_version` 升到 `1.0.0-r69`，构建全绿 |
| r71 | **修「JEI 升到 19.7x 后一进世界 / 一打开格雷配方页就崩」（新增修复⑥），并适配格雷快照 `+ddc74f1`（Maven build 150）**：JEI 19.7x 把配方页布局重构成网格滚动制，`RecipeGuiLogic#getVisibleRecipeLayoutsWithButtons` 参数从 `(int,int,…)` 变 `(ImmutableSize2i,…)`、老方法体里 `recipeHeight` 局部没了——格雷**内嵌的第 8 号 ModularUI**（截至 build 150 仍是这颗，sha256 `c9d61e6f…`，与 build 147 内嵌件逐字节同一）那条 `modularui.mixins.json:jei.RecipeGuiLogicMixin` 正挂在这个局部上，配置 `defaultRequire=1`＋插件只看「装没装 JEI」不看版本 → 装了 19.7x 必崩（崩溃尾部 `Critical injection failure: … modularui$useCategoryMaxHeightForLayout … Scanned 0 target(s)`）。ModularUI 官方已用 11-25 重发的**第 9 号快照**把它改写成 `@ModifyArg` 挂 `Optional.map`，但格雷配套件没跟上、玩家手换又可能被内嵌件顶掉，故 r71 在运行时接管。**做法**（客户端、幂等、任何异常只记日志）：`FMLClientSetupEvent`（早于目标类被类转换）反射进 mixin 框架已登记的 `modularui.mixins.json`（`Config.allConfigs → MixinConfig`），按「`MixinInfo.getClassBytes()` 不含 `ImmutableSize2i`」认出旧 -8 那条、再用 `MixinService.getResourceAsStream` 读 `RecipeGuiLogic` 原始字节（不经转换管线、不触发崩溃）按新签名确认是 JEI 19.7x——两条同时成立才把该 MixinInfo 从 `mixins` 列表 / `mixinMapping` 各桶 / `mixinClasses*` 名单三处摘掉，并由新增的 `RecipeGuiLogicMaxSizeMixin`（`@ModifyArg` 挂 `Optional.map(Function)`，与官方 -9 逐句对齐、全反射）等价接管布局修正。老 JEI / 已修 MUI 上整体不插手、自动退化，宁可不修不误伤。新开关 `fixes.enableRecipeGuiLogicCompat`（默认开）；自检第⑥条、`/gtmfix status` 与现场报告「[配方页布局兼容]」两行（处置＋实际生效回执）同步显示。**顺带核对 build 150**：19 个 GTM 钉点类对照 build 147 真值 18 块零漂移，唯一变化是 `MultiblockInfoJeiCategory` 一个内部 lambda 从构造期挪进 `setupRecipeIngredients`（不按 lambda 名反射、无影响）；GT 自家三条 JEI mixin 目标在 19.76 全健在；`RecipeSlot` 仍缺两条字段 → 修复③继续必要。真值：新增 `tools/ground-truth/jei-19.76-mui-recipeguilogic-javap.txt`（含 sponge-mixin 0.16.4 摘除手术结构依据），`gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 150、`MultiblockInfoJeiCategory` 块按真 jar 重建。前五项修复运行逻辑一字未动。`mod_version` 本轮开发号 r70、平台按轮次续号以 `1.0.0-r71` 出包（r70 空号未出包，做法同历轮 r52→r53、r59→r61），构建全绿 |
| r72 | **适配格雷快照 `+57bb1ec`（Maven build 152，当前 Maven 最新 `+d49b430`/build 153 结论等同）——纯核对轮，六项修复运行逻辑一字未动**：真 jar 17,264,548 字节、SHA-256 与 Maven `.sha256` 一字对上、自报 `8.0.0-SNAPSHOT+57bb1ec`，16 提交区间逐条 `javap`——19 个 GTM 钉点类 16 块零漂移、3 块变化（Item/FluidRecipeCapability 私有 `getInputContents` 公开化改名 `getInputContentsByGroup`（#5706，我们钉的是 GTRecipe 实例方法与 `mapIngredientToEntryList`/`CAP`，不受影响）、`GTRecipeJEICategory` 四个内部 lambda 被官方改写（配合 `JeiIngredientHandler` 退役，我们从不按 lambda 名反射）），启动崩溃链原样，①②③⑤继续必要；汉化挂钩 lambda 与三句硬编码英文原样；官方 9 份 lang 仍缺我们补的 10 键。★★ **本轮格雷内嵌 ModularUI 换件到官方第 9 号修复快照**（与 maven `3.3.1-20261125.110835-9` 逐字节同一：1,798,981 字节、754 类、SHA-256 `25e456dc…`，`cmp` 实证）——`RecipeGuiLogicMixin` 已被官方重写为挂 `Optional.map` 的修复版（字节含 `ImmutableSize2i`），**修复⑥运行时判据自动落到「官方已修 → 不插手」分支**：新格雷×JEI 19.7x 的进世界崩溃自此由格雷自带件直接修好，老格雷（≤build 150）×新 JEI 接管照旧兜底，两种组合玩家都无需操作、`/gtmfix status` 第⑥条明写当前结论。9 号件 16 个 MUI 钉点块 13 块零漂移、3 块仅主题方法改名（`getWidgetTheme*`→`getWidgetThemeEntry*`，本模组零引用），四个挂钩方法体逐指令零差异，④默认关⑤在位依据继续成立。★ **兼容边界**：格雷官方把 JEI 依赖下界抬到 `19.70.0.469`——`+57bb1ec` 起请配 JEI ≥19.70，别降回 19.5x。真值：新增 `gtceu-8.0.0-snapshot-57bb1ec.javap.txt`＋`modularui-nested-in-gtceu-57bb1ec.javap.txt`，主存档头部重建为 build 152、三块按真 jar 重建。`mod_version` 升到 `1.0.0-r72`，构建全绿 |
| r75 | **适配格雷快照 `+7cc39c9`（Maven build 155；build 154/`+7b16bf3`、153/`+d49b430` 结论等同）——纯核对轮，六项修复运行逻辑与 r72 / r71 一字未动**：真 jar 17,266,945 字节、SHA-256 `08c5e0a9b420df3476e2d71087e9757112493805a3c9f63e7ad89d167fd428db` 与 Maven `.sha256` 一字对上、jar 内自报 `8.0.0-SNAPSHOT+7cc39c9`。本轮把取证再加一层：不只逐条 `javap`，还做**整包中央目录 CRC 表逐条目 diff**（15,068 条目全覆盖）——57bb1ec→7cc39c9 三跳累计只有 4 个条目变化：`neoforge.mods.toml`（仅自报版本串）、`zh_cn.json`（官方简中译文，153 起）、`PartsRecipeHandler`（154/+7b16bf3 带入）、`GTFluidStorageProvider`（155 本体带入）；后两类本模组源码零引用，也不在任何钉点／mixin 目标之列，零条目增删。19 个 GTM 钉点类 `javap -p` 对照 build 152 主真值 **19 块全部零漂移**；附 3 类与内嵌 ModularUI、`jarjar/metadata.json` 的条目 CRC 与 152 完全相同；`CategoryIcon$JeiCallWrapper.getRenderable` 两条重载 offset 0 仍裸调 `getRuntime()`（155 实录）——①②③⑤照旧一个不能少。r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文逐字符原样（类字节未动）。★ **内嵌 ModularUI 未换件**：仍是官方第 9 号修复件（与 maven `3.3.1-20261125.110835-9` 现拉现 `cmp` 零差异、SHA-256 `25e456dc…`、条目 CRC32 与 build 152 同值），修复⑥自动判「官方已修」整体不插手；16 个 MUI 钉点块对照 57bb1ec 存档全部零漂移。格雷对 JEI 的下界仍 `[19.70.0.469,)`。官方语言复核：新 `zh_cn.json` 里我们补的 10 键出现次数仍全为 0、其余 8 份条目未动——随包翻译继续必要且零冲突。真值：新增 `gtceu-8.0.0-snapshot-7cc39c9.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 155、正文 19 块一字未动（零漂移的直接体现）。`mod_version` 升到 `1.0.0-r75`，构建全绿。号序：本轮开发号记 r73、交付号 r75（r73/r74 空号未出包） |
| r76 | **适配格雷快照 `+e1b18a9`（Maven build 157，当前 Maven 最新；build 156/`+639d05f` 结论等同）——纯核对轮，六项修复运行逻辑与 r75 / r72 / r71 一字未动**：真 jar 17,266,480 字节、SHA-256 `0f9ad8c73208728fbc94b547e85dd6d822380da42ce55b6b801eb216393e3214` 与 Maven `.sha256` 一字对上、jar 内自报 `8.0.0-SNAPSHOT+e1b18a9`。整包中央目录 CRC 表逐条目比对（155→156→157 三段全覆盖）：155→156 只有 2 个条目变化（toml 版本串、`JourneymapOptions`——官方 #5756 JourneyMap API 包路径挪移）；156→157 共 30 个条目（16 变＋18 增 14 删），全部落在官方 #5758「卷绕机贴图重做」（spooling→spooler 贴图目录改名、large_spooler 新贴图、14 个模型 json、`GCYMMachines` 成员签名未动、删 3 个遗留 `.rtui` 数据文件——assembly_line / distillation_tower / research_station，本模组装配线兼容钉的是类字节不是数据文件）；本模组全部零引用、类条目零增删。19 个 GTM 钉点类 `javap -p` 对照主真值 **19 块全部零漂移**；附 3 类条目 CRC 与 152/155 完全相同；崩溃链两条重载 offset 0 仍裸调 `getRuntime()`（157 `javap -c` 实录）——①②③⑤照旧一个不能少。r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文逐字符原样（类字节未动）。★ **内嵌 ModularUI 未换件**：仍是官方第 9 号修复件（157 内嵌件与 build 155 cmp 零差异、与 maven `3.3.1-20261125.110835-9` 现拉现 cmp 亦零差异；ModularUI 官方 Maven 至今无比第 9 号更新的重发），修复⑥自动判「官方已修」整体不插手；16 个 MUI 钉点块对照 57bb1ec 存档全部零漂移。格雷对 JEI 的下界仍 `[19.70.0.469,)`。官方语言复核：`zh_cn.json` 条目 CRC 与 155 相同、我们补的 10 键出现次数仍全为 0——随包翻译继续必要且零冲突。另勘正：r75 头部 `RecipeGuiLogicMixin` 的 `ImmutableSize2i` 计数「6 处」系口径笔误，原始字节计数为 **7 处**（与 build 152 存档一致，类字节三版未动）。真值：新增 `gtceu-8.0.0-snapshot-e1b18a9.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 157、正文 19 块一字未动。`mod_version` 升到 `1.0.0-r76`，构建全绿。号序：本轮开发号＝交付号 r76，无空号 |
| r77 | **适配格雷快照 `+ba5d374`（Maven build 164，当前 Maven 最新；build 158~163 逐跳核过、结论全等同）——纯核对轮，六项修复运行逻辑与 r76 / r75 / r72 / r71 一字未动**：真 jar 17,277,726 字节、SHA-256 `113cddaf91aa705f55a49b984bcbd27391833eb4353260530d6546ab2aaad09d` 与 Maven `.sha256` 一字对上、jar 内自报 `8.0.0-SNAPSHOT+ba5d374`；对照基准 build 157 真 jar 重新取回（SHA 与 r76 存档逐字符相同）。整包中央目录 CRC 表逐条目比对（157→164 逐级七跳＋累计，15,072/15,083 条目全覆盖）：累计 74 变＋23 增 12 删——官方 16 个提交（GitHub compare 实录）：#5250 动态数据注入清理（158 跳：`data/dynamic` 三 handler＋四把工具 mineable 标签＋删 4 个匿名包装类）、#5713 注册期内容修改重构（161 跳：`ContentModificationEvent` 家族替换 `ModifyMachineEvent`、KJS modification 新包）、#5751/#5763 腐败链、#5748/#5755 维度标记与小地图枯竭开关、#5738 HPCA、#5744 俄译、#5776/#5778 回合与 ZPM 管道、#5688 药水酿造（163 跳：删 `ExDataComponent{,Fluid}Ingredient`）、#5786 TagPrefix 默认 ID 样式回补（164 跳：只改 `TagPrefixBuilderJS`）。**被触碰 99 类对本模组接触面整词普查仅 3 处无害命中**（钉点 `ItemRecipeCapability`——158 重排字节、成员签名逐行一致、反射链方法体仅常量池索引位移；注释提及的 `GTRecipeType`——`getCategories()` 在位；javadoc 对照的 `GTEmiRecipe`），其余 96 类与全部被删类零引用；逐跳钉点 CRC 矩阵证明 **158 是整段唯一触碰钉点面的一跳**，其后各跳再未碰任何钉点。19 个 GTM 钉点类 `javap -p` 对照主真值 **19 块全部零漂移**；崩溃链两条重载 offset 0 仍裸调 `getRuntime()`（164 `javap -c` 实录）——①②③⑤照旧一个不能少；r69 汉化挂钩 `lambda$new$12/$15/$20` 与三句硬编码英文原样（类 CRC 与 157 同值）。★ **内嵌 ModularUI 未换件**：仍是官方第 9 号修复件（164 内嵌件与 build 157 逐字节 `cmp` 零差异；ModularUI 官方 Maven 至今无比第 9 号更新的重发），修复⑥自动判「官方已修」整体不插手；16 个 MUI 钉点块由内嵌件逐字节同一直接得证零漂移。格雷对 JEI 的下界仍 `[19.70.0.469,)`。官方语言复核：`zh_cn.json` 条目 CRC 与 157 相同（本轮只动俄语）、我们补的 10 键出现次数仍全为 0——随包翻译继续必要且零冲突。另查实 `gtceu.mixins.json` 仅 1 字节尾逗号变化（mixin 集合未动）。真值：新增 `gtceu-8.0.0-snapshot-ba5d374.javap.txt`；主存档 `gtceu-8.0.0-snapshot.javap.txt` 头部重建为 build 164、正文 19 块一字未动（零漂移的直接体现）。`mod_version` 升到 `1.0.0-r77`，构建全绿。号序：本轮开发号＝交付号 r77，无空号 |
| r78 | **口径修正＋随包翻译核验轮（六项修复运行逻辑与 r77 / r76 / r72 / r71 一字未动）**：用户一线实测「不装补丁、最新格雷也能正常进游戏、配方正常查看，唯一剩的问题是子分类标题显示注册键名」——本轮逐条钉成真字节码：① build 164 `CategoryIcon` 构造器只存 `Either`、建图推迟到 `get()` 第一次取用（官方 #5598/build 133 起），启动崩溃的触发链已被官方拆掉，修复①改口径为「兜底保险」；② build 152 起内嵌 ModularUI 第 9 号件把 `RecipeSlotAccessor`（连同 `RecipeLayoutAccessor`/`RecipeLayoutBuilderAccessor`/`IngredientListOverlayAccessor`）整个退役、jei 包只剩 3 条——「一开配方页就崩」在新格雷×新 JEI 不装也不发生，修复③自动空转、老组合仍是正解；③ 164 原生 `registerCategories/registerRecipes/registerRecipeCatalysts` 流程完整、与我们的重放逐条同构，接管保留兜老快照；④ 名字问题官方仍未修——`GTRegistrate.recipeCategory` 两个带 lang 重载 164 实录继续丢 lang，官方 9 份语言文件 `recipe_category.*` 仅 de/pt/zh_tw 有（8 键）、terminal 两键全 0，随包补齐仍是唯一修复；跨 jar 合并机制在 NeoForge 21.1.244 `ClientLanguage.loadFrom` 反编译源码复核（遍历全部命名空间、`getResourceStack` 同路径逐份合并）；⑤ **新增 `FixHealth` 第七条自检「随包翻译核验」**：拿当前语言成品翻译表逐键回查（8＋2＋3 键、哨兵键防误报），全在位时进世界聊天与 `/gtmfix status` 打 ✅ 回执、缺键 ⚠ 报警列名。README／对照表／四份描述载体口径按「≤build 132/150＝不装必崩；≥build 152×JEI≥19.70＝不装不崩但名字露键」分段改写。真值：新增 `tools/ground-truth/r78-upstream-fixes-and-lang-merge-javap.txt`。`mod_version` 升到 `1.0.0-r78`，构建全绿。号序：本轮开发号＝交付号 r78，无空号 |

这几段经验一句话总结：**Mixin 的错要分成三种——「方法没匹配上」（可以 `require = 0` 降级成「这项不补」）、「类转换时解析不到类名」（整个模组加载失败，`require = 0` 毫无用处），以及 r12 学到的最阴险的一种：「挂钩钉对了，但目标方法体半路抛异常，TAIL 永远执行不到」——JEI 把插件异常吞掉记日志，表面上什么都不发生。要接管一个不可靠的方法，就得站在它进门口（HEAD）取消原方法自己重放，而不是等它走到出口（TAIL）。**

## 验证：看日志里这几行

启动后在日志里搜 `[gtm_jei_startup_fix]`，r13 起最要紧的几行（同样都会实时写进游戏根目录的 `gtm_jei_fix_report.txt`）：

```
[gtm_jei_startup_fix] 已加载（r29）：修启动崩溃 + 补格雷配方分类 + 现场报告。……
[gtm_jei_startup_fix] 挂钩命中（HEAD 接管）：GTM#registerCategories
[gtm_jei_startup_fix] 特殊分类「矿石处理流程图页」注册失败（跳过它，其余不受影响）：<真实异常>   ← 若某一步坏，异常原样贴出
[gtm_jei_startup_fix] 格雷配方分类页接管完成：新增 N 个（已存在跳过 0 个，失败 0 个）；配方由本模组按 GTM 的注册表代交。
[gtm_jei_startup_fix] [接管配方] 机器分类交给 JEI：N 个成功（其中空配方页 E 个）、失败 F、无页面跳过 S；特殊分类代交 K 个。
[gtm_jei_startup_fix] 诊断：JEI 现有配方分类 T 个，其中 gtceu 的 M 个（例：gtceu:macerator ……）；…… 接管情况：……
[兼容补丁] 已为 ModularUI 向 RecipeSlot 补回 2 个被新版 JEI 移除的字段（allIngredients/displayIngredients），配方页不再因此崩溃（JEI ……，ModularUI ……）   ← r17：第一次点开任意配方页时才出现这行
[多方块预览] 已生效：把 JEI 页面的屏幕原点 (112, 41) 补进了 3D 结构图的 OpenGL 视口，这张图不再偏左上角。   ← r24：第一次打开多方块结构页时出现；r58 起修复④默认关，这行只在你把 enableMultiblockEmbedOffset 开回 true（`d73adfb` 及更早的老快照）时才会出现
[弹出菜单不出屏] 挂钩已落地：找到 ModularUI 的菜单部件（先把那一行按钮的滚动位移减掉，再按按钮在屏幕上真正的位置摆；放不进可视区就完全不动）。   ← 第一次排版任何界面时出现
[弹出菜单不出屏] 第 1 次调整：菜单按它那一行的按钮重新摆放（分支：随滚动贴回那一行；现场 y=324 → 目标 y=138，位移 -186；按钮内容空间 306..324，滚动补偿 186，按钮真实位置 120..138，菜单 18x40，可视区 y=4..236（总高 240））   ← 每调整一次记一行，最多 8 条
[弹出菜单不出屏] 这不是「窗口自己那一屏」的界面（可视区 0,0 426x240，窗口 640x360，类型判据 EMBED（isScreen=false））——坐标与窗口不同源，r31 一律不动这个菜单。   ← 只在闸真的卡错时才需要看这条；正常不会连着出现
[校正自检（r36 一次性体检）] ✅修复①·启动崩溃：硬挂钩（require=1）：游戏能进就说明已落地｜✅修复②…｜…修复④：注入目标都在，只是本次还没打开过格雷的多方块结构页（打开一次即生效）｜…   ← r36：五项逐条结论，一次写全；进报告与两份日志
[校正自检] …｜✅随包翻译核验：当前语言 zh_cn：13 个补齐翻译键全部在位（配方子分类标题不再露出注册键名）   ← r78 新增；进世界聊天栏也打同样一句 ✅ 回执
⚠ 界面校正本次可能未生效（修复⑤·弹出菜单不出屏：玩家已显示过 ModularUI 界面、挂钩却没跑过一次——这条大概率没落地）。多半是格雷 / ModularUI / JEI 更新导致的，其余修复不受影响；请把 gtm_jei_logs/…（或 /gtmfix report 指路的文件）发给作者，一眼能定位。   ← r36：只在可疑时才出现这一行（聊天栏同样只在这种时候多一行）
上次退出情况：⚠ 上次的日志（startup-20260925-…log）没有「进程退出」收尾行——上次没走到收尾就停了（崩溃后被直接收走、被强杀、死机，或上次游戏还开着没关都算这一类）。   ← r36：反查结论；上次正常时是一行中性话
本模组版本：1.0.0-r61（和 jar 文件名一致；现场报告与 /gtmfix status 里也会各出现一次；文档里说的 r59 核对内容就是这颗 r61 装出来的）   ← r36：逐行日志头部新增
⚠ mods 文件夹里有 2 份本模组的 jar（当前这份与更早的一份）：同一个模组的多份副本会同时打补丁、行为不可预测——请只保留最新那一份，其余删掉。   ← r36：只在真装了多份时才出现
[配置防呆] [logs] startupLogKeep（启动日志保留份数）：这一项看不懂——写的是 "abc"（这里只能填 -1 ~ 10000 的整数），本次按默认 20 走（文件里这行会被游戏自动改回默认值）   ← r38：只在真有项没被原样采用时才出现（超范围/小数/拼错/整份读挂各有专句）
```


看什么：

- **`M` 应该远大于 0**：打开 JEI 按 R 搜「研磨」「装配」之类，应能看到格雷分类页与配方。
- **每一条「失败」都会带真实异常原文**——这一步坏在哪、什么异常，报告里一行一个，发回来即可逐条修。
- 如果 HEAD 挂钩仍没命中（GTM 又改了方法名），`[挂钩未命中]` 行后面会有一行真实的 GTM 方法签名清单（形如 `GTJEIPlugin = [registerCategories(...):void | ...]`），把它发回来就能一次改对。
- 如果装了 EMI，配方改由本模组代交，会另打一行 `[接管配方] 装了 EMI：……`。
- **r17**：如果一点开配方页就崩，看本次启动日志（`gtm_jei_logs/`）里有没有那行 `[兼容补丁]`——没有这行说明崩溃发生在补丁字段之外的新地方，把崩溃报告原样发回来。
- **r24**：开了 JEI 的格雷多方块结构页之后，报告里应当出现 `[多方块预览] 已生效：…… 屏幕原点 (x, y) ……`。那对括号里的数字就是「补丁认为的页面原点」——如果图还偏，把这两个数字连同截图一起发回来，一眼能判断是取值错了还是另有第二处位移。完全没有这行 = 两条 MUI mixin 没落地（ModularUI 版本结构与核对的 3.3.1 不同），进世界时聊天栏那行「多方块预览校正：……」会说明是哪一种。**注意 r58 起这项默认关**：默认状态（格雷 `36a6b38` 及更新的版本）下这行本来就不该出现，图正不正看官方修复；更老的快照（`d73adfb` / build 115 及更早）要图不再偏左上角，先把 `enableMultiblockEmbedOffset` 改回 `true` 再按上面这段核对。
- **r28 引入、r31 第二次重写**：打开一次控制器「缺失的方块」界面（或任意带弹出菜单的格雷界面），报告里应先出现 `[弹出菜单不出屏] 挂钩已落地`；某行菜单被挪动时，每调整一次多一行 `[弹出菜单不出屏] 第 N 次调整：…`。**这一行里有全套现场数字**：`分支`（"原样放得下 / 贴回按钮那一行 / 随滚动贴回那一行 / 翻到按钮上方 / 翻到按钮下方 / 两个候选位都放不下,不动 / 竖向朝向认不出,不动"）、`现场 y → 目标 y`、`按钮内容空间 起..止`、`滚动补偿`、`按钮真实位置 起..止`、`菜单 宽x高`、`可视区 起..止`。看这四件事就够定位：
  - **`滚动补偿` 有没有值**：这是 r31 新加的那一个量。列表滚下去以后它应该是个正的像素数；如果**永远是 0 而 `按钮内容空间` 明显在 `可视区` 外面**，说明这个 MUI 版本的滚动不走 `getScrollX/getScrollY` 这条路（那时我们只会「不动」，不会摆错）。
  - **`按钮真实位置` 对不对**：它应该正好是你鼠标停留那一行**在屏幕上**的纵向范围。对不上＝父链上还有别的平移没算进来。
  - **`分支` 是不是"翻到按钮上方"**：往下开不出来的行应该翻面；显示"不动"的几条属于上面「宁可不摆」那七种情况，聊天栏摘要里有对应的计数。
  - **`目标 y` 与按钮的关系**：往上开时 `目标 y + 菜单高` 应该等于按钮顶边（±格雷自己设的 offset）。
  进世界时聊天栏那行「弹出菜单校正：……」会报总次数与分类计数（挪动过几次 / 其中几次是靠滚动补偿 / 原位没动几次 / 完全没动几次——里面还单列「不是窗口本身那张屏（JEI 内嵌虚拟屏）」几条），写着「未落地」就是 ModularUI 的结构与本模组核对过的 3.3.1 不同，其余修复照旧生效。

## 已知边界

- **r17 字段补丁是「止血」不是「根治」**：补回去的两个字段成了只写不读的摆设——新版 JEI 画配方页改读自己的 `RecipeSlotIngredients`，配方页的打开/显示/翻页全部正常（初始内容走 JEI 公开 API，不受影响），受影响的只有「同一页内配料列表被 ModularUI 动态改写」这类刷新（如槽位上的循环角标）。真正的根治要等 ModularUI 适配新版 JEI：给 [ModularUI-Modern](https://github.com/brachy84/ModularUI-Modern) 报 issue，附上 `InvalidAccessorException: allIngredients ... RecipeSlot` 这段崩溃原文即可。
- 兜底分类页有**标题 + 图标 + 带槽位底的输入输出网格 + 动画箭头 + 耗时/EU·t 一行**；没有多方块机器动画、没有配方转移跳转（点输出跳到下一页）。
- 它显示的槽位内容来自 GTM 的配方能力链（与 GTM 自己的 EMI 桥接同一条数据链），取不到就少摆几格；页面仍然可搜、可点。
- **r24 的位置校正只补 GL 视口这一处**：ModularUI 在 JEI 里的整套部件坐标仍是「页内相对」，所以槽位悬停、提示、按钮点击维持原状（本来就是好的）；结构图内部的「按部件自身位置」那一点点拾取误差属于 MUI 自己的算法，没有一并改动。ModularUI 一旦原生适配这个场景（把 `updateGuiArea` 实现掉），本补丁读到的原点会被它自己用上，两条 mixin 的影响自然收敛。
- **r31 改的是「菜单这一帧摆在哪」，不是 ModularUI 的方向逻辑**：`Direction.DOWN` 仍然是 `DOWN`，
  我们只是在排版收尾那一刻按按钮**在屏幕上真正的位置**重摆一次（"往下的行放不下"就变成"往上开"）。
  本模组刻意不去改写 MUI 的方向枚举或 `resizer` 规格——那会同时改变所有界面的手感，风险远大于收益。
  r31 起「宁可不摆」的清单就是上面那七条，其中最要紧的两种：
  ① **同一个面板里有两层菜单时整块不动**（格雷在 JEI 预览页点候选方块会套一层子菜单）；
  ② **JEI 里内嵌的那份虚拟屏一概不动**（MUI 自己标着 `UIType.EMBED`）——它的坐标从 (0,0) 起算、真实位置靠 JEI
  的位姿平移（正是 r24 那件事），而且那份「可视区」是建页那一刻的窗口尺寸，玩家改过窗口大小之后整个过期。
  所以「在 JEI 的多方块预览页里点候选方块的子菜单」这一处仍是原版行为。
  根治方案还是那句：给 ModularUI 提 issue，请它在 `Direction` 里做「哪边空间大往哪边开」，
  并且把 `transformChildren` 的位移一并算进 `relative(...)` 的锚点。
- **这条的证据来源与残留风险**：ModularUI 是格雷 jar 里的 jar-in-jar，本地没有 jar 可 `javap`，
  所以下面这些事实取自**两边源码**（`brachy84/ModularUI-Modern` 分支 `1.21.1`＝`3.3.1-SNAPSHOT`；
  `GregTechCEu/GregTech-Modern` 分支 `1.21`，并且核对过 `PartAbilityError` 等文件在该分支与用户的
  `17e1700` 构建之间字节级一致）：`postFullResize()` 由 `WidgetResizeNode` 声明、`WidgetNode` 不存在、
  `Direction` 的六个定位器写法、`AbstractScrollWidget.transformChildren` 的平移、`ListWidget.layoutWidgets`
  的坐标累加、GTM 那个 166x130 的可滚动列表。仍然没有确证的是：用户机器上那份 jar 里这些类的
  **运行时字节码**与源码完全一致（版本号为 `3.3.1-SNAPSHOT` 的快照理论上可能与分支 HEAD 有差异）。
  因此挂钩依旧整块 `require = 0`，且所有摆放都必须先过「锚点类型 + 界面是不是窗口本身」两道闸；
  任何一环取不到就是**不动**，现场报告与聊天摘要会各留一行说明（不会崩，也不会误改别的界面）。
- **只在客户端生效，服务端不用装**（r40 已把这件事连同打包一起说透，见〈服务端要不要装？——r40 说透〉）：
  五项毛病的目标类全部在 `Dist.isClient()` 闸门之后，专用服务端触发不了、也就无事可做；
  而 r40 起本模组**不再强制服务端装 JEI**（依赖仅客户端侧声明，值须大写 `side="CLIENT"`——
  r40~r43 误写小写导致客户端启动即崩，r45 修正），误装也只记一行「闲置」说明、
  删掉即恢复原样。本模组不注册任何网络通道，两端装没装都不影响玩家进服。

## 万一还报 Mixin 相关错误

- 从 r7 起，补注册的三条尾巴全部「描述符钉死 + `require = 0`」，**结构对不上只会跳过并记日志，不再可能把模组加载搞崩**。
- 仍在硬要求命中的只剩图标拦截那两处（`getRenderable`）——那是让游戏能启动的地基，落空就等于回到 r5 之前的 NPE，宁可显式报错也不要静默无效。
- 真出现这类报错，把完整段落发回来即可；本地也可以先跑 `python3 tools/check_mixin_descriptors.py`，它就是照这个规则做的守卫。
