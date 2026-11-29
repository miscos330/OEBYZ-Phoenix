# 凤凰计划更新日志 / Project Phoenix Changelog

## v120.4（2026-11-29）

适配 EU5 1.4.9 ｜ 合并 v101–v120.4 研发波次 ｜ **不兼容旧版本存档，请新开一局**

### 一、剧本与内容（v101–v111，编年史为主）
- 书签扩展为 16 个开局：361–1821 的 12 个历史开局，加 4 个独立架空剧本（1460 第四罗马、769 双罗马、1205 永恒拉丁与蒙古风暴、1445 郑和远航与日落入侵）。
- 反 IMBA 平衡回调、4 场帝国灾难、3 档难度规则、146 个以上时代与局势事件、539 位历史人物 3D 肖像。
- 蒙古全球分封：18 个行中书省与海外兀鲁思（M6A–M6R），三阶行省集权；附庸不再私自吞并土地。

### 二、全局机制（v112–v118）
- 决议面板瘦身：81 条只属于特定国家或地区的编年史决议加上国家、文化、地区门槛，其他国家不再看到。
- 宏观经济：大帝国四档财政过载、货币与关税法典、4 项财政内阁行动、3 项阶层特许、12 个经济事件。
- 宿敌 AI 与反霸权：人类玩家扩张过快时，邻近 AI 大国会组织遏制同盟，附 10 个遏制事件，以及可调强度的开关决议。
- 和平期内政：6 项政体改革（君主、共和、神权、游牧）、5 项王权与阶层契约、18 个内政事件。
- 战争后勤与海外：4 项军事与海军内阁行动；14 个补给、冬季围城、坑道、私掠、护航与海外总督事件。
- 6 个薄弱地区（印度、东南亚、波斯与高加索、非洲、美洲、北欧东欧）共 18 个事件和 6 个地标决议；4 个架空剧本各加一条 4 幕剧情弧。
- 清理大量启动、载入与运行期的脚本报错（远征港口、古典晚期科技树、文化图像、1204 剧本初始数据等）。

### 三、动态战争与主要 AI（v120.1–v120.3）
- 修正动态战争的战分刻度：只占一座城或只占首都不会再让对方立刻投降；决胜投降需要开战满 6 个月，并达到全阵营战分门槛。
- 要塞坚守：省内还有未陷落的敌方要塞时，不会免费整省易主。
- 主要 AI 加强：各剧本大国按阶段设定扩张目标和战区走廊；兵力明显处于劣势或多线作战时不再自杀式宣战；破产或人力枯竭时休整。
- 1205 蒙古：游牧万户附庸改为只能通过脚本或由玩家建立，小汗国不能再把大蒙古收为附庸；1204–1259 年间农耕国不会闪击大蒙古的草原本部。大蒙古（含玩家）在 1204–1259 年获得千户万户军势加成：征兵与人力大幅提高，攻城、士气与纪律提升。
- 532 查士丁尼：北非远征不再误打伊比利亚，北非平定后才转向意大利；1648 年南明存续期间，大清不再分兵进攻日本。

### 四、附庸与称谓（v120.3–v120.4）
- 收紧 26 类原有自定义附庸的文明与地理条件（例如理藩院外藩只限清朝与中华帝国、只用于东亚内亚），以及古典晚期的 17 项改革、7 部律法、7 项特权、4 座建筑和 19 项局势行动。
- 新增 7 种主要势力的历史附庸：哥萨克自治军团、羁縻卫所都司、敕书朝贡公国、帝国边防军区、贝格勒贝伊行省、莫卧儿苏巴总督区、联邦王冠采邑公国。
- 国名与称谓：自建历史国家不再出现“万户伯国”“王藩公国”这样的二次拼接；附庸和非欧洲低阶国家改用本土政体称谓（例如“东道斡赤斤宗王投下”“阿拉木图万户封国”）。

### 实机验证情况
- 已验证：
  - 1205 架空剧本可以直接开局；
  - 只占首都不会让对方立刻投降（532、1337）；
  - 投降需要开战满 6 个月（532）；
  - 法兰西决议栏不再出现无关地区的决议；
  - 大蒙古 30 年内保持独立，金国不再反抢草原；
  - 532 北非先被打下并守住；
  - 1205 蒙古各附庸的称谓显示正确；
  - 在测试过的剧本里，运行期没有出现来自本模组文件的报错。
