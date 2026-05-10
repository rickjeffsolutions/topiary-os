# CHANGELOG

All notable changes to TopiaryOS will be noted here. I try to keep this up to date.

---

## [2.4.1] - 2026-04-28

- Hotfix for the pruning schedule recalculator sending duplicate contractor notifications when a hedge maze segment had more than one active armature inspection flag — was causing some clients to get like 40 emails (#1337)
- Fixed broken date parsing for growth cycle entries imported from the legacy CSV format (affected estates using the old BGCI export template)
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Added contractor certification expiry warnings to the asset registry dashboard — shows a banner 60 days out before a cert lapses on a protected planting designation, which several clients have been asking about for a while (#892)
- Overhauled the wire armature structural health scoring model; the old one was just vibes basically, now it actually weights load-bearing junction points differently than decorative bracing
- Heritage classification tags can now be bulk-applied across an entire topiary collection instead of one sculpture at a time — this was genuinely painful before and I don't know why I waited so long
- Performance improvements

---

## [2.3.2] - 2025-11-14

- Patched an edge case where growth cycle projections would go negative for yew sculptures under aggressive winter suppression schedules, which is not a real horticultural state (#441)
- The maze segment map renderer was silently ignoring hedgerows flagged as "dormant — structural review pending" and just not drawing them; that's fixed now
- Tweaked some defaults for new property onboarding, mostly so the boilerplate schedule templates make more sense for continental climates out of the box

---

## [2.3.0] - 2025-09-09

- First pass at the Scheduled Works timeline view — lets you see upcoming pruning events, armature inspections, and contractor visits on a single calendar rather than jumping between three separate screens. Still a bit rough around the edges but it works
- Heritage asset report exports now include the full provenance chain for protected specimens, including who certified them and under which national register classification (this was a compliance gap that two separate clients flagged)
- Dependency updates, misc cleanup