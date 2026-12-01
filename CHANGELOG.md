# 凤凰计划更新日志 / Project Phoenix Changelog

## v128.9（2026-12-01）

适配 EU5 1.4.9 ｜ 合并 v120.5–v128.9 研发波次 ｜ **不兼容旧版本存档，请新开一局**

### 一、封面与界面（v128.8）
- 全新手绘油画封面、主菜单底图与中英双语欢迎页。
- 新增 361 贵霜、532 查士丁尼、1204 忽里勒台读图，以及 361、532 书签横幅与局势、国际组织横幅。
- 草原大忽里勒台联盟专属面板：显示大蒙古凝聚与离心度、四档成员身份说明和百科提示。

### 二、全时代核心（v120.5–v128.0）
- 361–1821 全时代要塞体系重做；征服节奏与动态战争重做；议会、战区、附庸的关键问题修复。
- 1453 君士坦丁堡围城；奇观、威尼斯与人物特质扩充；主要大国的法律、内阁行动与阶层特权扩充；多个时代的历史服饰修正。
- 书签大厅统一为羊皮纸风格，共 18 个开局：古典晚期 361 / 395 / 476 / 532，早盛中世纪，晚中世纪 1204 / 1337 / 1444，近代革命，以及架空历史 IF。
- 867 与 1066 全面重建；1644 甲申之变；俄罗斯边疆；宋、唐王朝命名与 1648 年服饰修正。

### 三、361 古典晚期与贵霜帝国（v128.3–v128.9）
- 重建 361 剧本，新增可玩的贵霜帝国：寄多罗一世金冠金袍、154 格、帝国级，有贵霜专属的开局国史。
- 古典四大帝国局势与 8 节点任务树；萨珊沙普尔二世改戴萨珊王冠。
- 古典剧本可成立原版幻想国家：新迦太基、凯尔特尼亚、本都。

### 四、532 查士丁尼光复（v128.4–v128.9）
- 七大战区收复局势：北非、意大利、西班牙、南高卢、伊利里亚、多瑙河、不列颠，各配进度条、事件与总督区。
- 局势不再在意大利光复后提前结束；南高卢进度条实时更新；全场只有一位托提拉。
- 第一阶段凯旋后，接续第二阶段《罗马疆域再造》（554–635）：毛里塔尼亚、北高卢、莱茵河界墙、不列颠与东线。

### 五、1204 蒙古（v127.0–v128.9）
- 草原大忽里勒台联盟重做：入盟范围扩大，分四档成员身份，并与离心度联动。
- 历史节奏：
  - 金国与蒙古 1211 年后才开战，1230 年前灭亡；
  - 花剌子模 1218 年开战后迅速崩溃；
  - 1223 年前不攻钦察与格鲁吉亚，1236 年前不攻罗斯；
  - 高丽只作附庸，不被吞并；
  - 德里在 1275 年前受保护。
- 黄金家族承统：大汗按史实依次传给拖雷、窝阔台、脱列哥那、贵由、蒙哥、忽必烈；金帐为术赤、拔都、别儿哥，察合台为察合台、哈剌旭烈、也速蒙哥，伊儿汗国为旭烈兀、阿八哈。另加防暗杀护卫。
- 离心度随时间上升，四大汗国最终分立；1250 年后才分封伊儿汗国；岭北行省 1260 年前不会提前出现。
- 1255 年后独立的金帐汗国接入原版《鞑靼枷锁》；拉丁帝国可颁行《罗马尼亚法典》；新增 40 条随王朝与宗主变化的动态国名。

### 六、稳定性
- 修复 1204 观察局约 1245 年出现的除零闪退：小国囤金触发了引擎的定点数溢出，现在 6 格以下的 AI 小国国库会被自动压到 300 以下（v128.9 收紧）。
- 361 贵霜与草原文案年代校订（「嚈哒」改为「匈尼特」）。
- 清理大量启动与运行期报错，包括忽里勒台的非法触发器、532 第二阶段事件提前触发、361 剧本的非法字段等。

### 实机验证情况
- 已验证：
  - 启动日志无新增错误类型；
  - 新封面、主菜单、361 与 1204 读图，以及 361、532 书签横幅正常显示；
  - 贵霜帝国开局与专属国史正常；
  - 1204 观察局一直跑到 1268 年没有崩溃（v128.7）；
  - 1204 局：金国 1211 年后开战、1230 年前灭亡；花剌子模 1223–1225 年崩溃；到 1226 年钦察、格鲁吉亚、罗斯与高丽都保持完整（v128.8）；
  - 1204 局：离心度上升，1259 年三大汗国分立；旭烈兀 1253 年建伊儿汗国（v128.7）；
  - 532 局：局势到 559 年仍在进行，意大利约 552 年光复，南高卢进度实时更新（v128.7）。
