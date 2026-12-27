# Descriptions Expanded in Phoenix (OEBYZ)

This folder holds the licence, credits and source list of **Descriptions Expanded: Countries, Cultures, Dynasties & More**
(Steam Workshop 3838927963), version 1.2.3 (see `CREDITS.md` and `LICENSE` for upstream attribution). Phoenix includes
that mod's description texts and adds its own.

## What is included unchanged

Byte-identical copies of version 1.2.3 (SHA-256):

- `in_game/localization/simp_chinese/lde_history_entries_l_simp_chinese.yml` `ef6b9f980ac86953bb84a3a9c597b2e4aacd2438b930bddb134130283672ee5b`
- `LICENSE` `98d215b1d5affaf6e75e6e1d7b2df3b945b5dfd3479ad700d5c2807dd08609ea`
- `LICENSES/CC-BY-SA-4.0.txt` `091d08965bb70d444daccb62c5bcc4345cd4d6a65267da1f06564c95d25d9abb`
- `LICENSES/MIT.txt` `7789db1e9db4f7dedd32ba79638aa49f6fa1dc4d15fda491cf89923826781343`
- `CREDITS.md` `63fd891abd9da18c103544c6af03a904eddc79bcc91e5551d4392db0df5ecbff`
- `README.md` `a1339cc22b76659c19ad6014613d3c31dd0b25dde72f5d14fd5e9d9c8fc2cff2`
- `README.zh-CN.md` `2e8d1568621bc1ca19637e8795b26a5fe6e58b39fbae52d0fcbc273dae3d1eb2`
- `sources/sources.jsonl` `4dd0c954ab020a8be0f371d459a134ee7b9ad3705601baa9c715382a3466bffe`

## What Phoenix changed or added

- `in_game/common/customizable_localization/lde_history_entries.txt` (upstream SHA-256 `8078b8b16c82e9101305446490aca7a6ff6d838709ba37a750c59f0f4e45486f`):
  added `exists = dynasty:<id>` and `?=` null-safe guards on dynasty comparisons so non-1337 Chronicles bookmarks do not log missing-dynasty errors;
  since v139.9 each country entry checks `tag = <TAG>` instead of `exists = c:<TAG>` (the `this = c:<TAG>` check is kept);
  since v140.0 each of the 2,448 country entries also requires `current_year >= 1337 current_year < 1444`, so the Descriptions Expanded
  country texts are shown only from 1337 to 1443 and the other starts show Phoenix's own era texts or its per-start fallback;
  the culture and dynasty entries have no other change, and all description texts are unchanged from version 1.2.3.
- `in_game/common/customizable_localization/oe_lde_hover_merged.txt` (since v139.9; Chronicles ships its own copy): the country and
  culture history hovers read one merged selector each, built in tier order from the selectors of the history tooltip
  described below; it repeats the Descriptions Expanded entries with the same triggers and texts.
- `in_game/localization/english/lde_history_entries_l_english.yml` (upstream SHA-256 `71f7df07dfeb0baede6419852cf1271b47d557dc4c4400f04b290d7d077e4d4b`):
  removed one stray CJK string in `lde_dyn_takou_dynasty` so the English localization file contains zero CJK characters;
  all other lines are unchanged from version 1.2.3.
- `in_game/localization/simp_chinese/replace/lde_history_entries_replace_l_simp_chinese.yml` (upstream SHA-256 `ee2c2fbce3d7c5b13a0b3b80550e8588a998ea15fd4ccfda70147e6db1a33ea2`):
  aligned two invalid god references (`chaac_god` and `dzahui_god`) to `tlaloc_god` matching the English replace file and EU5 1.4.9 god database;
  since v140.5 the opening of `yazidi_group_desc` names the Yazidis, `folk_caribbean_group_desc` uses the existing key `caribbean_region`,
  and `jain_desc` uses the existing key `dharmic` (was `dharmic_ADJ`);
  all other lines are unchanged from version 1.2.3.
