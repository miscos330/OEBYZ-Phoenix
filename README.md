# Project Phoenix (《凤凰计划》) — v139.5 Offline Candidate (EU5 1.4.10)

- **Target Game Version**: Europa Universalis V `1.4.10` ("Río Salado", `buildid 27086590`, official DLC assets enabled)
- **Package**: Main Mod (`OEBYZ-Phoenix-v139.5`)
- **Key Highlights (`v139.4 -> v139.5` — Live v139.4 EU5 1.4.10 Playtest Closure)**:
  - **1776-1819 AI Anti-Coalition-Collapse `revolution_disaster` Gate**: Synchronizes `oe_v135_main_revolution_unblock.txt` with Chronicles so non-French AI Great Powers (`RUS`, `HAB`, `PRU`, `SPA`, `GBR`, `SWE`, `MCH`, `TUR`) do not self-destruct into 350-location revolutionary civil wars right after 1792.9 unless genuinely collapsing (`stability < -15`, `war_exhaustion >= 10`, `num_loans >= 5`), while preserving unrestricted player, pre-1776, and post-1820 revolution mechanics.
  - **Retains 100% of `v139.4` HOI4 Art, 3D Attire & EU5 `1.4.10` Adaptation** (already proven with `0` runtime mod script errors and `0` texture/gene errors on live EU5 `1.4.10`), and passes **`195/195 --strict` CI (`390/390` self-tests, `hard_errors=0`, `advisories=0`)**. Pending live `v139.5` EU5 `1.4.10` playtest.
