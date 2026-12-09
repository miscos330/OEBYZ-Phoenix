# 凤凰计划更新日志 / Project Phoenix Changelog

## v139.3（2026-12-09）

适配 **EU5 1.4.10** ｜ 在 v139.2 基础上更新 ｜ **不兼容旧版本存档，请新开一局**

- 适配 EU5 1.4.10：所有改写原版的文件都按 1.4.10 重新合并，吸收官方本次的修正与新内容——1337 红巾军起义重做（地图上预览各路军阀的出生地与颜色）、神圣罗马帝国权威事件、教廷枢机席位与投票、议会与佣兵事件、奥斯曼崛起、海峡之战、帖木儿的专属头衔、更换主文化、普罗诺亚、多项阶层特权与胡斯战争行动；Glorp UI 教廷面板的投票图标与国家命运相关文件同步更新。
- 模组自己的改动（v139.2 的全部内容）原样保留。另加几处防报错：亚该亚不存在时相关拜占庭事件不再触发；红巾军事件找不到对应王朝时直接跳过；编年史中 1000 年以前不再补选枢机席位、没有神圣罗马帝国时权威事件不再报错、帖木儿本人不存在时相关事件不再报错。
- 三款地图美化与 1.4.10 没有冲突，只更新版本号。
- 未实机复测：v139.3 的 1.4.10 适配尚未在游戏内实测；v139.2 的修复（1776 年 AI 法国按史实走完大革命路线、大清开局不再变身“中国”而陷入内战、1776–1791 年列强开局防内战、奥地利、俄国、普鲁士按史实继位、第一次反法同盟英国与西班牙参战、叛军与战争结算当日的国库上限、1204 年大元改为帝制君主政体、6 处模组运行报错与开局君主任期告警清理）同样还没有复测。1776 局 1808 年之后（半岛战争、征俄、滑铁卢）尚未完整实机跑通。

## v139.3 (2026-12-09) — English

Built for **EU5 1.4.10** | update on top of v139.2 | **Not compatible with old saves; please start a new game.**

- Updated for EU5 1.4.10: every file that rewrites a vanilla file was merged again onto 1.4.10 so the official fixes and additions come through: the reworked 1337 Red Turban Rebellions (map previews of where each warlord rises), Holy Roman Empire authority events, cardinal seats and church votes, parliament and mercenary events, the Rise of the Ottomans, the Battle for the Strait, Timur's own titles, changing primary culture, pronoia, several estate privileges and the Hussite War actions; the Glorp UI church-panel vote icons and the National Destinies files follow suit.
- Everything from v139.2 is kept. Extra guards against errors: the Byzantine events about Achaea no longer fire when Achaea does not exist; the Red Turban events skip a dynasty that is missing; in Chronicles, cardinal seats are no longer refilled before the year 1000, the imperial authority events no longer error without a Holy Roman Empire, and the Timurid events no longer error when Timur himself does not exist.
- The three map styles do not conflict with 1.4.10; only their version number changes.
- **Not yet re-tested in game:** the v139.3 adaptation to EU5 1.4.10 has not been tested in game, and neither have the v139.2 fixes (AI France following the historical revolution path in 1776, Qing no longer turning into China at the start and falling into civil war, great powers shielded from early civil wars in 1776–1791, historical successions in Austria, Russia and Prussia, Britain and Spain joining the First Coalition, the treasury cap for rebels and on war settlement, the 1204 Great Yuan becoming a monarchy, and 6 mod runtime errors and the start-date ruler-term warnings cleaned). The 1776 game after 1808 (Peninsular War, Russia, Waterloo) has not been run through in game.

---

## v139.2（2026-12-04）

适配 EU5 1.4.9 ｜ 合并 v129.0–v139.2 研发波次 ｜ **不兼容旧版本存档，请新开一局**

