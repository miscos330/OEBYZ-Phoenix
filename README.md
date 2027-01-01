# 凤凰计划 Project Phoenix — v140.6（EU5 1.4.10）

- 适配 / Built for: Europa Universalis V 1.4.10「Río Salado」（官方 DLC 全开 / official DLC enabled）
- 不兼容旧存档，请新开一局。/ Not compatible with old saves; please start a new game.
- 加载顺序：主模组（最前）→ 全时代编年史 → 国家命运（下面两条路线二选一）→ 地图主题（最多选 1）→ Glorp UI 适配 3845632981（最后）。
  Load order: main mod (first) -> Chronicles -> National Destinies (one of the two routes below) -> one map style at most -> Glorp UI adaptation 3845632981 (last).
- 国家命运路线一：只启用深度整合版 3845632867；不要再启用工坊原版 3668193813、它的单独汉化 3744757513 或兼容桥 3845632818。
  National Destinies, route 1: Deep Integration 3845632867 alone; do not also enable the Workshop original 3668193813, its separate Chinese translation 3744757513 or the bridge 3845632818.
- 国家命运路线二：工坊原版 3668193813 → 汉化 3744757513（可选）→ 兼容桥 3845632818；没有原版时不要启用兼容桥。
  National Destinies, route 2: the Workshop original 3668193813 -> its Chinese translation 3744757513 (optional) -> the bridge 3845632818; do not enable the bridge without the original.
- Glorp UI 适配已经包含 Glorp UI 的界面，不需要工坊原版 Glorp UI（3601047146），也不要与它同时启用。
  The Glorp UI adaptation already contains the Glorp UI interface: it does not need the Workshop original Glorp UI (3601047146) and must not run together with it.
- 下面“全时代编年史中的修正”一节的内容需要全时代编年史（3844848618），只启用主模组不会生效。
  The changes listed under “Fixes in Chronicles” need Chronicles (3844848618); they take effect only with Chronicles enabled.

## 主模组本包的改动 / Changes in this package

### v140.6

- 本版第一天以后的内容未实机复测。拜占庭与英国的领地比例只计算可占地点。联合法案要求玩家拥有大不列颠 234 个可占地点中的 188 个。农业任务须有能领取奖励的土地。
  Play after day one of this version is not yet tested in the game. Byzantine and British territorial shares now count ownable locations. Players need 188 of Britain's 234 ownable locations for the Act of Union. The Attic farming task requires suitable land.
- 跨大西洋克里奥尔帝国宪章从 1492 年起开放。通用贸易任务要求城镇港口。首都经济任务在目标市场消失时中止。修正了 24 处原版中文提示。
  The Transatlantic Creole Imperial Charter opens in 1492. Generic trade missions require an urban port. Capital economy missions end if the selected market disappears. Updated 24 Chinese tooltips.
- 八个骑士团和禁卫兄弟会从 1337 年起才能出现，更早的开局不再列出。
  Eight orders and guard brotherhoods can exist from 1337 only and are no longer listed in earlier starts.
- 1337 年的元朝现在符合玄甲与赤羽先锋兄弟会的条件，与建立它的决议一致。
  The Yuan of 1337 now meet the conditions of the Brotherhood of the Xuanjia & Red-Plume Vanguard, in line with the decision that founds it.

### v140.5（只实机检查过开局第一天 / only day one checked in the game）

- 实机情况：v140.5 的全部 18 个开局都已实机载入并检查过第一天，其中 8 个在改正开局数据后又查了一遍；第一天以后的进程、事件和决议，v139.8 以来的改动都未实机复测。检查用的是主模组加编年史；国家命运、地图主题和 Glorp UI 适配没有随 v140.5 实机启动过。
  Test status: All 18 starts of v140.5 were loaded in the game and checked on day one, eight of them again after corrections to the start data; for later play, events and decisions, the changes since v139.8 have not been re-tested in the game. The checks used the main mod and Chronicles; National Destinies, the map styles and the Glorp UI adaptation were not started with v140.5.

- 伊本·赫勒敦、达·芬奇和米开朗琪罗的事件可以出现了。
  The events of Ibn Khaldun, Leonardo da Vinci and Michelangelo can now happen.
