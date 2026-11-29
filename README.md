# Project Phoenix (《凤凰计划》) — v120.4 Gold Milestone

- **Target Game Version**: Europa Universalis V `1.4.9`
- **Package**: Main Mod (`OEBYZ-Phoenix-v120.4`)
- **Consolidated Highlights (`v100.2 -> v120.4`)**:
  - **Dynamic TAG, Subject & Non-European Country-Rank Naming Overhaul (`v120.4`)**: Upgraded `oe_v410_custom_loc_replace.txt` in-place (preserving `oe_full_title_name` and `gen_rank_titles` with zero duplicate `TRY_REPLACE`) with bilingual EN/ZH rank & ruler localization — eliminates double-suffixing on full-title setup TAGs (such as Yuan branch secretariats, imperial viceroyalties, and Hanseatic kontors), provides authentic dynamic rank titles for all Main Mod subject types plus vanilla `tusi`, `uc_bey`, and `pronoia`, and replaces Eurocentric County/Duchy fallbacks on Chinese, Jurchen, Mongolian, Korean, Tibetan, Vietnamese, Iranian, and Greek Rank 1–2 realms across vanilla 1337 and all custom starts.
  - **Historical Subject & Mechanic Constraint Hardening (`v120.3–v120.4`)**: Tightened Main Mod `oe_sub_foederati` (European/Anatolian imperial realms) and `oe_sub_protectorate_duhu` (Sinosphere/East Asian empires), and clarified overseas cabinet terminology (`海外总督与远洋殖民司`) to eliminate cross-civilization historical leakage.
  - **Dynamic War Anti-Instant-Surrender & Fortress-Holdout Fix (`v120.1–v120.4`)**: Corrected the 100x fractional warscore scale (`0.80 -> 85`, `0.65 -> 70`), added `war_length >= 6` and coalition whole-side warscore shields (`>= 65/80`), removed capitulation triggers from `on_location_occupied`, and enforced a Fortress-Holdout Shield so intact forts never flip for free when an unfortified city is occupied.
  - **1337 Major AI Logic Overhaul & Gold Gameplay Consolidation (`v101.0–v120.4`)**: Non-cheating anti-multifront & relative-strength anti-suicide shields (`never_attack`) with asymmetric Grand Conqueror exemptions, 10 phased 1337+ major expansion targets, yearly corridor progression, 4-tier progressive realm overhead, 2 economic laws, 8 cabinet actions, 6 government reforms, 5 crown-estate compacts, 54 reactive events, 4 imperial disasters, 3-tier challenge rules, and `146/146 --strict` CI (`292/292` self-tests, `hard_errors=0`).
- **Recommended Load Order**:
  1. `Project Phoenix` (Main Mod, always first)
  2. `Project Phoenix Chronicles` (Optional 16-bookmark expansion, load after Main Mod)
  3. **National Destinies Choice (Mutually Exclusive — Pick ONE only)**:
     - Either standalone `Project Phoenix: National Destinies Companion` (`3845632867`) **alone**, OR
     - Original `National Destinies` + `Project Phoenix: ND Compat Bridge` (`3845632818`) — **never enable both `3845632867` and `3845632818` in the same playset**.
  4. Optional Map Theme (pick at most one) and `Project Phoenix Glorp UI Compat Bridge` (always last).