- `in_game/localization/english/replace/lde_history_entries_replace_l_english.yml` (upstream SHA-256 `bef0c846b82f1928a9c824ee96fd293dd595daec55cfb1c8ec97ef8dbebb2c03`):
  since v140.5, corrected references that EU5's own texts
  have wrong: `worship_chinchaycamac_desc` names `chinchaycamac_god` (was `uscovilca_god`), `worship_phi_water_god_desc` names `phi_water_god`
  (was `phi_heaven_god`), `manichaean_group_desc`, `jain_desc` and `folk_caribbean_group_desc` use the existing keys `manichaean_group`,
  `dharmic` and `caribbean_region`; all other lines are unchanged from version 1.2.3.
- `in_game/gui/zz_lde_history_tooltips.gui`: tiered history blocks — 4-tier Country (`oe_chron_lde_country_desc` -> `oe_lde_country_desc` -> `lde_country_desc` -> `oe_lde_country_fallback`), 3-tier Culture (`oe_chron_lde_culture_desc` -> `oe_lde_culture_desc` -> `lde_culture_desc`), and 2-tier Dynasty (`oe_lde_dynasty_desc` -> `lde_dynasty_desc`). Nothing else in the file is changed.
- `in_game/common/customizable_localization/oe_lde_overlay.txt`, `in_game/common/customizable_localization/oe_chron_lde_overlay.txt`, and `main_menu/localization/*/oe_lde_overlay_l_*.yml`:
  55 new descriptions for countries, dynasties and cultures not covered by Descriptions Expanded, 148 era-aware country entries, 16 Tier-4 universal country fallbacks (kept strictly after Descriptions Expanded), 2 empty cross-mod Chronicles VFS stubs (`oe_chron_lde_country_desc`, `oe_chron_lde_culture_desc` in `oe_chron_lde_overlay.txt`), and 8 adapted ones:
  for CRI, QAS, HCN, OTC, BGT, OGE, LNG, SYG the first paragraph is rewritten for Phoenix's setup (the Yuan princes are named
  by their titles; Crimea begins as the 1337 Crimean Tumen) and the later paragraphs of the Descriptions Expanded entry follow unchanged.
  For WAL, EPI, FEO, GAZ, SAO, ACH, NEO, ATH, gabras_dynasty, pontic_greek_culture, GLH, SMS, nakh_culture, ryazanian, CYP, GEO, HLG, QAR, AQQ, CDL, LNG, duan_dynasty, SRB, MOS, RUS, IRA, ETH, MAM, BYZ the Descriptions Expanded entry is shown with single sentences replaced where it
  contradicts Phoenix's 1337 start, states as settled what the sources leave open, or omits key v7.0-v7.2 figures. For AAI, AQQ, CYP, EPI, ERE, FEO, GRG, HCI, IME, INJ, JAL, KRT, MZF, NAX, SME, SRB, SUT, TLM, hazara_culture, iraqi_culture, laz_culture, arghunid_dynasty, bagrationi_dynasty, farumadi_dynasty, gabras_dynasty, haciemirids_dynasty, hindu_dynasty, komnenos_dynasty, lusignan_dynasty, mulai_dynasty, qushji_dynasty, tadjeddinids_dynasty the
  Chinese text is shown with names respelled as the game and Phoenix spell them (English unchanged); and 20 descriptions are
  new, for Hellenized cultures that exist only in Phoenix.
- `main_menu/localization/*/oe_lde_rel_l_*.yml` and `in_game/localization/*/replace/zz_oe_lde_merge_l_*.yml`:
  for `greek_group_desc`, `hellenism_religion_desc`, `miaphysite_desc`, `nestorianism_desc`, `orthodox_desc`, `safavid_school_desc`, `shia_desc`, Phoenix keeps its own first paragraph where defined,
  preserves the paragraphs Descriptions Expanded added, and appends Phoenix's Batch 4 historical supplements for
  `miaphysite_desc`, `nestorianism_desc`, `orthodox_desc`, `safavid_school_desc`, `shia_desc`.

## Licence

- The Descriptions Expanded description texts are licensed under CC BY-SA 4.0 (upstream attribution preserved verbatim
  in `LICENSE`, `CREDITS.md` and `sources/sources.jsonl` here).
- Phoenix's additions listed above (the new descriptions and the merged paragraphs) are offered under CC BY-SA 4.0 as well.
  They were written for Phoenix with AI assistance from general historical knowledge and have not been checked line by
  line against sources.
- The rest of Phoenix is not covered by this folder; see the mod's own LICENSE.md.
