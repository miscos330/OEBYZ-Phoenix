# 凤凰计划 Project Phoenix — v140.2（EU5 1.4.10）

- 适配 / Built for: Europa Universalis V 1.4.10「Río Salado」（官方 DLC 全开 / official DLC enabled）
- 不兼容旧存档，请新开一局。/ Not compatible with old saves; please start a new game.
- 加载顺序：主模组（最前）→ 全时代编年史 → 国家命运二选一（3845632867 与 3845632818 不能同时启用）→ 地图主题（最多选 1）→ Glorp UI 兼容桥接（最后）。
  Load order: main mod (first) -> Chronicles -> National Destinies, pick one (3845632867 or 3845632818, never both) -> one map style at most -> Glorp UI bridge (last).
- 下面“全时代编年史中的修正”一节的内容需要全时代编年史（3844848618），只启用主模组不会生效。
  The changes listed under “Fixes in Chronicles” need Chronicles (3844848618); they take effect only with Chronicles enabled.

## 主模组本包的改动 / Changes in this package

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

- 实机情况：v139.7 内容于 2026-12-18 实机复测（1776–1815 主线与 867、1066、1644、1821 开局）；v139.8 的两项修正未实机复测。复测用 EU5 1.4.10 与主模组 + 编年史 + Glorp UI，另用加入国家命运深度整合包（3845632867，排在编年史之后）的播放集复查国名。
  Tested in game: v139.7 was re-tested in game on 2026-12-18 (the 1776–1815 main line and the 867, 1066, 1644 and 1821 starts); the two v139.8 fixes have not been re-tested in game. The re-test used EU5 1.4.10 with the main mod, Chronicles and Glorp UI, plus a playset with National Destinies Deep Integration (3845632867, after Chronicles) for the country names.
- 1776 观察局跑到 1815 年：法国疆域没有再崩溃（v139.6 曾在 1809 年失去大片本土），1802 年执政、1805 年称帝，吕内维尔、普雷斯堡、提尔西特、美泉宫四个和约节点都已触发；莱茵河左岸的科隆、美因茨等地仍是独立小邦；“战局不利可议和”一项没有遇到对应的战争，未直接观察到。
  A 1776 observer game ran to 1815: France no longer collapsed (v139.6 lost much of its heartland in 1809), the consulate came in 1802 and the empire in 1805, and all four treaty checkpoints (Lunéville, Pressburg, Tilsit, Schönbrunn) fired; Cologne, Mainz and other Rhine left-bank lands stayed independent minors; peace while losing was not observed because no such war came up.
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
