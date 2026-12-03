# Project Phoenix (《凤凰计划》) — v139.2 Offline Candidate

- **Target Game Version**: Europa Universalis V `1.4.9` (with official DLC assets enabled)
- **Package**: Main Mod (`OEBYZ-Phoenix-v139.2`)
- **Key Highlights (`v139.1 -> v139.2` — Live v139.1 Acceptance Closure)**:
  - **Rebel-Inclusive 4-Tier O(1) Global AI Treasury Cap**: Removes `is_rebel_country = no` from the `>= 36`-location ceiling, upgrades `>= 36` to instant `set_gold = 12500`, and hooks `on_ending_war`, `on_winning_war`, and `on_civil_war_start` so huge rebel tags and mid-month war-reparation windfalls are clamped on the exact tick they happen.
  - **VFS Load-Order Revolution Guard**: Adds the 1776-1792 France-First and 1776-1800 USA guards to `oe_v135_main_revolution_unblock.txt` so Main Mod never shadows Chronicles' revolution gates.
  - **Observer-Safe Frankokratia Situation Panel (`201 -> 0` errors)**: Converts `OeLatFrankokratiaPhase` to `type = situation` and binds `oe_sit_frankokratia.gui` via native `SelectLocalization` + `GreaterThanOrEqualTo_CFixedPoint`.
  - **Retains 100% of `v139.1` Footprint & VRAM Compression** (live-verified S1/S3/S4/N5/N9) and passes **`192/192 --strict` CI (`384/384` self-tests, `hard_errors=0`, `advisories=0`)**. Pending live EU5 `1.4.9` retest.