### 一、体积与显存瘦身（v139.1）
- 8 个发布包由 680 MB 压缩到 495 MB，解压后少约 258 MB。
- 读图、主菜单、书签与界面贴图改为带多级纹理的压缩格式；编年史中与主模组重复的 14 张贴图删除。
- 不删玩法内容，不动 3D 肖像与模型贴图。

### 二、全时代核心
- AI 国库四档上限：6 格以下、7–14 格、15–35 格、36 格以上分档封顶，防止小国囤金引发数值溢出、大国与叛军国库暴涨；v139.2 起叛军国、战争结束与内战爆发当日也纳入。
- 长局进入革命时代后，原版革命灾难与“大革命”局势可以正常触发；1776–1792 年由法国率先爆发。
- 法兰克希腊局势面板在观察者模式下不再刷报错；清理大量启动与运行期报错。

### 三、1204 蒙古与大元（v129–v139）
- 征服节奏：1227 年前灭西夏；贵由在位时储君为蒙哥，1251 年蒙哥、其后忽必烈继位；南宋与金国本土不再被拆出总督附庸；察合台等汗国不再南下抢南宋。
- 大元：1270–1271 年忽必烈建元，地图显示“大元国”；1274–1275 年由元灭南宋；元朝 6 个行中书省大一统并稳定存续；v139.2 起建元后改为帝制君主政体。
- 四大汗国史实继承：金帐别儿哥—忙哥帖木儿—脱脱蒙哥，察合台阿鲁忽—八剌—都哇，伊儿旭烈兀—阿八哈—帖古迭儿；德里巴尔班即位后保持稳定。
- 13 世纪八大世界事件：拉斯纳瓦斯托洛萨、大宪章、腓特烈二世、拜巴尔、巴列奥略光复君士坦丁堡、西西里晚祷、神风、格迪米纳斯。
- 蒙古全球征服与休战机制；三级分封、黄金家族藩王与真实统治者分封；多个剧本补全君主世系家谱。

### 四、1776 革命时代（v135–v139）
- 法国大革命专属灾难与事件链：三级会议、攻占巴士底狱、人权宣言、瓦雷讷出逃、第一共和国、处决路易十六、恐怖统治与热月、督政府、雾月政变、拿破仑称帝、解散神圣罗马帝国、半岛战争、征俄、滑铁卢与维也纳复辟，配反法同盟战争。
- 美国建国四事件、瓜分波兰、海地独立、马戛尔尼使团与白莲教起义；大清盛世护盾。
- 奥地利、俄国、普鲁士君主按史实交替（v139.2 起不再依赖已有成年继承人）。
- v139.2：法国大革命事件中的架空选项只对玩家开放，AI 按史实推进；大清开局不再变身“中国”；1776–1791 年列强开局防内战；第一次反法同盟英国与西班牙参战条件放宽。

### 实机验证情况
- 已验证：
  - 读图满幅显示，选剧本界面徽章与缩略图正常、无缺失贴图（v139.1）；
  - 1204 局 1204–1286 年 AI 国库四档全程在上限内（v139.1）；
  - 1204 局：西夏 1227 年前灭亡，贵由在位时储君为蒙哥（v131）；察合台不再南下，四大汗国继承人链与德里巴尔班稳定（v133）；元朝行省大一统、八大世界事件全部触发（v135）；1270–1271 年建元、1274–1275 年灭南宋，地图显示“大元国”（v139.1）；
  - 1776 局：海地 1791 年独立，杜桑在位（v138、v139.1）；马戛尔尼使团与白莲教起义触发（v137）。
- 修后未实机复测（v139.2 修复）：1776 年 AI 法国按史实走完大革命路线（v139.1 实测曾被立宪选项卡住）、大清开局不再变身“中国”而陷入内战（v139.1 实测出现）、1776–1791 年列强开局防内战、奥地利约瑟夫二世—弗朗茨二世、俄国保罗一世与储君亚历山大一世、普鲁士腓特烈·威廉三世按史实继位、第一次反法同盟英国与西班牙参战、叛军与战争结算当日的国库上限、1204 年大元改为帝制君主政体、6 处模组运行报错与开局君主任期告警清理。1776 局 1808 年之后（半岛战争、征俄、滑铁卢）在本版本尚未完整实机跑通。