- 拜占庭任务“南望雅典”：遣使教宗谈成的结果会算进后面两步，平定伯罗奔尼撒时，拉丁骑士在亚该亚自己的首都集结。打开这棵任务树时，游戏不再不停地往日志里写错误。中文界面里，“拆除建筑”的提示会写出建筑的名字（原版译文漏了）。
  Byzantine missions “Looking South to Athens”: what the envoys to the Pope achieve now counts in the two later steps, and in the step on the Peloponnese the Latin knights muster at Achaea's own capital. The open mission tree no longer keeps writing errors into the game's log. In Chinese, hints about a building that will be destroyed name it again (a slip in the base game's translation).
- 声援里恩佐的决议只在 1347–1354 年可用。
  Support for Cola di Rienzo is available from 1347 to 1354 only.
- 改正了决议、事件和局势说明中与实际效果不符的数字和颜色，去掉了剧情、决议和国家说明里的国家代码；条顿骑士团和摩洛哥各有一个任务的提示改为与真正条件一致；几处写错对象的英文说明已改正，例如满者伯夷摄政的头衔。
  Numbers and colours in decision, event and situation texts that did not match the actual effects are corrected, and country codes are taken out of story, decision and country texts; one mission tooltip each of the Teutonic Order and Morocco now states the real requirement; English descriptions that named the wrong thing are corrected, such as the title of Majapahit's regent.
- 约 150 个译名改用统一的写法，例如教宗、伊儿汗国、萨法维、塞萨洛尼基、霍斯劳和金玺诏书；希腊宗教的说明恢复为完整版本。
  About 150 Chinese names have one common spelling, and the description of Hellenism is back in its full form.
- 佩里戈尔不再穿波斯宫廷服饰，津巴布韦的君主有了宫廷服饰。
  Périgord no longer wears Persian court dress, and the rulers of Zimbabwe have a court dress.
- 购买或出售地块的外交提议会说明是谁向谁买卖，不再写成宗主国的命令。
  Offers to buy or sell a location say who is buying and who is selling, instead of reading like an overlord's order.

### v140.4（只实机检查过开局第一天 / only day one checked in the game）

- 实机情况：v140.4 的全部 18 个开局都已实机载入并检查过第一天，用的是主模组加编年史；国家命运、地图主题和 Glorp UI 适配没有随 v140.4 实机启动过。第一天以后的进程、事件和决议，v139.8 以来的改动都未实机复测。
  Test status: All 18 starts of v140.4 were loaded in the game and checked on day one, with the main mod and Chronicles; National Destinies, the map styles and the Glorp UI adaptation were not started with v140.4. For later play, events and decisions, the changes since v139.8 have not been re-tested in the game.

- 每年的事件分散到全年，不再挤在同一天弹出（编年史的年度事件相同）。
  Yearly events are spread over the year instead of arriving on the same day; the same goes for the yearly events of Chronicles.
- 夏威夷等与旧大陆没有来往的国家不再收到旧大陆的通用事件；尚未与外界接触的美洲国家重新会遇到天花大疫。
  Hawaii and other realms without contact to the Old World no longer receive its general events; smallpox again reaches American realms that have not yet met the Old World.
- 私掠许可从 1522 年起出现，只给大西洋沿岸的航海国家。
  Letters of marque appear from 1522 and only for the seafaring countries of the Atlantic coast.
- 一批奇观、任务和事件原来指向了同名的另一个地方，现在指向正确的地方：福州、苏州、扬州、汉城、江户、扎达尔、好望角、圣地亚哥-德孔波斯特拉、婆罗浮屠等。
  A number of wonders, missions and events pointed at another place of the same name and now point at the right one: Fuzhou, Suzhou, Yangzhou, Seoul, Edo, Zadar, the Cape of Good Hope, Santiago de Compostela, Borobudur and others.
- 日本：黑船 1853 年到来，明治维新 1868 年起。两者只会在能玩到 1871 年底的 1821 开局（需要编年史）里出现。
  Japan: the Black Ships arrive in 1853 and the Meiji Restoration comes from 1868. Both appear only in the 1821 start, which needs Chronicles and runs to the end of 1871.

### v140.3（只实机检查过开局第一天 / only day one checked in game）

#### 1444 开局 / The 1444 start

- 1444 年及以后的开局不再补发一大批开局以前的旧事件；凡尔赛、西班牙大方阵等后世决议不再在 1444 年开放。
  Starts from 1444 on no longer replay a large number of events from before their first day; decisions of later centuries, such as Versailles or the Spanish tercios, are no longer open in 1444.

#### 土木之变 / The Tumu crisis

- 修正原版问题：被俘的中国皇帝还朝后无法复位。
  Fixed a base game problem: a captured Chinese emperor could not take the throne again after his return.

#### 1337 开局 / The 1337 start

- 更正一批君主与总督，例如维特根施泰因的西格弗里德二世、卡拉特拉瓦的胡安·努涅斯·德·普拉多、安达卢西亚边境的佩德罗·费尔南德斯·德·卡斯特罗；巴达赫尚改为逊尼派国家。
  A number of rulers and governors corrected, such as Siegfried II of Wittgenstein, Juan Núñez de Prado of Calatrava and Pedro Fernández de Castro on the Andalusian frontier; Badakhshan is a Sunni country.
- 12 个由上级任命的总督去世后，职位不再传给子女。条顿骑士团的“勃兰登堡辖区”改为“萨克森辖区”，驻地在沃尔芬比特尔。
  The office of 12 appointed governors no longer passes to their children. The Teutonic “Brandenburg bailiwick” is now the Saxony bailiwick, seated in Wolfenbüttel.

#### 事件与脚本 / Events and scripts

- 25 处事件效果（主模组 24 处，编年史 1 处）的通胀数值写大了 100 倍，此前会一次增减 60% 至 300%，现已改正。
  Inflation was a hundred times too large in 25 event effects (24 in the main mod, 1 in Chronicles), which moved it by 60 to 300 percent at once; this is corrected.

#### 图片 / Pictures

- 新增 20 张事件插图、修改 4 张旧图，新图包括君士坦丁堡凯旋、大竞技场赛车与骚乱、陆墙竣工、向威尼斯追讨 1204 年旧账、明代守城、黄河决口、萨迦寺、开仓平粜和王室密码室；另有一批事件换上与内容相符的图片。
  20 new event illustrations and 4 reworked older ones; the new ones include the triumph in Constantinople, the Hippodrome races and riots, the restored land walls, the 1204 debt pressed on Venice, the defence of a Ming city, the Yellow River flood, the monastery of Sakya, a public granary and a royal cipher office; many other events now use a picture that matches their text.
- 两个包合计一百多处粗糙的占位插图换成与内容相符的图片，其余占位图留待以后处理。
  In more than a hundred places, both packages together, a rough placeholder picture gives way to a scene that fits the text; the remaining placeholders are left for later.
- 28 项帝国工程和 8 座书院、寺庙换了建筑图标。
  28 imperial great projects and 8 academies and temples have new building icons.
- 1453 年以前的主要画面里，圣索菲亚大教堂旁不再出现宣礼塔；少数旧图和图标还没有逐张查过。
  The main pictures set before 1453 no longer show minarets beside Hagia Sophia; a few older pictures and icons have not been checked one by one.
- 来自 CK3 模组 Medieval Arts、Cities of Wonder 3、Eastern Roman Great Projects 与 EU4 模组 Great Ming 200 Provinces 的图片已全部换掉。四张东地中海事件插图来自 RICE（Regional Immersion & Cultural Enrichment，创意工坊 2273832430），按其说明署名使用。
  All pictures taken from the CK3 mods Medieval Arts, Cities of Wonder 3 and Eastern Roman Great Projects and the EU4 mod Great Ming 200 Provinces have been replaced. Four Eastern Mediterranean event pictures come from RICE (Regional Immersion & Cultural Enrichment, Workshop 2273832430) and are used with credit as its page asks.

### v140.2（只实机检查过开局第一天 / only day one checked in game）

全部 18 个开局（含 4 个“如果”开局）都在游戏里载入并检查过第一天，查出的主要问题已修正；第一天以后的进程、事件和决议未实机复测。
All 18 starts (the 4 What-If starts included) were loaded in game and checked on day one, and the main faults found were fixed; later play, events and decisions have not been re-tested in game.

- 1444、“如果”1444 和“如果”1460 开局：拜占庭第一天就建立帝国柱石、罗马世界、宫廷官职和摩里亚军区。
  1444, What-If 1444 and What-If 1460 starts: Byzantium sets up the Imperial Pillars, the Roman World, court offices and the Theme of Morea on day one.
- 十字军战争现在允许白和平，僵持时可以谈和收场。
  Crusade wars now allow a white peace, so a stalemate can be ended by negotiation.
- “要求改信”现在让本国王冠或贵族阶层的人物改信当前国教，以前固定改信正教。
  "Demand Conversion" now converts a Crown or Nobility character of your own country to the current state religion; before, it always converted to Orthodoxy.
- 1337 开局：拜占庭、保加利亚和塞尔维亚恢复原版的历代君主与君主序号，拜占庭的名单从约维安（363 年）列起。
  1337 start: Byzantium, Bulgaria and Serbia have the original game's ruler histories and regnal numbers again; the Byzantine list begins with Jovian (363).
- 设了兵力目标的军区，金币不足 1000 时每年也会补最多 3 个单位，付款后至少留 100 金币；上月亏损时不补。
  Military districts with a force target add up to three units a year even with less than 1,000 gold, keeping at least 100 gold; they still wait if last month ran a deficit.
- 修正一批断开的事件链，以及过早触发而丢失、或会出现两次的事件；“凤凰命运”灾难面板的提示显示国家名称。
  A number of broken event chains repaired, as well as events that were lost by coming too early or could appear twice; the tooltip in the Fate of the Phoenix disaster panel shows the country's name.
- 两张拜占庭事件插图里，圣索菲亚大教堂旁不再出现宣礼塔；主菜单画面中帝国战舰的帆上不再有形似新月的图案。
  Hagia Sophia no longer has minarets in two Byzantine event pictures; the sail of the imperial flagship on the start screen no longer carries a crescent-like mark.
- 三条目前没有效果的游戏规则（第四罗马·新极乐世界、罗马近卫大区、军区财政深度）在说明里写明；“浪漫架空”规则不再提到不会发生的瓦尔纳胜局。
  Three game rules that currently have no effect (Nova Elysia, Praetorian Prefectures, Theme Fiscal Depth) now say so; the Romantic Unleashed rule no longer mentions a Varna victory that cannot happen.
- 清理界面文字里的内部编号和技术用语，改正一批错字与译名。
  Internal codes and technical wording removed from the interface, and a number of typos and names corrected.

### v140.0–v140.1（未实机复测 / not re-tested in game）

以下改动未实机复测（只做了离线检查，没有启动游戏）。
The changes below have not been re-tested in game (offline checks only; the game was not started).

- v140.0：开局专用的每月、每年检查改挂在各开局的上层检查之下，没有启用的开局不再逐国运行；737 个决议把便宜的条件放到显示条件最前，以减轻后期卡顿。
  v140.0: start-specific monthly and yearly checks now hang under one parent check per start, so starts that are not in play no longer run them for every country; 737 decisions test their cheapest conditions first, to reduce late-game lag.
- v140.0：国家简介按开局分段，每条时代简介只在本开局到下一开局之间显示；Descriptions Expanded 的国家简介限于 1337–1443 年。
  v140.0: country descriptions are split by start, each era text showing only from its start to the next one; the Descriptions Expanded country texts are limited to 1337–1443.
- v140.0：并入未发布的 v139.9（每月、每年检查的兜底触发并入统一调度，悬停国家简介改由一个选择器判断）；发布包去掉调试日志；部分插图无损转为 BC1，删除无引用的文件。
  v140.0 also folds in the unpublished v139.9 (the monthly and yearly fallback triggers merged into one dispatcher, the hover country description chosen by one selector); debug logging is stripped from the release; some pictures are losslessly converted to BC1 and unreferenced files removed.
- v140.1：532–631 年没有专属简介的国家所显示的通用时代简介改为写 532 年夏的局面（尼卡暴动已于 1 月平定，北魏孝武帝 6 月由高欢拥立）；其余内容与 v140.0 相同。
  v140.1: the general era text shown in 532–631 for countries without a description of their own now describes summer 532 (the Nika riots crushed in January, Emperor Xiaowu of Northern Wei enthroned by Gao Huan in June); everything else is as in v140.0.

### v139.8

- 国名等级词规则里的越南条件改为只认编年史 1821 开局给越南加的全称标记，不再按 1802–1900 年份判断。
  The rank-word rule for Viet Nam now relies only on the full-title mark Chronicles sets at the 1821 start, not on the years 1802–1900.
- 版本号与简介更新为 139.8。/ Version number and description updated to 139.8.

### v139.6–v139.7

- 新增 62 幅单位插画（各配遮罩）及其脚本；v139.7 去掉了该脚本第一行的内部注释。
  62 new unit illustrations, each with a mask, and their script; v139.7 removes an internal comment line from that script.
- 更新 8 张事件与局势配图：6 张由 DXT5 转为 DXT1 以减小体积，2 张换成新图。
  8 event and situation pictures updated: 6 converted from DXT5 to DXT1 to save space, 2 replaced with new pictures.
- 国名等级词规则补入编年史 1066 部分国家与 1821 越南的防重复条件，不受国家命运及其兼容桥加载顺序影响。
  The country-name rank rule now also keeps the rank word single for the Chronicles 1066 realms and 1821 Viet Nam, whatever order National Destinies or its bridge load in.

## 全时代编年史（3844848618）中的修正 / Fixes in Chronicles (3844848618)

只在同时启用编年史时生效。/ Active only with Chronicles enabled.

### v140.5（只实机检查过开局第一天 / only day one checked in the game）

#### 867 开局 / The 867 start

- 全部国家重新核对。西伯利亚、刚果、大湖区和冰岛等当时没有国家统治的地方，不再属于遥远的大国。
  Every country has been checked again. Siberia, the Congo, the African Great Lakes and Iceland, which no state ruled at the time, no longer belong to distant realms.
- 威塞克斯定都温切斯特，伦敦属于麦西亚；阿尔萨斯属于洛塔林吉亚，拉文纳属于教宗；科采尔统治下潘诺尼亚，臣属东法兰克；弗留利边区以奇维达莱为首府，克罗地亚以克宁为都，扎达尔和斯普利特属于达尔马提亚。
  Wessex rules from Winchester and London is Mercian; Alsace belongs to Lotharingia and Ravenna to the Pope; Kocel holds Lower Pannonia under East Francia; the march of Friuli has its seat at Cividale, Croatia rules from Knin, and Zadar and Split belong to Dalmatia.
- 巴里和克里特是穆斯林埃米尔国，阿格拉布定都凯鲁万，哈里发在萨迈拉，萨曼人统治的河中自成一国；特诺奇蒂特兰还没有建城，那里属于库尔瓦坎。
  Bari and Crete are Muslim emirates, the Aghlabids rule from Kairouan, the Caliph resides in Samarra, and Transoxiana under the Samanids is a country of its own; Tenochtitlan is not founded yet and its site belongs to Culhuacan.
- 四十多个国家改用当时的名字，例如斯特拉斯克莱德、普拉蒂哈拉、罗湿陀罗拘陀、鲁斯塔姆、萨法尔、归义军和静海军；新罗不再显示为高丽。
  More than forty countries carry the names of their time, among them Strathclyde, the Pratihara, the Rashtrakuta, the Rustamids, the Saffarids and the Guiyi and Jinghai circuits; Silla is no longer shown as Goryeo.
- 统治者重新核对：拜占庭由共治皇帝巴西尔一世掌权，教宗是尼古拉一世；阿布哈兹、塔奥-克拉尔杰蒂、卡赫季、瓶耆、马库里亚、卡普阿和归义军换上当时在位的人；加洛林各国同属加洛林家族，秃头查理、阿方索三世等君主显示正确的世次；补上多位王后、继承人和贵族家族。
  Rulers checked again: the co-emperor Basil I holds power in Byzantium, and the pope is Nicholas I; Abkhazia, Tao-Klarjeti, Kakheti, Vengi, Makuria, Capua and the Guiyi Circuit have the ruler of the time; the Carolingian kingdoms share one house, and kings such as Charles the Bald and Alfonso III show the right number; several queens, heirs and noble houses were added.
- 基辅信奉斯拉夫多神教，奥尔加与弗拉基米尔的受洗因此有了意义；留里克的诺夫哥罗德是君主国。
  Kyiv follows Slavic polytheism, so the baptisms of Olga and Vladimir matter; Rurik's Novgorod is a monarchy.
- 居民的民族与信仰重新校订：恒河平原和旁遮普以印度教徒为主，孟加拉和比哈尔是大乘佛教徒与印度教徒；波兰、波罗的海沿岸和罗斯的居民大多仍信旧神；匈牙利人还在黑海以北的草原，没有进入喀尔巴阡盆地；巴里、克里特、约克和可萨等国有了与统治者同信仰的居民。
  Peoples and faiths have been revised: the Ganges plain and the Punjab are mainly Hindu, Bengal and Bihar Mahayana Buddhist and Hindu; most people of Poland, the Baltic shore and the Rus still keep the old gods; the Hungarians live on the steppe north of the Black Sea and have not yet entered the Carpathian Basin; Bari, Crete, York, the Khazars and others now have people of their rulers' faith.
- 删去了许多后世才有的教派、改革、特权和建筑，例如较晚创建的修道院、主教座堂和城墙，更早的主教区和修道院保留；莫斯科、柏林、里加等当时还没有的城镇不再算城镇，乌普萨拉和渤海上京是城镇；伦敦、布拉格、诺夫哥罗德等由城市改为城镇，仍有作坊和市场；巴格达、长安、君士坦丁堡、科尔多瓦和京都的人口增加。
  Many sects, reforms, privileges and buildings of later centuries are gone, such as monasteries, cathedrals and walls founded later, while older sees and houses stay; places such as Moscow, Berlin and Riga are no longer towns before they were founded, and Uppsala and the Supreme Capital of Balhae are; London, Prague, Novgorod and others are towns instead of cities and keep workshops and a market; Baghdad, Chang'an, Constantinople, Córdoba and Kyoto have more people.
- 威塞克斯、阿拔斯、加洛林与罗斯的任务换成了真实的目标，提示会写明条件；九面开局卡片旗帜与地图一致。
  The missions of Wessex, the Abbasids, the Carolingians and the Rus have real goals, and their tooltips state the requirement; nine lobby flags match the flags on the map.

#### 867 开局的新事件 / New events of the 867 start

- 新增 36 个历史事件，从 869 年讲到 1048 年，充实开局几个月之后到 10 世纪初的年份。
  36 new historical events between 869 and 1048 fill out the quieter decades after the opening months.
- 十组事件前后相连：保罗派、赞吉起义、美多德的弟子、保加利亚的集市与马扎尔人、沙州求旌节、新罗的赋税、菅原道真、伊本·哈夫逊、吴哥新城和伊本·法德兰出使。前面怎么选，会影响后面出不出现、怎么写。
  Ten groups of events follow on from one another: the Paulicians, the Zanj revolt, the pupils of Methodius, the Bulgarian market and the Magyars, the envoys from Shazhou, the taxes of Silla, Sugawara no Michizane, Ibn Hafsun, the new city at Angkor, and the embassy of Ibn Fadlan. Earlier choices decide whether a later event comes and how it reads.
- 有的选项会直接开战：萨法尔攻内沙布尔或巴格达、保加利亚攻拜占庭、马扎尔攻保加利亚、拜占庭攻克里特。
  Some options start a war at once: the Saffarids against Nishapur or Baghdad, Bulgaria against Byzantium, the Magyars against Bulgaria, and Byzantium against Crete.

#### 1066 开局 / The 1066 start

- 疆域逐国核对：一百二十多个当时不存在的小国撤下，领土还给当时的王国。
  Every realm was checked: more than 120 small states that did not exist yet are gone, and their land is back with the kingdoms of the day.
- 巴格达的哈里发、阿勒颇、摩苏尔、非斯、阿尔梅里亚和第比利斯各自成国，其中巴格达和摩苏尔臣属塞尔柱；塞维利亚与托莱多是穆斯林泰法，那不勒斯是拉丁人的公国，冰岛是自由邦，诺夫哥罗德由基辅派来的王公统治，瓜州属于西夏。
  The caliph in Baghdad, Aleppo, Mosul, Fez, Almería and Tiflis are countries of their own, Baghdad and Mosul as subjects of the Seljuks; Seville and Toledo are Muslim taifas, Naples is a Latin duchy, Iceland a commonwealth, a prince sent from Kyiv rules Novgorod, and Guazhou belongs to Western Xia.
- 许多国家换到了当时的都城，例如萨拉戈萨、大理、克什米尔、匈牙利、格鲁吉亚、穆拉比特、阿基坦、埃塞俄比亚、朱罗和潘地亚。
  Many realms have the capital of the time, among them Zaragoza, Dali, Kashmir, Hungary, Georgia, the Almoravids, Aquitaine, Ethiopia, the Cholas and the Pandyas.
- 三十个国家由当年真正在位的人统治，包括穆拉比特的阿布·贝克尔、加纳的马宁、马赫迪耶的塔米姆、圭内斯的布莱泽因和奥洛莫乌茨的奥托；法国的腓力一世、匈牙利的绍洛蒙和荷兰的迪尔克五世年纪尚幼，由摄政理政。
  Thirty countries start under the person who really ruled them, among them Abu Bakr of the Almoravids, Manin of Ghana, Tamim of Mahdia, Bleddyn of Gwynedd and Otto of Olomouc; Philip I of France, Solomon of Hungary and Dirk V of Holland are minors and start under a regent.
- 君士坦丁十世、亨利四世、阿方索六世等君主显示正确的世次；一批出生年份和家族已更正，不再挂着后世才兴起的王朝。
  Constantine X, Henry IV, Alfonso VI and others show the right number; a set of birth years and houses is corrected, and these rulers no longer carry dynasties that rose in later centuries.
- 各地人口的民族与信仰重新校订，加纳和豪萨诸国开局信奉传统宗教，许多小国的君主与本国居民同族同信仰；删去了许多后世才有的城镇、汉萨商站、骑士团驻地、大学、主教座堂和城墙，更早的主教区和修道院保留。
  Peoples and faiths have been revised across the map: Ghana and the Hausa states start with their traditional faiths, and the rulers of many small countries share the people and faith of their subjects; many towns, Hanseatic offices, houses of the military orders, universities, cathedrals and walls of later centuries are gone, while older sees and houses stay.
- 亨利四世、罗伯特·吉斯卡尔和塞尔柱的任务可以正常推进；几面单色旗换成了有图案的旗。
  The missions of Henry IV, Robert Guiscard and the Seljuks can be started and carried on; several one-colour flags have been replaced.
- 三百四十多个国家不再套用东亚君主国的政体：蒙古、西伯利亚、非洲和北欧等地的二百一十多个小族群改为部落或草原汗国，其余改用本地区的君主制。
  More than 340 countries no longer use the government of an East Asian monarchy: over 210 small peoples of Mongolia, Siberia, Africa, northern Europe and elsewhere are tribes or steppe hordes, and the others have a monarchy of their own region.

#### 1066 开局的新事件 / New events of the 1066 start

- 新增 36 个事件，从 1068 年的基辅一直讲到 1203 年的高丽，其中十一条是连锁，例如威尼斯的金玺诏书与九十年后的大搜捕、塔莱恩的两次交锋、英格兰王被俘与赎金。
  36 new events, from Kyiv in 1068 to Goryeo in 1203, with eleven chains among them: the golden bull for Venice and the mass arrest ninety years later, the two fights at Tarain, and the captive king of England and his ransom.
- 塞维利亚可以请穆拉比特人渡海，代价是交出阿尔赫西拉斯；拜占庭若处理不好两兄弟的请求，保加利亚可能重新独立；蒙古可以在青湖边推举铁木真为汗。
  Seville can call the Almoravids across the strait, at the price of Algeciras; if Byzantium mishandles the request of two brothers, Bulgaria may return to the map; the Mongols can choose Temüjin as khan by the Blue Lake.

#### 867 与 1066 的旧事件与说明 / Older events and texts of 867 and 1066

- 重复讲述或送错国家的故事已经理顺；对方国家已经不在时，多数故事不会再来。
  Stories that were told twice or sent to the wrong country have been sorted out, and most no longer arrive after the state they speak of is gone.
- 几十个选项不再白送钱，该花的钱要花。
  Dozens of choices no longer hand out free money; what should cost gold now does.
- 867 与 1066 开局各有 25 个国家有了自己的开局说明，例如萨曼、帕拉瓦、归义军、穆拉比特、完颜女真与巴格达的哈里发。
  25 countries in each of the 867 and 1066 starts have their own opening description, among them the Samanids, the Pallavas, the Guiyi Circuit, the Almoravids, the Wanyan Jurchen and the caliph in Baghdad.
- 开局说明、大厅与事件文字改正了一批史实，例如 1066 年的英格兰不再预先提到斯坦福桥之战；更多人名、地名与地图一致，例如萨迈拉、叙拉古和特弗里克；事件带来的 16 种加成有了自己的名称和说明。
  Many facts in the lobby, the opening texts and the events are corrected; England in 1066, for example, no longer mentions Stamford Bridge before the battle. More names of people and places match the map, and 16 bonuses given by events have a name and description of their own.

#### 1644、1776 与 1821 开局 / The 1644, 1776 and 1821 starts

- 1776：重新核对德意志、瑞士、波兰、高加索和印度西南的边界，黑森-达姆施塔特自成一国。
  1776: borders in Germany, Switzerland, Poland, the Caucasus and south-western India checked again; Hesse-Darmstadt is a country of its own.
- 1821：巴林和科钦各自成国，巴林向英国朝贡，科钦臣属东印度公司；马拉巴尔和吉大港归东印度公司，班贾尔是逊尼派苏丹国，摩尔达维亚属摩尔达维亚文化，越南君主称皇帝。
  1821: Bahrain and Cochin are countries of their own, Bahrain as a tributary of Britain and Cochin as a subject of the East India Company; Malabar and Chittagong belong to the Company; Banjar is a Sunni sultanate, Moldavia has Moldavian culture, and the ruler of Vietnam is titled emperor.
- 1644：拿骚的锡根和迪伦堡有了自己的伯爵，鄂尔多斯和科尔沁信奉藏传佛教，莫卧儿的首都是阿格拉。
  1644: Siegen and Dillenburg have their own counts of Nassau, the Ordos and Khorchin Mongols follow Tibetan Buddhism, and the Mughal capital is Agra.
- 1776、1821：美洲和大洋洲居民信奉各自的本地信仰，越南中部以越南人为主，克拉科夫和维尔纽斯有大学。
  1776 and 1821: the peoples of the Americas and Oceania follow their own faiths, central Vietnam is mostly Vietnamese, and Kraków and Vilnius have their universities.
- 东印度公司局势认得海得拉巴等真正的印度国家，地图颜色和反英同盟也随之更正。
  The East India Company situation recognises the real Indian powers such as Hyderabad, including map colours and the coalition against the Company.
- 福州和波士顿的要塞回到了福建和马萨诸塞；1776 年上百位名人的出生地更合理。
  The forts of Fuzhou and Boston stand in Fujian and Massachusetts, and over a hundred figures of 1776 have sensible birthplaces.

#### 其他开局 / Other starts

- 361 到 768：四十多个国家（在各开局里合计一百多处）改用本国居民的文化，例如苏塞克斯为盎格鲁-撒克逊文化；福建、湖南等地的国家不再顶着幽州、岭南的名字。361、395 和 476 开局取消了一批几百年后才建的城镇，特奥蒂瓦坎有了自己的城市。
  361 to 768: more than forty countries (over a hundred entries across these starts) have the culture of the people who live there, such as Anglo-Saxon Sussex; countries in Fujian and Hunan no longer carry the names of Youzhou and Lingnan. In the 361, 395 and 476 starts, many towns founded centuries later are gone, and Teotihuacan has its own city.
- 361 到 1205：删去了许多后世才有的大学、主教座堂、修道院和城墙，因此变空的城镇补上了城堡或基本建筑。1204 与 1205 的威尼斯和热那亚商站、医院骑士团驻地和日本各家庄园属于正确的主人；1644 起的开局删去了一批早已解散的修道院和停办的大学。
  361 to 1205: many universities, cathedrals, monasteries and walls of later times are gone, and towns left empty by this have a castle or basic buildings. In 1204 and 1205, Venetian and Genoese trade offices, Hospitaller houses and the estates of the Japanese houses belong to the right owners; from 1644 on, a number of monasteries and universities that had already closed are gone.
- 笈多、遮娄其、朱罗、雅达瓦等国的属国开局就在，不再一开局全部独立；阿兹特克、印加、帖木儿、清与朝鲜、德川幕府与琉球、莫卧儿与德干诸国开局是朝贡关系，不再变成普通附庸或消失。
  The subjects of the Guptas, Chalukyas, Cholas, Yadavas and others are there from day one instead of being independent; the Aztecs, Incas, Timurids, Qing and Korea, the Tokugawa shogunate and Ryukyu, the Mughals and the Deccan sultanates begin with tributaries, which no longer turn into plain vassals or disappear.
- 1204、1205：伊斯兰国家的教法与本国学派一致，古吉拉特是王国；1205 开局的丝路组织从第一天就在。
  1204 and 1205: Muslim countries follow the law of their own school, and Gujarat is a kingdom; in the 1205 start the Silk Road league exists from the first day.

#### 各开局通用 / All starts

- 教宗、皇帝和多国君主显示正确的名字和世次；波斯的国家历史不再挂在佩里戈尔名下。
  Popes, emperors and many other rulers show the right name and number, and the country history of Persia no longer appears under Périgord.
- 一百多个决议和许多事件只属于某个开局，不再出现在更早或更晚的开局里；民族迁徙事件按各自的年代发生。
  More than a hundred decisions and many events that belong to one start no longer appear in games begun earlier or later, and the migration events come in their own years.
- 开局时尚未登场的国家，各有自己的首都、已知地图、信仰和政体，不再登记在君士坦丁堡；1821 年有三百八十多个美洲、亚洲、非洲等地的国家不再登记在巴黎。
  Countries that do not yet exist at a start have their own capital, known map, faith and form of government instead of being registered in Constantinople; in 1821 more than three hundred and eighty countries of America, Asia, Africa and elsewhere are no longer registered in Paris.
- 国家的已知地图改为自己所在的地区，各开局合计六百多处，大多在 867 和 1066 开局：北欧和西非各国不再认识中国，西藏和日本不再认识东欧；另有三十多处此前不认识自己的部分领地，现已补上。宗主国和属国、盟国现在都认识对方；867、1066、1204 开局的各国也都认识与自己接壤的国家。
  Countries now know their own part of the world, more than six hundred cases over all starts and most of them in 867 and 1066: Norse and West African countries no longer know China, nor do Tibet and Japan know eastern Europe; in over thirty cases a country did not know part of its own land, and now does. Overlords and subjects, and allies, now know each other; in the 867, 1066 and 1204 starts every country also knows the countries it borders.
- 十二组任务补上了最后一步的标记，做完全部步骤就算完成，并发放整组的奖励，例如 867 年的威塞克斯、1066 年的塞尔柱和 1205 年的拉丁帝国；1066 年和 769、1205、1460 三个架空开局的 56 个任务，提示写明真正的完成条件。
  Twelve mission groups can now be completed and pay the reward for the whole group, among them Wessex in 867, the Seljuks in 1066 and the Latin Empire in 1205; the tooltips of 56 missions in 1066 and in the What-If starts of 769, 1205 and 1460 state the real requirements.
- 十多组任务、决议、兵种和成就此前写给了那个年代不存在的国家，现在相应的国家可以用到，例如 867 年的可萨、1066 年的大理和 1444 年的汉萨。
  More than ten sets of missions, plus decisions, units and achievements, were tied to countries that did not exist in their era; the right countries can now use them, such as the Khazars in 867, Dali in 1066 and the Hansa in 1444.
- 约四百个希腊语小地名换成了更自然的名字，例如阿克拉；中文约三百个有变化，去掉了多余的“翁”字。
  About four hundred Greek names of smaller places have a more natural form, such as Ákra; about three hundred of them change in Chinese as well.

### v140.4（只实机检查过开局第一天 / only day one checked in the game）

#### 1644 开局 / The 1644 start

- 疆界全面校正，约 880 个地点换了主人：葡萄牙、荷兰、波兰立陶宛、俄国、丹麦、瑞典、威尼斯、教皇国和奥斯曼等国的城镇归回当时的主人；霍尔木兹、穆伊斯卡诸国、素可泰等 59 个早已消失的国家不再出现。
  Borders corrected throughout, with about 880 locations under another owner: towns of Portugal, the Netherlands, Poland-Lithuania, Russia, Denmark, Sweden, Venice, the Papal States and the Ottomans are back with their owners of the time, and 59 countries that had long ceased to exist, such as Hormuz, the Muisca states and Sukhothai, are gone.
- 张献忠开局据守夔州，李定国同在；重庆与成都仍归大明，要由玩家自己夺取。
  Zhang Xianzhong starts at Kuizhou with Li Dingguo beside him; Chongqing and Chengdu are still Ming and have to be taken.
- 法国、大清、波斯和萨伏依由幼主在位、摄政当国，不再把摄政当成君主；大清、法国和萨伏依的幼主满十六岁亲政。大清的开局加成在摄政期间同样有效。
  France, the Qing, Persia and Savoy have a child on the throne and a regent in charge, instead of the regent as monarch; the rulers of the Qing, France and Savoy take over at sixteen. The opening bonus of the Qing also works under the regent.
- 贝格、热那亚、马耳他、吕贝克、也门、克里米亚、阿洪、巴士拉、黑森-达姆施塔特、森纳尔、凯拉迪以及数个美洲殖民政府换上当时在任的人物；尚未出生的人物已移除，主要君主显示正确的世次。
  Berg, Genoa, Malta, Lübeck, Yemen, Crimea, Ahom, Basra, Hesse-Darmstadt, Sennar, Keladi and several colonial governments in the Americas are led by the people who held office at the time; people not yet born are gone, and major rulers show their correct regnal numbers.
- 科尔马是帝国自由市，艾特阿巴斯独立于阿尔及尔，也门以萨那为首都，黑山只有采蒂涅一带。
  Colmar is a free imperial city, Ait Abbas is independent of Algiers, Sana'a is the capital of Yemen, and Montenegro holds only the Cetinje area.
- 各国的属国会一同参加三十年战争等正在进行的战事；一批没有依据的同盟已删去；波兰立陶宛开局即采用国王选举。
  Subjects take part in the Thirty Years' War and the other running wars; a number of alliances without a historical basis are gone; Poland-Lithuania elects its king from the start.
- 山海关、崇祯去留、英国内战等事件只在相应的时间和局势下出现，南明任务链要到失去北京之后才出现。
  The events on Shanhai Pass, the Chongzhen Emperor's choice and the English Civil War appear only at the right time and in the right situation, and the Southern Ming mission chain only after Beijing has been lost.

#### 1776 开局 / The 1776 start

- 版图按史实重排，约 380 个地点换了主人，二十多个早已消失的国家不再出现：萨克森坐镇德累斯顿，不伦瑞克和黑森-卡塞尔回到本城，阿尔萨斯归法国，康斯坦茨归奥地利，扎波罗热谢奇已被俄国撤销，巴士拉在波斯手中。
  The map follows history more closely, with about 380 locations under another owner and more than twenty vanished countries gone: Saxony rules from Dresden, Brunswick and Hesse-Kassel hold their own cities, Alsace is French, Konstanz is Austrian, Russia has dissolved the Zaporozhian Sich, and Basra is in Persian hands.
- 布宜诺斯艾利斯和蒙得维的亚一带归拉普拉塔总督区；加勒比诸岛各归英、法、荷、丹、西。阿富汗以喀布尔为首都，埃塞俄比亚以贡德尔为首都，也门以萨那为首都；姆班扎刚果重新成为刚果王国的首都（1821 开局相同）。
  Buenos Aires and the Banda Oriental belong to the Río de la Plata viceroyalty; the Caribbean islands belong to Britain, France, the Netherlands, Denmark and Spain as they did then. Kabul is the capital of Afghanistan, Gondar of Ethiopia and Sana'a of Yemen; Mbanza Kongo is once again the capital of Kongo, also in the 1821 start.
- 美国开局不再有法国、荷兰和摩洛哥盟友，法国参战时两国才结盟。独立战争由英国进攻、美国防守，三个美洲属邦一同参战；1783 年《巴黎条约》之前，战争不会再因为拖得久而结束，战场上的大胜仍可提前赢得独立。
  The United States starts without French, Dutch and Moroccan allies; France becomes an ally when it enters the war. Britain is the attacker, and three American subject states fight at the side of the United States. Before the Treaty of Paris of 1783 the war no longer ends just because it has lasted long; a clear victory in the field can still win independence earlier.
- 神圣罗马帝国有五个世俗选帝侯，信新教的选帝侯不再因信仰丢掉选票；汉诺威、劳恩堡和费尔登随英王联统，劳西茨随萨克森联统；维尔茨堡、明斯特等主教领由主教治理。
  The Holy Roman Empire has five lay electors, and the Protestant ones no longer lose their vote because of their faith. Hanover, Lauenburg and Verden share the British king, Lusatia the Saxon ruler, and prince-bishops rule Würzburg, Münster and others.
- 有具名统治者在位的国家由 132 个增加到 220 个，例如莫卧儿皇帝沙阿·阿拉姆二世、康提国王吉尔蒂·斯里·罗阇辛哈和水户藩主德川治保；马拉塔、梅瓦尔、斋浦尔和阿瓦尔汗国由幼主加摄政开局，其余国家仍由随机人物统治。
  220 countries, up from 132, open with a named ruler, among them the Mughal emperor Shah Alam II, King Kirti Sri Rajasinha of Kandy and Tokugawa Harumori of Mito; the Marathas, Mewar, Jaipur and the Avar Khanate open with a child and a regent, and the others still get a random ruler.
- 奥属尼德兰、蒂罗尔、克罗地亚等地由玛丽亚·特蕾莎统治，约瑟夫二世为继承人；那不勒斯、摩德纳、帕尔马、格鲁吉亚和尼泊尔有了当时的继承人；路易十六、乔治三世等君主显示正确的序号；重复或早已去世的人物已移除。
  The Austrian Netherlands, Tyrol, Croatia and other Habsburg lands are ruled by Maria Theresa, with Joseph II as heir; Naples, Modena, Parma, Georgia and Nepal have their heirs of the time; Louis XVI, George III and others show the right number; duplicate and long-dead characters are gone.
- 西非、马达加斯加等地的居民奉行各自的本地信仰，南洋各苏丹国信奉逊尼派。俄国、法国和普鲁士的部分任务目标按新的疆域重新设定。
  The peoples of West Africa, Madagascar and other regions follow their own local faiths, and the sultanates of the archipelago are Sunni. Some mission goals of Russia, France and Prussia were reset to fit the new borders.

#### 1821 开局 / The 1821 start

- 地图大改，约 1,070 个地点换了主人：特拉布宗、塞浦路斯、米兰、曼托瓦、汤都、果阿等 35 个早已消失的国家不再出现。
  The map has been reworked, with about 1,070 locations under another owner: 35 states that had long ceased to exist, such as Trebizond, Cyprus, Milan, Mantua, Tondo and Goa, are gone.
- 汉诺威、萨克森、黑森-卡塞尔、阿散蒂、秘鲁、尼泊尔、也门、浩罕等国以真正的首都开局。
  Hanover, Saxony, Hesse-Kassel, Asante, Peru, Nepal, Yemen, Kokand and others start with their real capitals.
- 塞尔维亚、波斯尼亚、会议波兰、芬兰、普鲁士、荷尔斯泰因、摩德纳、撒丁和奥地利的边界按维也纳会议后的样子改正；劳恩堡归丹麦国王，黑山据有采蒂涅。
  Serbia, Bosnia, Congress Poland, Finland, Prussia, Holstein, Modena, Sardinia and Austria have their borders of after the Congress of Vienna; Lauenburg belongs to the Danish king, and Montenegro holds Cetinje.
- 墨西哥独立战争的对手是西班牙，古巴作为西班牙属地参战；危地马拉、上秘鲁和基多仍在西班牙一方，开局说明与地图一致。秘鲁总督区脱离西班牙之后，才会看到解放者的任务链。
  The Mexican War of Independence is fought against Spain, with Cuba joining as a Spanish subject; Guatemala, Upper Peru and Quito are still on the Spanish side, and the texts of the start match the map. The Viceroyalty of Peru sees the Libertadores mission chain only once it has broken with Spain.
- 有具名统治者在位的国家由 123 个增加到 179 个，例如高加索的叶尔莫洛夫、魏玛的卡尔·奥古斯特、黑山的佩塔尔一世和卡诺的易卜拉欣·达博；尼泊尔、印多尔、不伦瑞克、那格浦尔、特拉凡哥尔和斋浦尔由幼主加摄政开局，其余国家仍由随机人物统治。
  179 countries, up from 123, open with a named ruler, among them Yermolov in the Caucasus, Karl August in Weimar, Petar I in Montenegro and Ibrahim Dabo in Kano; Nepal, Indore, Brunswick, Nagpur, Travancore and Jaipur open with a child and a regent, and the others still get a random ruler.
- 梅特涅、玻利瓦尔、圣马丁等人不再出现两次，事件和决议改用同一个人；路易十八、乔治四世等君主显示正确的序号；朝鲜、撒丁、旁遮普和葡萄牙有了当时的继承人。
  Metternich, Bolívar, San Martín and others no longer appear twice, and events and decisions use the same person; Louis XVIII, George IV and others show the right number; Korea, Sardinia, the Punjab and Portugal have their heirs of the time.
- 东南亚的苏丹国改为逊尼派；西非、波斯尼亚、匈牙利、斯洛伐克、特兰西瓦尼亚、萨克森和印度北部居民的信仰更接近史实，瓦罕是伊斯玛仪派。
  The sultanates of South-East Asia are Sunni; the faiths of the people of West Africa, Bosnia, Hungary, Slovakia, Transylvania, Saxony and northern India are closer to history, and Wakhan is Ismaili.
- 大哥伦比亚、法国和墨西哥的部分任务目标按新的疆域重新设定，墨西哥的任务说明写明了条件。
  Some mission goals of Gran Colombia, France and Mexico were reset to fit the new borders, and the Mexican missions now spell out their conditions.

#### 1776 与 1821 的历史事件 / Historical events of 1776 and 1821

- 美国独立战争、法国大革命、希腊独立战争、拉美独立等大事不再由几套事件反复讲，也不早于历史日期。
  The American War, the French Revolution, the Greek War, Latin American independence and other great events are no longer told again and again by separate sets of events, and not before their time.
- 历史事件会先看当下的局面：战争若已提前结束，就不会再有战役、割地或再次宣战；耶尼切里被废除后，不会再有耶尼切里兵变。
  Historical events look at the present state first: if a war has ended early, no battle, land transfer or new declaration of war follows, and there is no Janissary mutiny once the Janissaries have been abolished.
- 事件会送到当事国：迈索尔、阿里帕夏、两西西里、埃及、秘鲁与大清不再空等多年。俄国在这两个开局不再陷入混乱时期。
  Events reach the countries they are about: Mysore, Ali Pasha, the Two Sicilies, Egypt, Peru and the Qing no longer wait for years. Russia no longer falls into the Time of Troubles in these two starts.
- 1821 的希腊“伟大理想”与近代埃及两个局势到 1836 年若无定局，会以“悬而未决”收场，不再宣布没有发生的胜利；1776 的大西洋和约随局势的结局到来；圣索菲亚的钟声也一样，但那时君士坦丁堡须已易手。
  If the Megali Idea and modern Egypt situations of 1821 are still open in 1836, they end undecided instead of announcing a victory that never happened; in 1776 the Treaty of the Atlantic comes with the ending of its situation, and so do the bells of Hagia Sophia if Constantinople has changed hands by then.
- 暹罗、那不勒斯、旁遮普、丹麦、教皇国等国的介绍改为各自开局年份的情形。
  The descriptions of Siam, Naples, the Punjab, Denmark, the Papal States and others fit the year of the start.

#### 1204 与 1205 开局 / The 1204 and 1205 starts

- 有具名统治者在位的国家由 141 个增加到 201 个（1205 开局为 199 个），例如麦加的盖塔达、里加主教阿尔布雷希特和尼泊尔的阿里·末罗；日本、西西里、香槟和也门由幼主加摄政开局，挪威（1204）和匈牙利（1205）也是如此。
  201 countries, up from 141, open with a named ruler (199 in the 1205 start), such as Qatada of Mecca, Bishop Albert of Riga and Ari Malla of Nepal; Japan, Sicily, Champagne and Yemen open with a child and a regent, and so do Norway in 1204 and Hungary in 1205.
- 基辅、吐蕃、占婆和喀什换上当天在位的统治者；东波美拉尼亚也由桑博尔一世在位；1204 还改了大理和米兰，1205 还改了波斯尼亚、乃蛮、阿图瓦、诺夫哥罗德和热那亚。
  Kiev, Tibet, Champa and Kashgar open with the rulers who held power on that day, and so does Pomerelia with Sambor I; so do Dali and Milan in 1204, and Bosnia, the Naiman, Artois, Novgorod and Genoa in 1205.
- 1204 开局：塞浦路斯和耶路撒冷由同一位国王艾默里统治。1205 开局：年幼的于格一世继承塞浦路斯，玛丽亚继承耶路撒冷，两国都由摄政治理。
  1204 start: one king, Aimery, rules both Cyprus and Jerusalem. 1205 start: the young Hugh I has inherited Cyprus and Maria has inherited Jerusalem, each under a regent.
- 明斯特、乌得勒支、列日等 12 个采邑主教区由主教治理；克罗地亚与匈牙利是联合，祖特芬和黑森分别是海尔德兰和图林根的封地；古吉拉特是印度教国家，高棉信奉大乘佛教，德里由艾伯克治理。
  Bishops rule twelve prince-bishoprics, among them Münster, Utrecht and Liège; Croatia is in a union with Hungary, and Zutphen and Hesse are fiefs of Guelders and Thuringia; Gujarat is a Hindu state, the Khmer follow Mahayana Buddhism, and Aibak governs Delhi.
- 1211 年夺取西辽的屈出律，就是开局时的那位乃蛮王子。
  The Kuchlug who seizes Qara Khitai in 1211 is the Naiman prince of the start.

#### 1444、1445 与 1460 开局 / The 1444, 1445 and 1460 starts

- 1445 开局：大明不再在第一年丢掉宝船，船队开局就有六艘宝船旗舰。
  1445 start: Ming no longer loses its treasure ships in the first year, and the fleet starts with six treasure flagships.
- 土木之变的主要人物会活到自己的戏份结束，景泰帝被废后不再当继承人，几件事换了合适的插图。
  The main figures of the Tumu crisis live until their part is over, the Jingtai Emperor is no longer an heir once he has been deposed, and several events have fitting pictures.
- 1460 开局的三棵使命树有了符合该年的标题和文字。
  Three mission trees of the 1460 start have titles and texts that fit the year.
- 诺夫哥罗德和普斯科夫由市民大会推举领袖；图林根改为公国，哈萨与卡提夫一带叫贾卜里，山名氏当主在 1444、1445 年叫持丰；科尔沁、兀良哈三卫、察哈尔等有了十五世纪的介绍。
  Novgorod and Pskov choose their leaders by veche; Thuringia is a duchy, al-Hasa and Qatif belong to the Jabrids, and the head of the Yamana is called Mochitoyo in 1444 and 1445; the Khorchin, the Uriankhai Three Guards, the Chahar and others have fifteenth-century descriptions.
- 1444、1445、1460 和 1644 开局：主教和修道院领地在神圣罗马帝国里列为帝国教长。
  1444, 1445, 1460 and 1644 starts: bishoprics and abbeys are listed as imperial prelates in the Holy Roman Empire.

#### 其他开局 / Other starts

- 361 至 1821 年的多个开局里，一批没有任何建筑的空城镇，有的补上了建筑，有的不再算城镇。
  Several starts from 361 to 1821 had towns without a single building; they either have buildings now or no longer count as towns.
- 1066 开局：达赫拉克、达莫特、恩纳里亚、多贝阿和阿布瓦布回到地图上，伊法特、阿洛迪亚、巴莱和巴格林拿回自己的首都。
  1066 start: Dahlak, Damot, Ennarea, Dobe'a and al-Abwab are back on the map, and Ifat, Alodia, Bale and Baqlin hold their own capitals again.
- 361、395、476 和 532 开局：两河流域的埃德萨重新是市场；在 361 开局，波斯要赢得尤利安局势，需要拿下的也是这座埃德萨。
  361, 395, 476 and 532 starts: the Edessa in Mesopotamia is a market again; in the 361 start this is also the Edessa that Persia must take to win Julian's situation.
- 532 开局：希木叶尔和奥斯特拉西亚的统治者改为基督徒。
  532 start: the rulers of Himyar and Austrasia are Christians.
- 769 和 1205 开局的首日事件只发给有关的国家，对立双方和旁观的邻国各有自己的文字。
  The opening events of the 769 and 1205 starts go only to the countries concerned, with separate texts for each side and for the neighbours who look on.

#### 各开局通用 / All starts

- 六十个左右的特殊兵种要到自己的时代才能招募，1445 年不会再有风帆战列舰和波茨坦掷弹兵；17 个兵种有了结束年份。国民自卫军从 1789 年起才能招募，明朝宝船旗舰到 1500 年为止。
  About sixty special units can be recruited only from their own age, so there are no more ships of the line or Potsdam grenadiers in 1445; 17 units have a last year. The National Guard can be raised from 1789, the Ming treasure flagship until 1500.
- 1644、1776、1821 开局：近百处国名换成当时的名字，例如佐贺、土佐、会津、黑山、海得拉巴、斋浦尔、特拉凡哥尔和萨克森-迈宁根。
  1644, 1776 and 1821 starts: nearly a hundred country names match the date, such as Saga, Tosa, Aizu, Montenegro, Hyderabad, Jaipur, Travancore and Saxe-Meiningen.
- 中国、伊斯兰、西藏与印度的宗教论争事件换上了合乎各自传统的文字。
  Religious debate events in China, the Islamic world, Tibet and India have texts that fit their own traditions.

### v140.3（只实机检查过开局第一天 / only day one checked in game）

#### 1444 开局 / The 1444 start

- 开局时有具名君主、主教或大名在位的国家由 190 个增加到 379 个，例如不来梅的格哈德三世、莫斯巴赫的奥托一世、大内教弘和伊达持宗；另有 10 国由摄政代未亲政的继承人执政，其余国家仍由随机人物统治。
  379 countries, up from 190, now open with a named king, bishop or daimyo, such as Gerhard III of Bremen, Otto I of Mosbach, Ōuchi Norihiro and Date Mochimune; 10 more open with an heir under a regent, and the others still get a random ruler.
- 喀山、大帐汗国、格鲁吉亚、洛林、蒙费拉和马六甲换成当年在位的君主；澜沧、兰纳、勃固、阿达尔、希尔凡和施蒂里亚不再由随机人物统治。
  Kazan, the Great Horde, Georgia, Lorraine, Montferrat and Malacca have the ruler of that year; Lan Xang, Lan Na, Pegu, Adal, Shirvan and Styria no longer get a random one.
- 日本、大越和细川家由幼主加摄政开局，不再由摄政本人当君主；斯波家也由幼主加摄政开局，不再由随机人物统治。约翰八世、穆拉德二世、亨利六世、查理七世等君主有了正确的称号序数。
  Japan, Dai Viet and the Hosokawa clan open with a child and a regent, instead of the regent as ruler; the Shiba clan also opens with a child and a regent, instead of a random ruler. John VIII, Murad II, Henry VI, Charles VII and others carry the right number.
- 272 个地点的归属有变，其中 71 个不再属于任何国家：摩里亚的 12 个奥斯曼地点归拜占庭，莫东、纳夫普利翁、阿尔戈斯和内格罗蓬特归威尼斯，波斯中部归帖木儿，休达归葡萄牙，贝里克与罗克斯堡归英格兰，发罗拉归奥斯曼，培拉特归阿尔巴尼亚；纳瓦拉、普斯科夫和博洛尼亚拥有自己的首都。
  The ownership of 272 locations has changed, and 71 of them no longer belong to any country: 12 Ottoman locations in the Morea are Byzantine, Modon, Nafplio, Argos and Negroponte Venetian, central Persia Timurid, Ceuta Portuguese, Berwick and Roxburgh English, Vlorë Ottoman and Berat Albanian; Navarre, Pskov and Bologna own their capitals.
- 40 个主教国与修道院国由君主制改为神权制，35 个自由市、瑞士州等改为共和制；另有 55 个国家由部落制改为君主制，例如贝宁、奥约、卢旺达和达荷美。去掉当时并不存在的奇里乞亚、穆苏努里、卡西姆、维滕贝格和莱比锡。
  40 prince-bishoprics and abbeys are theocracies instead of monarchies, and 35 free cities, Swiss cantons and others are republics; another 55 countries, such as Benin, Oyo, Rwanda and Dahomey, are monarchies instead of tribes. Cilicia, the Musunuri, Qasim, Wittenberg and Leipzig, which did not exist at the time, are gone.
- 金玺诏书生效，天朝体系有了法律；格鲁吉亚、亚美尼亚和亚历山大里亚有自己的牧首区；朝鲜奉三教；图林根由萨克森的威廉三世统治；苏格兰首都为爱丁堡；圣人名单里的 16 位圣人恢复。
  The Golden Bull is in force and the Middle Kingdom has its laws; Georgia, Armenia and Alexandria have patriarchates of their own; Korea follows Sanjiao; William III of Saxony rules Thuringia; Scotland's capital is Edinburgh; the 16 saints on the list are back.
- 君士坦丁堡围城的局势从 1451 年起才出现，此前 1444 年就会出现；围城事件要等拜占庭与奥斯曼交战。
  The situation on the siege of Constantinople now waits until 1451 instead of 1444, and the siege events wait for a war between Byzantium and the Ottomans.

#### 架空开局 / The What-If starts

- 1445 开局改名为“洋海大明与日落彼岸”，内容重做：大明没有拆散郑和的船队，开局就有六艘宝船；旧港仍是大明的宣慰司；古里是独立国家；满剌加、苏木都剌、古里和霍尔木兹有大明商馆。除古里外，疆域与 1444 开局相同。
  The 1445 start is now called “Ocean-Going Ming & the Sunset Shore” and has new content: the Ming never broke up Zheng He's fleet and open with six treasure ships; Old Harbour (Palembang) is still a Ming commission; Calicut is a country of its own; Ming trade offices stand in Malacca, Samudera, Calicut and Hormuz. Apart from Calicut, the borders are those of the 1444 start.
- 1445 开局：新增 19 个事件，讲述船队的去留、北方的也先、旧港的继承、第二次渡过东边大洋，以及阿兹特克与印加的应对。
  1445 start: 19 new events on the future of the fleet, Esen in the north, the succession at Old Harbour, a second crossing of the eastern ocean, and how the Aztecs and the Inca answer.
- 1445 开局：阿兹特克与印加不再一开局就知道欧洲，两国因一艘漂来的明船而结盟。47 国有了这个开局专属的介绍；普通 1444 开局不再在 1445 年显示它们。
  1445 start: the Aztecs and the Inca no longer know Europe from day one; a drifting Ming ship has made them allies. 47 countries have descriptions written for this start, and the ordinary 1444 start no longer shows them during 1445.
- 1445 开局不再把土木之变、皇帝被俘和北京保卫战当作固定剧情，北方边镇有自己的结局。
  The 1445 start no longer tells the Tumu crisis, the captured emperor and the defence of Beijing as fixed events; the northern garrisons have an ending of their own.
- 1460 开局有了自己的 1460 年 5 月地图，与 1444 开局有 386 个地点归属不同：塞尔维亚和雅典归奥斯曼，诺曼底与加斯科涅归法兰西，但泽与托伦归波兰，波斯中西部归黑羊。
  The 1460 start has its own map of May 1460, with 386 locations owned differently from the 1444 start: Serbia and Athens are Ottoman, Normandy and Gascony French, Danzig and Thorn Polish, and central and western Persia belongs to the Qara Qoyunlu.
- 1460 开局：有具名君主在位的国家由 173 个增加到 365 个；5 支军队不再由已故的将领带领；新增 15 国介绍。
  1460 start: 365 countries, up from 173, open with a named ruler; five armies are no longer led by generals who were dead by then; 15 countries have a new description.
- 1460 开局的首日事件只发给相关的 13 国：拜占庭、奥斯曼、威尼斯、热那亚、卡斯蒂利亚、葡萄牙、阿拉贡、匈牙利、波兰、阿尔巴尼亚、特拉比松、医院骑士团和教皇国；拜占庭、奥斯曼、海上强国和陆上盟友各有自己的文字与选项。
  The opening event of the 1460 start goes only to the 13 countries concerned: Byzantium, the Ottomans, Venice, Genoa, Castile, Portugal, Aragon, Hungary, Poland, Albania, Trebizond, the Knights and the Papal States; Byzantium, the Ottomans, the sea powers and the land allies each have their own text and choices.
- 1460 开局：瓦拉几亚只是奥斯曼的附庸，不再同时与匈牙利结盟；瓦尔纳、土木之变和 1453 年围城的旧故事不再重演，围城的局势也不再出现。
  1460 start: Wallachia is only an Ottoman vassal and no longer allied with Hungary at the same time; the stories of Varna, Tumu and the siege of 1453 no longer play out a second time, and the siege situation does not appear.
- 1460 开局：去掉四桩配偶已经去世的婚姻；普法尔茨的弗里德里希一世有了父亲路德维希三世。
  1460 start: four marriages with a spouse who had already died are gone, and Frederick I of the Palatinate now has his father, Louis III.
- 1205 开局：拉丁帝国从第一天起与法兰西、教皇国结盟。769 开局：东罗马从第一天起与法兰克、教皇国结盟；法兰克和大唐不再与遭东罗马进攻的阿拔斯王朝结盟。
  1205 start: the Latin Empire is allied with France and the Papal States from day one. 769 start: Byzantium is allied with the Franks and the Papal States from day one, and the Franks and Tang China are no longer allied with the Abbasids, whom Byzantium is attacking.

#### 土木之变 / The Tumu crisis

- 新增 18 个事件，从 1449 年前后的贡马之争讲到 1457 年的夺门之变。明朝决定皇帝亲征还是坐镇北京、怎样回师；战败被俘后可以立郕王为景泰帝，也可以赎回皇帝；此后是北京保卫战、太上皇归来和夺门之变：夺门成功则旧帝复位，失败则景泰帝保住皇位。
  18 new events run from the quarrel over tribute horses around 1449 to the coup of 1457. Ming decides whether the emperor takes the field or stays in Beijing, and how he comes home; if he is captured, it can enthrone the Jingtai Emperor or buy the captive back. Then come the defence of Beijing, the return of the old emperor and the coup: if it succeeds, the old emperor takes the throne again; if it fails, the Jingtai Emperor keeps it.
- 瓦剌有自己的选择：是否南下、是否挟持皇帝进军北京、何时放还。原先重复讲述同一场战事的旧事件不再出现；局势“大明土木堡危机与九边重镇”改名为“瓦剌风暴与九边重镇”。
  The Oirats make their own choices: whether to ride south, whether to march on Beijing with the captive, and when to release him. Older events that told the same campaign again no longer appear; the situation “The Nine Garrisons & Oirat Storm” has a new Chinese name, while the English one is unchanged.
- 瓦剌每年决定一次是送还被俘的皇帝还是继续扣留，交战期间不议归还；明朝失去北京后，不再出现南宫与夺门的事件。
  The Oirats decide once a year whether to send the captive emperor home or keep him, and not in wartime; once Ming loses Beijing, the Southern Palace and coup events no longer appear.

#### 1337 开局 / The 1337 start

- 黑死病、红巾军、金玺诏书、库里科沃等故事不再提前多年出现。
  Stories such as the Black Death, the Red Turbans, the Golden Bull and Kulikovo no longer come up years too early.

#### 事件与脚本 / Events and scripts

- 古典晚期开局：匈人、渡过莱茵河、克洛维受洗、查理加冕等事件改在对应的年份出现；“五大牧首区大公会议”局势改为 449–475 年；长安、埃德萨和达拉改到正确的位置，相关成就与任务随之改正。
  Late Antiquity starts: the Huns, the crossing of the Rhine, the baptism of Clovis, the coronation of Charlemagne and others come in their own years; the situation “Pre-1054 Ecumenical Church Councils” now covers 449–475; Chang'an, Edessa and Dara are in their proper places, and the achievements and missions that use them follow.
- 395 开局：埃提乌斯和崔浩是有出生年份的孩子，会随年龄成长。
  395 start: Aetius and Cui Hao are children with proper birth dates and grow up over time.
- 1644 开局：斐迪南三世的妻子是西班牙的玛丽亚·安娜；荷兰执政和沙皇米哈伊尔也有了各自的妻子。
  1644 start: Ferdinand III is married to Maria Anna of Spain; the Dutch stadtholder and Tsar Michael now have their wives.
- 867 开局：诺夫哥罗德与波希米亚以斯拉夫多神教开局。
  867 start: Novgorod and Bohemia begin as Slavic pagan realms.
- 361、476、532、1644、1776、1821 开局删去一批重复人物，例如慕容垂、克洛维、陈庆之、克伦威尔、郑成功和梅特涅；1644 年蒂罗尔由克劳迪娅·德·美第奇摄政。各开局仍有一些重复人物，留待以后处理。
  Many duplicate characters removed from the 361, 476, 532, 1644, 1776 and 1821 starts, such as Murong Chui, Clovis, Chen Qingzhi, Cromwell, Koxinga and Metternich; Claudia de' Medici governs Tyrol as regent in 1644. Some duplicates remain, in these starts too, and are left for later.
- 1776 开局：法国大革命只讲一次；拒绝的战争不再自动爆发，不让波拿巴掌权时，共和国有自己的结局。路易斯安那购地和 1783 年巴黎和约会转交土地。清朝能遇到鸦片战争、太平天国与自强运动。
  1776 start: the French Revolution is told once; wars you refuse no longer start by themselves, and the Republic has its own ending when Bonaparte is kept from power. The Louisiana Purchase and the 1783 Peace of Paris transfer land. The Qing can meet the Opium War, the Taiping rising and the Self-Strengthening movement.
- 第四罗马：宗教会议的事件线不再只出现第一件就中断，与斯巴达尼亚结盟后故事会继续；西进要看实际推进；与文兰的双冠盟约在你提出之后才缔结。
  Fourth Rome: the church council story no longer stops after its first event, and the story with Spartania goes on after your alliance; the way west follows your real progress; the Dual Crown with Vinland is sealed only after you propose it.
- 奥斯曼要在拿下君士坦丁堡之后才得到“罗马皇帝”的加成；总督辖区的按钮与实际范围一致，埃及归入北非辖区。
  The Ottomans get the Kayser-i Rum bonus only once Constantinople is theirs; viceroyalty buttons match the lands they cover, and Egypt belongs to the North African viceroyalty.
- 波斯与帖木儿：在相关事件里拒绝人选或新娘时，不再误伤自己的君主。
  Persia and the Timurids: turning down a nominee or a bride in the events concerned no longer harms your own ruler.

### v140.2（只实机检查过开局第一天 / only day one checked in game）

全部 18 个开局（含 4 个“如果”开局）都在游戏里载入并检查过第一天，查出的主要问题已修正；第一天以后的进程、事件和决议未实机复测。
All 18 starts (the 4 What-If starts included) were loaded in game and checked on day one, and the main faults found were fixed; later play, events and decisions have not been re-tested in game.

- 修复大量事件链中断（后续事件过早触发而丢失，或发给了不相干的国家）；1444 与 1776 开局的世界大事改由对应国家收到，并按年代先后排列。
  Many broken event chains repaired (follow-up events came too early and were lost, or went to the wrong country); world events of the 1444 and 1776 starts now reach the country they are about, in date order.
- 从鲜卑到女真、满洲的民族演变与突厥西迁等 10 个事件可以触发了；较早建成“第四罗马”后，会议、西进与奥林匹克事件会随之展开。
  Ten events on the shaping of peoples, from the Xianbei to the Jurchen and Manchu and the Turkic migration west, can fire; synod, westward and Olympic events follow an early founding of the Fourth Rome.
- 14 世纪的人物事件不再出现在 1444 年以后的开局；局势“南北朝”及北魏迁都等事件改为从 476 年起，不再出现在 361、395 年。
  Events about 14th-century figures no longer appear in starts from 1444 on; the Northern and Southern China situation and its Northern Wei events now begin in 476, no longer in 361 or 395.
- 1644 开局：法国、勃兰登堡和俄国的三个决议会在对应年份出现，此前从不出现。
  1644 start: three decisions for France, Brandenburg and Russia that never appeared become available in their intended years.
- 只启用编年史、不启用主模组时，国名不再都带“行中书省”。不支持这样使用，请同时启用主模组。
  With only Chronicles enabled and no main mod, country names no longer all carry the suffix "行中书省" (Branch Secretariat). This setup is not supported; enable the main mod as well.
- 1444 开局及“如果”1444、1460 开局：波兰与匈牙利之间的 12 块空地归还波兰、摩尔达维亚和瓦拉几亚，并补上挪威、阿尔卑斯、加泰罗尼亚、格鲁吉亚等地的 30 块空地。361、395、476、532、768（含“如果”）、1644、1776、1821 开局也补上巴尔干、北非、阿尔卑斯和拉普兰等处漏掉归属的地块。
  1444, What-If 1444 and What-If 1460 starts: the 12 empty locations between Poland and Hungary belong to Poland, Moldavia and Wallachia, and 30 more in Norway, the Alps, Catalonia, Georgia and elsewhere have owners. Missing owners in the Balkans, North Africa, the Alps and Lapland are also filled in for 361, 395, 476, 532, 768 (and its What-If), 1644, 1776 and 1821.
- “如果”769、1205、1460 开局：东罗马对阿拔斯、拉丁帝国对罗姆、匈牙利对奥斯曼的战争现在从第一天就在进行；以前介绍里写了，但因写法错误没有建立。
  What-If 769, 1205 and 1460 starts: the wars of Byzantium against the Abbasids, the Latin Empire against Rûm and Hungary against the Ottomans are now under way on day one; the descriptions named them, but a syntax fault kept them from being created.
- 四个“如果”开局（1460、769、1205、1445）的介绍重写，只写开局时真正有的国家、同盟和战争；1444、1644 开局文字里的旧年份改正。
  The four What-If starts (1460, 769, 1205, 1445) have new descriptions that only name countries, alliances and wars that are really there; outdated years in the 1444 and 1644 texts corrected.
- 重画开局界面的 20 面旗帜（高丽、朝鲜、奥斯曼、埃及、希腊、墨西哥、美国、西班牙、阿富汗、哈萨克、阿曼、关宁军），1066 年高丽在地图上用黄地凤旗，1821 年希腊用白地蓝十字旗。哈萨克与关宁军没有可靠记载，用的是合乎时代的普通旗帜；阿富汗旗依据较少。
  20 start-screen flags redrawn (Goryeo, Joseon, the Ottomans, Egypt, Greece, Mexico, the United States, Spain, Afghanistan, the Kazakhs, Oman and the Guanning army); on the map Goryeo flies a yellow phoenix flag in 1066 and Greece a blue cross on white in 1821. No reliable record exists for the Kazakhs and the Guanning army, so they use plain banners that suit the period; the Afghan flag rests on thin evidence.
- 1444 与“如果”1460 开局的封面和一张加载图里，圣索菲亚大教堂旁不再出现宣礼塔；新增 2 张加载图（476 年的拉文纳、“如果”1204 年）。
  Hagia Sophia no longer has minarets on the covers of the 1444 and What-If 1460 starts and in one loading screen; 2 new loading screens (Ravenna in 476, What-If 1204).
- 1204 开局的金章宗显示本名“璟”；改正靖康年份、昭显世子、英格兰内战时间等史实和译名错误。
  The Jin emperor Zhangzong shows his own name, Jing (璟), in the 1204 start; several historical and naming errors corrected, such as the length of the English Civil War.
- 1644 开局：104 个国家的国教按 1644 年 4 月改正（瑞典、丹麦为路德宗，勃兰登堡、苏格兰为加尔文宗，英格兰为圣公宗，朝鲜为三教等），19 处地方的居民信仰随之改正；于利希、贝格归信天主教的诺伊堡公爵，哈尔伯施塔特、明登、卡明尚未归勃兰登堡，不来梅、费尔登仍在丹麦一方，普法尔茨的选帝侯席位已转给巴伐利亚；朝鲜、德川幕府、大清第一天就显示各自国名。
  1644 start: the state religion of 104 countries follows April 1644 (Sweden and Denmark Lutheran, Brandenburg and Scotland Calvinist, England Anglican, Joseon Sanjiao, and others), and so do the people of 19 places; Jülich and Berg belong to the Catholic duke of Neuburg, Halberstadt, Minden and Cammin are not yet Brandenburg's, Bremen and Verden stand with Denmark, and the Palatine electoral vote has passed to Bavaria; Joseon, the Tokugawa Shogunate and the Great Qing show their names from day one.
- 1444 开局及“如果”1444、1460 开局：每个开局删去 35 份重复人物（如朱斯蒂尼亚尼、诺塔拉斯、斯弗兰齐斯、普莱松），军队由留下的那一份统领；特莱姆森战争警告、艾登劫掠、佛罗伦萨公会议、瓦尔纳十字军这四件旧事不再误入这些开局（其余十四、十五世纪初的旧事件仍会逐年补发，留待下一版处理），1446 年以后的开局不再出现创制训民正音的事件；1444 年的君士坦丁堡牧首为格里高利三世。
  1444, What-If 1444 and What-If 1460 starts: 35 duplicate characters removed from each (such as Giustiniani, Notaras, Sphrantzes and Plethon), their armies led by the one who stays; four matters of the past (the Tlemcen war alert, the Aydin raids, the Council of Florence, the Varna crusade) no longer come up in these starts (other events of the 14th and early 15th century still arrive year by year; that is left for the next version), and the creation of Hangul no longer comes up in starts from 1446 on; Gregory III is Patriarch of Constantinople in 1444.
- 867、1066 开局：不再由当时尚未出生的人物当君主；867 至 1205 年的开局里，马库里亚是信奉基督合性派的王国；1204、1205 年的萨克森与不伦瑞克信奉天主教；1066 年改正八个部落国名，条顿和奥地利不再作为没有政体的国家出现。
  867 and 1066 starts: countries are no longer ruled by people who were not yet born; Makuria is a Miaphysite Christian kingdom in the starts from 867 to 1205; Saxony and Brunswick are Catholic in 1204 and 1205; eight tribal names corrected in 1066, where the Teutonic Order and Austria no longer exist as countries without a government.
- 361、532 开局：已在进行的战争里，附庸会随宗主参战。1337 年以外的开局，只要正统大公教会的东罗马控制君士坦丁堡，当地牧首就会坐上五大牧首区的席位。
  361 and 532 starts: subjects take part in the wars already under way. In starts other than 1337, the Patriarch of Constantinople takes his seat in the pentarchy when an Orthodox Eastern Rome holds the city.

### v140.0–v140.1（未实机复测 / not re-tested in game）

以下改动未实机复测（只做了离线检查，没有启动游戏）。
The changes below have not been re-tested in game (offline checks only; the game was not started).

- v140.1：1644 开局按 1644 年 4 月的局面调整君主、继承人与配偶，补写本年代国家简介与一组 1644 年后的事件；黑森-卡塞尔与曼托瓦由幼主的母亲摄政。
  v140.1: the 1644 start's rulers, heirs and consorts follow the situation of April 1644, with new country descriptions and a set of events after 1644; Hesse-Kassel and Mantua start under the regency of the young rulers' mothers.
- v140.1：867 开局补写 25 国简介与一组事件；1066 开局补写 25 国简介与一组事件，补齐多位继承人。
  v140.1: 25 new country descriptions and a set of events for the 867 start; 25 new country descriptions and a set of events for the 1066 start, with several heirs added.
- v140.1：1444 开局与“如果”1444、1460 开局修正君主、继承人、配偶与摄政，“如果”开局（768、1204、1444、1460）补写国家简介（1444 年卡斯蒂利亚王后为阿拉贡的玛丽亚，1460 年教宗以教名“庇护”显示）；532、632、768 开局补写简介与事件；1776、1821 开局修正继承与人物。
  v140.1: the 1444, What-If 1444 and What-If 1460 starts get corrected rulers, heirs, consorts and regencies, and the What-If starts (768, 1204, 1444, 1460) get new country descriptions (Maria of Aragon is queen of Castile in 1444, the pope shows under his papal name, Pius, in 1460); new descriptions and events for 532, 632 and 768; corrected successions and characters for 1776 and 1821.
- v140.1：事件文字不再把事件之后才发生的结局写成既成事实；新写的开局简介（532 除外）只在开局当年和次年显示。
  v140.1: event texts no longer state outcomes that came after the event as settled fact; the new start descriptions (except 532) show only in the start year and the year after.
- v140.1：532 开局改为 532 年 6 月 16 日，即北魏孝武帝元修即位之后；当年 1 月的尼卡暴动作为已平定的背景，东罗马在这个开局里不再经历它（更早的开局玩到 532 年仍会发生）。
  v140.1: the 532 start moves to 16 June 532, just after Emperor Xiaowu (Yuan Xiu) of Northern Wei took the throne; the Nika riots of that January are background already put down, so the Eastern Romans no longer go through them in this start (earlier starts that reach 532 still have them).
- v140.1：14 个专为 1204 开局（含“如果”1204）或 1776 开局编写的每月、每年检查（蒙古与中亚剧情、开局人物的继位与族谱、国力与国库保护）改为只在本开局运行，从更早的开局玩到这些年代时不再运行。
  v140.1: 14 monthly and yearly checks written for the 1204 start (What-If 1204 included) or the 1776 start (the Mongol and Central Asian storylines, successions and family trees of the start characters, strength and treasury safeguards) now run only in that start, no longer in games that reach those years from an earlier start.
- v140.0：开局剧本国名由开局效果赋予并按各自时限到期；修正等级与头衔、重复的中文姓氏；1648 失效内容迁移或删除；768 时代范围不再延伸到 867。
  v140.0: start-screen country names are applied by the start effect and expire on their own dates; ranks and titles and doubled Chinese surnames fixed; dead 1648 content moved or removed; the 768 era range no longer reaches 867.

### v139.8

- 1821 开局越南的国名改为“越南阮朝帝国”：v139.7 只改了形容词与文字，国名仍是无等级词的“大越”。国名等级词改按这个全称的标记判断，不再按 1802–1900 年份，其他开局走到 1802 年后的“大越”也保留等级词。
  At the 1821 start Viet Nam is now named Empire of Viet Nam (越南阮朝帝国); v139.7 only changed the adjective and texts, and the country still showed Dai Viet with no rank word. The rank-word rule now follows the mark that comes with this full title instead of the years 1802–1900, so Dai Viet in other starts keeps its rank word after 1802.
- 1644 开局大明新增本年代国家简介（崇祯在位、大顺军逼近北京），此前显示的是 1648 年南明永历朝廷的简介。
  Ming at the 1644 start gets its own country description (the Chongzhen Emperor on the throne, the Shun armies closing on Beijing); it used to show the 1648 Southern Ming text.

### v139.7

- 1066 年 ZMF（吐鲁番、别失八里一带）改为“西州回鹘”（v139.6 误作晚了约 600 年的“准噶尔”）。
  1066 ZMF (around Turfan and Beshbalik) is now Qocho Uyghurs (西州回鹘); v139.6 called it Dzungaria, a name about 600 years too late.
- 1821 年越南的形容词、开局大厅文字与国家简介统一为“越南”，不再用 1839 年才启用的“大南”。
  Viet Nam's 1821 adjective, start-screen text and country description now say Viet Nam instead of Dai Nam, a name only adopted in 1839.
- 修正一批人物名字重复显示姓氏的问题，如李儇（后来的唐僖宗）此前显示为“李李儇”；并未覆盖全部人物，以“某氏”为王朝名的部分中文人名仍会重复姓氏。
  Fixed doubled surnames for a batch of characters, such as Li Xuan (the future Emperor Xizong), who showed as Li Li Xuan; not every character is covered, and some Chinese names whose dynasty is a clan name still repeat the surname in Chinese.
- 修正部分国名里重复的等级词，如“大大唐帝国”改为“大唐帝国”、“皮亚斯特波兰公国王国”改为“皮亚斯特波兰公国”、1776 年“爱尔兰王国王国”改为“爱尔兰王国”。
  Fixed doubled rank words in some Chinese country names (大唐帝国, 皮亚斯特波兰公国 and the 1776 爱尔兰王国 no longer get a second rank word); the 1776 Kingdom of Ireland name is fixed in English too.
- 867 与 1066 开局的国家简介不再借用其他年代的文字（867 年唐、阿拔斯、拜占庭等不再显示 768 年简介，1066 年西夏、吐蕃、库曼不再显示 1204 年简介），867 年埃塞俄比亚补写本年代简介。
  867 and 1066 country descriptions no longer borrow other eras' texts (867 Tang, the Abbasids, Byzantium and others showed their 768 text, 1066 Western Xia, Tibet and the Cumans their 1204 text); 867 Ethiopia gets its own description.
- AI 拿破仑法国的天然疆界在 1813 年前受到保护：新增吕内维尔（1801）、普雷斯堡（1805）、提尔西特（1807）、美泉宫（1809）四个和约节点，了结法国未占上风的对奥、普、俄战争；吕内维尔时法国持有的本土、比利时与莱茵河左岸等地，和平时若被 AI 国家占有会交还法国。只对 AI 生效，不涉及玩家的战争与领土。
  AI Napoleonic France's natural frontiers are protected until 1813: four new treaty checkpoints (Lunéville 1801, Pressburg 1805, Tilsit 1807, Schönbrunn 1809) settle AI wars with Austria, Prussia and Russia that France is not clearly winning, and land France held at Lunéville (France proper, Belgium, the Rhine's left bank and more) returns to France if an AI country holds it in peacetime. AI only; player wars and land are never touched.