- 修后未实机复测：
  - 1204 年西夏 1225 年前不再被吞并（v128.9 修复）；
  - 德里艾巴克去世后由伊勒图特米什即位，不再长期空位（v128.9 修复）；
  - 德里存活至 1275 年；
  - 1241 年后贵由、蒙哥、忽必烈的承统，以及金帐拔都、别儿哥的承统；
  - 忽里勒台联盟专属面板；
  - 1255 年后的鞑靼枷锁桥接；
  - 532 第二阶段《罗马疆域再造》；
  - 拉丁帝国宪章；
  - 古典幻想可成立国；
  - 40 条动态国名。

---

## v128.9 (2026-12-01) — English

EU5 1.4.9 | waves v120.5–v128.9 | **Not compatible with old saves; please start a new game.**

- **Cover and interface (v128.8):** new hand-painted cover, main-menu art and bilingual welcome screen; 361 Kushan, 532 Justinian and 1204 Kurultai loading screens; 361 and 532 bookmark banners and situation/organization banners; a dedicated Steppe Kurultai panel with the cohesion and drift readout, the four member tiers and a help hint.
- **All-era core (v120.5–v128.0):** all-era fort overhaul (361–1821); reworked conquest and dynamic-war pacing; parliament, theatre and subject fixes; the 1453 siege of Constantinople; wonders, Venice and traits; laws, cabinet actions and estate privileges for major powers; historical attire fixes; one parchment bookmark lobby with 18 starts; rebuilt 867 and 1066; the 1644 Jiashen crisis; Russian frontiers.
- **361 and the Kushan Empire (v128.3–v128.9):** rebuilt 361 with a playable Kushan Empire (Kidara I in gold crown and robes, 154 locations, empire rank, its own opening history), the Four Classical Empires situation and an 8-node mission tree, a Sasanian crown for Shapur II, and the Late-Antique fantasy formables Neo-Carthage, Celtica and Pontus.
- **532 Justinian (v128.4–v128.9):** a seven-front Renovatio Imperii (Africa, Italy, Hispania, southern Gaul, Illyricum, the Danube, Britannia) with gauges, events and exarchates; no early end; a live Gaul gauge; a single Totila; then the 554–635 Restitutio Orbis (Mauretania, northern Gaul, the Rhine limes, Britannia and the east).
- **1204 Mongols (v127.0–v128.9):** reworked Steppe Kurultai with four member tiers linked to drift; historical pacing (Jin war after 1211 and Jin gone by 1230, Khwarazm collapsing after 1218, no attacks on Cumania and Georgia before 1223 or on Rus before 1236, Goryeo kept as a subject, Delhi shielded until 1275); historical Borjigin successions with anti-assassination guards; rising drift and the khanates splitting; the Ilkhanate only after 1250 and no early Lingbei; the independent Golden Horde joins the vanilla Tatar Yoke after 1255; the Latin Empire Assizes of Romania; 40 dynamic country names.
- **Stability:** fixed the divide-by-zero crash around 1245 in 1204 (tiny AI countries hoarding gold overflowed an engine fixed-point value; their treasuries are now kept under 300 since v128.9); 361 steppe texts corrected to the Chionites; many startup and runtime errors cleaned.
- **Verified in game:**
  - no new startup error types;
  - the new cover, menu, 361 and 1204 loading screens and the 361/532 banners display correctly;
  - the Kushan start and its own history text work;
  - an observer run of 1204 reached 1268 without a crash (v128.7);
  - in 1204, Jin was attacked after 1211 and gone by 1230, Khwarazm fell in 1223–1225, and Cumania, Georgia, Rus and Goryeo were intact in 1226 (v128.8);
  - in 1204, drift kept rising and the khanates split in 1259, and Hulagu founded the Ilkhanate in 1253 (v128.7);
  - in 532, the situation was still running in 559, Italy was retaken around 552 and the Gaul gauge updated live (v128.7).
- **Fixed but not yet re-tested in game:**
  - Western Xia no longer annexed before 1225 (fixed in v128.9);
  - Iltutmish takes the Delhi throne after Aibak, no long interregnum (fixed in v128.9);
  - Delhi surviving to 1275;
  - the post-1241 Guyuk, Mongke and Kublai successions and the Batu–Berke succession in the Golden Horde;
  - the Kurultai panel;
  - the Tatar Yoke bridge;
  - the 532 Restitutio Orbis;
  - the Latin charter;
  - the fantasy formables;
  - the dynamic names.

Made by: 寐夜空灵, miscos330