---

## v139.2 (2026-12-04) — English

EU5 1.4.9 | waves v129.0–v139.2 | **Not compatible with old saves; please start a new game.**

- **Size and VRAM (v139.1):** the 8 packages shrink from 680 MB to 495 MB (about 258 MB less unpacked); loading screens, main menu, bookmarks and interface art use compressed textures with mipmaps; 14 textures duplicated between Chronicles and the main mod removed; no gameplay removed, 3D portraits and models untouched.
- **All-era core:** four-tier AI treasury caps (6 or fewer, 7–14, 15–35, 36+ locations) against gold-hoarding overflow and runaway treasuries, since v139.2 also for rebels and on war end and civil-war start; the vanilla revolution disaster and situation work in long games, with France going first in 1776–1792; the Frankokratia panel no longer logs errors in observer mode; many startup and runtime errors cleaned.
- **1204 Mongols and the Yuan (v129–v139):** Western Xia gone by 1227; Mongke heir under Guyuk, then Mongke in 1251 and Kublai; Song and Jin no longer carved into governor subjects; Chagatai no longer raids the Song; Kublai proclaims the Yuan in 1270–1271 (the map shows Great Yuan) and ends the Song in 1274–1275; six unified Yuan provinces; since v139.2 the Yuan becomes a monarchy; historical successions for the Golden Horde, Chagatai and the Ilkhanate; Delhi stable under Balban; eight 13th-century world events; Mongol global conquest with truce rules; three-tier appanages, Borjigin princes and historical rulers as fief holders; ancestor trees for many starts.
- **1776 Age of Revolutions (v135–v139):** a dedicated French Revolution disaster and event chain from the Estates-General to the Restoration and the Congress of Vienna, with the coalition wars; four American founding events, the partition of Poland, Haitian independence, the Macartney embassy and the White Lotus rebellion; a High Qing shield; historical successions in Austria, Russia and Prussia (since v139.2 without needing an adult heir); in v139.2 the alt-history options of the revolution events are for players only, Qing no longer turns into China at the start, great powers are shielded from early civil wars in 1776–1791, and Britain and Spain join the First Coalition more reliably.
- **Verified in game:**
  - loading screens fill the screen and the scenario picker shows its badges and thumbnails with no missing textures (v139.1);
  - in 1204, all four treasury tiers held for 1204–1286 (v139.1);
  - in 1204, Western Xia fell before 1227 and Mongke was heir under Guyuk (v131); Chagatai stayed out of the Song, the khanate heir chains and Delhi under Balban held (v133); the Yuan provinces stayed unified and all eight world events fired (v135); the Yuan was proclaimed in 1270–1271, the Song fell in 1274–1275 and the map shows Great Yuan (v139.1);
  - in 1776, Haiti became independent in 1791 under Toussaint (v138, v139.1); the Macartney embassy and the White Lotus rebellion fired (v137).
- **Fixed in v139.2 but not yet re-tested in game:** AI France following the historical revolution path in 1776 (it got stuck on the constitutional option in the v139.1 test), Qing no longer turning into China at the start and falling into civil war (seen in v139.1), great powers shielded from early civil wars in 1776–1791, historical successions for Joseph II and Francis II, Paul I with heir Alexander I and Frederick William III, Britain and Spain joining the First Coalition, the treasury cap for rebels and on war settlement, the 1204 Great Yuan becoming a monarchy, and 6 mod runtime errors and the start-date ruler-term warnings cleaned. The 1776 game after 1808 (Peninsular War, Russia, Waterloo) has not been run through in game on this version.

Made by: 寐夜空灵, miscos330