- 1789–1815 年的 AI 旗舰国家（法、奥、普、俄、英等）战局不利时，不再被“拒绝议和”状态锁在战争里。
  AI flagship countries of 1789–1815 (France, Austria, Prussia, Russia, Britain and others) are no longer locked out of peace talks while losing a war.
- 修正 1644 年郑芝龙的无效文化设置（此前会产生载入报错）。
  Fixed an invalid culture on Zheng Zhilong in 1644 (it caused a load error).

### v139.6

- 全 18 个开局的国名、王朝与人物译名修正 110 余处（867 年君主的王朝名不再显示内部 ID，补齐贝格霍与基奥贾，修正 1776 年沃伦·黑斯廷斯与 1821 年德川家齐，以及 395 后燕、532 高欢、632 营州与凉州都督府、1644 新格拉纳达王国、1821 匈牙利王国等时代称谓）。
  110+ fixes to country, dynasty and character names across all 18 starts (867 rulers no longer show internal dynasty IDs, Begho and Chioggia added, Warren Hastings in 1776 and Tokugawa Ienari in 1821 fixed, plus era-correct names such as Later Yan in 395, Gao Huan's Hebei command in 532, the Yingzhou and Liangzhou commands in 632, the Kingdom of New Granada in 1644, and the Kingdom of Hungary in 1821).
- 9 组旗舰事件与局势的史实和中英文案修订 131 处（史实 71、译文 14、润色 46）：法国大革命与拿破仑、1644 甲申、867 与 1066 旗舰、开局链与各时代的历史转折点。
  131 revisions to the facts and the Chinese and English text of 9 flagship event and situation sets (71 factual, 14 translation, 46 wording): the French Revolution and Napoleon, 1644, the 867 and 1066 flagships, the start-date openings and turning points of every era.

### 编年史美术 / Chronicles art

- 新增 14 幅单位插画（各配遮罩）、278 张事件配图（1648 系列 71、1776 系列 94、1821 系列 113），更新 7 张开局封面，另有 54 张配图转码或换新。
  14 new unit illustrations (each with a mask), 278 new event pictures (71 for the 1648 set, 94 for 1776, 113 for 1821), 7 updated start-screen covers, and 54 other pictures re-encoded or replaced.

## 实机情况 / Test status

- 实机情况：v140.3 的全部 18 个开局都已实机载入并检查过第一天；第一天以后的进程、事件和决议，v139.8 以来的改动都未实机复测。
  Test status: All 18 starts of v140.3 were loaded in game and checked on day one; for later play, events and decisions, the changes since v139.8 have not been re-tested in game.
- 实机情况：v139.7 内容于 2026-12-18 实机复测（1776–1815 主线与 867、1066、1644、1821 开局）；v139.8 的两项修正未实机复测。复测用 EU5 1.4.10 与主模组 + 编年史 + Glorp UI，另用加入国家命运深度整合包（3845632867，排在编年史之后）的播放集复查国名。
  Tested in game: v139.7 was re-tested in game on 2026-12-18 (the 1776–1815 main line and the 867, 1066, 1644 and 1821 starts); the two v139.8 fixes have not been re-tested in game. The re-test used EU5 1.4.10 with the main mod, Chronicles and Glorp UI, plus a playset with National Destinies Deep Integration (3845632867, after Chronicles) for the country names.
- 1776 观察局跑到 1815 年：法国疆域没有再崩溃（v139.6 曾在 1809 年失去大片本土），1802 年执政、1805 年称帝，吕内维尔、普雷斯堡、提尔西特、美泉宫四个和约节点都已触发；莱茵河左岸的科隆、美因茨等地仍是独立小邦；“战局不利可议和”一项没有遇到对应的战争，未直接观察到。
  A 1776 observer game ran to 1815: France no longer collapsed (v139.6 lost much of its heartland in 1809), the consulate came in 1802 and the empire in 1805, and all four treaty checkpoints (Lunéville, Pressburg, Tilsit, Schönbrunn) fired; Cologne, Mainz and other Rhine left-bank lands stayed independent minors; peace while losing was not observed because no such war came up.
- 四张东地中海事件插图来自 RICE（Regional Immersion & Cultural Enrichment，创意工坊 2273832430），按其说明署名使用；其他外来图片的来源见 `third_party/`。
  Four Eastern Mediterranean event pictures come from RICE (Regional Immersion & Cultural Enrichment, Workshop 2273832430) and are used with credit as its page asks; sources of other borrowed pictures are listed in `third_party/`.
- 已核对：1776 年爱尔兰王国；867 年大唐帝国、李儇的名字，唐、阿拔斯与埃塞俄比亚的 867 年简介；1066 年西州回鹘王国、皮亚斯特波兰公国等国名只有一个等级词，西夏、吐蕃简介与萨利安罗马帝国；1644 年郑芝龙的名字与文化；1821 年越南的开局文字与德川家齐。国家命运排在编年史之后时，1066 年国名同样只有一个等级词。
  Checked: the 1776 Kingdom of Ireland; in 867 大唐帝国, Li Xuan's name and the 867 descriptions of Tang, the Abbasids and Ethiopia; in 1066 a single rank word on 西州回鹘王国, 皮亚斯特波兰公国 and others, the Western Xia and Tibet descriptions and the Salian Roman Empire; Zheng Zhilong's name and culture in 1644; the 1821 Viet Nam start texts and Tokugawa Ienari. With National Destinies after Chronicles, the 1066 names also kept a single rank word.
- 同一轮发现 1821 越南国名仍是“大越”、1644 大明显示 1648 年简介，已在 v139.8 修正，尚未复测。
  Found in the same test and fixed in v139.8, not yet re-tested: Viet Nam still named Dai Viet in 1821, and Ming showing its 1648 description in 1644.
- 未实机复测：v140.0 与 v140.1 的全部改动（只做了离线检查）。
  Not yet re-tested in game: all v140.0 and v140.1 changes (offline checks only).
- 未实机复测：v139.8 的两项修正；867 与 1066 两个改名决议的提示框；361 拓跋寔的英文名；1644 甲申局势文字；532、632 及其他开局；新单位插画与新事件图在游戏里的显示；地图包、国家命运兼容桥（3845632818）与官方交响原声子模组（3846593343）的搭配。
  Not yet re-tested in game: the two v139.8 fixes; the tooltips of the two 867 and 1066 renaming decisions; Tuoba Shi's English name in 361; the 1644 Jiashen situation text; the 532, 632 and other starts; the new unit illustrations and event pictures in game; the map styles, the ND Compat Bridge (3845632818) and the Soundtrack submod (3846593343) with this version.

## 许可与致谢 / Licence and thanks

- 收录并增补 Descriptions Expanded（创意工坊 3838927963）的描述文本，按 CC BY-SA 4.0 许可发布，署名与许可见 `third_party/descriptions_expanded/`。
  Includes and extends description texts from Descriptions Expanded (Workshop 3838927963) under CC BY-SA 4.0; credits and licence in `third_party/descriptions_expanded/`.
- 制作：寐夜空灵、miscos330 / Made by: 寐夜空灵, miscos330