- 已知问题：
  - 1205 年开局的大蒙古 AI 30 年内仍不进攻金国，改为向西征伐钦察；
  - 532 年东罗马的意大利远征较晚（实测约 549 年才出发）；
  - 萨法维“贝格勒贝伊行省”附庸的名称与一条军区修正的说明可能互相显示错文字；
  - 以下内容尚未经过实机验证：1648 年的清明战局、三藩与汉人世侯称谓、1337 年非欧洲国家的称谓、7 种新附庸的可见范围、1821 与 1445 剧本、正常攻城下的要塞坚守，以及罗姆复兴、斯巴达尼亚前期存活、雇佣兵 AI 节流和国家命运兼容桥的罗姆统一。

---

## v120.4 (2026-11-29) — English

EU5 1.4.9 | waves v101–v120.4 | **Not compatible with old saves; please start a new game.**

- **Bookmarks and content (v101–v111):** 16 starts (12 historical 361–1821 plus 4 standalone alt-history worlds: 1460 Fourth Rome, 769 Two Romes, 1205 Eternal Latin & Mongol Storm, 1445 Zheng He & Sunset Invasion); anti-IMBA rebalance; 4 imperial disasters; 3 difficulty tiers; 146+ era and situation events; 539 3D portraits; global Mongol partition into 18 branch secretariats and overseas uluses (M6A–M6R) with 3-tier provincial centralization; subjects no longer grab land on their own.
- **Systems (v112–v118):** 81 region-specific Chronicles decisions now gated to the right countries; four-tier fiscal overhead for large empires, monetary and customs laws, fiscal cabinet actions, estate charters and economic events; rival AI and anti-hegemon coalitions with an adjustable toggle; 6 government reforms, 5 crown-estate compacts and 18 peacetime politics events; logistics, winter sieges, mining, privateering, convoys and overseas viceroys; 18 events and 6 landmark decisions for six under-served regions; four-act story arcs for the 4 alt-history worlds; many startup, load and runtime script errors fixed.
- **Dynamic war and AI (v120.1–v120.3):** corrected war-score scale, so taking one city or only the capital no longer forces an instant surrender; decisive surrender needs 6 months of war and a side-wide war-score threshold; provinces with an unfallen enemy fort no longer flip for free; phased expansion goals and war corridors for the major AIs, no suicidal wars against much stronger coalitions or on several fronts, rest after bankruptcy or manpower collapse. 1205: small khanates can no longer make the Great Mongol Empire their subject, sedentary realms no longer blitz the Mongol steppe, and the Mongols (player included) get a strong 1204–1259 decimal-tumen military bonus. 532: the African expedition no longer drifts into Iberia and turns to Italy only after Africa; 1648: the Qing no longer invade Japan while the Southern Ming exist.
- **Subjects and titles (v120.3–v120.4):** 26 existing custom subject types and Late-Antique reforms, laws, privileges, buildings and situation actions locked to their civilization and region; 7 new historical subject types (Cossack Host, Jimi Guard Command, Ahdname Principality, Military Frontier, Beglerbeglik, Mughal Subah, Crown Fief Duchy); no more double suffixes on full-title countries, and native rank names for subjects and low-rank non-European realms.
- **Verified in game:** the 1205 world starts; holding only the capital forces no instant surrender (532, 1337); surrender needs 6 months (532); France no longer sees unrelated regional decisions; the Great Mongol Empire stays independent for 30 years and Jin no longer seizes the steppe; 532 Africa is taken first and held; Mongol subject titles display correctly; no runtime errors from mod files in the tested bookmarks.
- **Known issues:** in 1205 the Mongol AI still does not attack Jin within 30 years (it rides west against the Kipchaks instead); in 532 the Italian expedition starts late (around 549); the Persian Beglerbeglik subject name may share text with a military-district modifier; not yet verified in game: 1648 Qing–Ming war, Three Feudatories and Han lord titles, 1337 non-European titles, visibility of the 7 new subject types, the 1821 and 1445 bookmarks, fort holdout under a real siege, the Rum restoration, Spartania's early survival, the mercenary AI throttle and the Rum handling in the National Destinies bridge.

Made by: 寐夜空灵, miscos330
