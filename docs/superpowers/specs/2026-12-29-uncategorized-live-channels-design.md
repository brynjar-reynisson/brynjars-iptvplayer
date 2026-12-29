# Uncategorized live channels

**Why:** other players show a country's main channels (for Iceland: RUV, RUV 2, Sýn, Sjónvarp Símans). Ours filed them under "Other", because the provider's group is a plain `Iceland` without the ` - Something` part. The country row lumped all sub-groups together instead.

**Design (approved 2026-12-29)**
- A playlist group without ` - ` is the country itself; its channels are the country's uncategorized channels.
- The country row lists and counts only those. A country with none (only sub-groups) still lists everything, so the row is never empty.
- A filter text on the country row searches the whole country, sub-groups included.
- "Other" keeps only channels without a usable group title. `Radio`, `Music`, `24-7 Channels` become rows of their own.
- Favorites, schedules, `top_countries` and the cache format are unchanged.

**Approaches:** (1) own channels on the country row: picked. (2) A "General" sub-group per country: one more click to reach the main channels, and the lumped country row would stay.
