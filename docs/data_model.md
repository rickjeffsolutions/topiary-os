# TopiaryOS Data Model Reference

**Last updated:** 2024-11-07 (probably, Kenji keeps touching this without bumping the date)
**Status:** Mostly accurate. See note at bottom re: armature health states — the Rust registry disagrees with this table and I don't know who's right anymore.

---

## Overview

TopiaryOS manages hedge maze assets across their full lifecycle, from bare rootstock through exhibition-grade topiary. Every asset in the system has a canonical UUID, a growth stage, a species classification, and (for shaped assets) an armature descriptor.

We also track "maze topological metadata" which sounds very fancy but is basically just which hedges are load-bearing for the maze path and which ones are decorative filler that Rodrigo added without telling anyone.

---

## 1. Asset Types

| Type Code | Display Name | Description | Billable |
|-----------|-------------|-------------|---------|
| `HM_BARE` | Bare Rootstock | Pre-shaping raw plant material | No |
| `HM_FORM` | Formation Stage | Wire frame applied, early shaping | Yes |
| `HM_INST` | Installed Hedge | In-ground, growing to spec | Yes |
| `HM_SHPD` | Shaped Topiary | Actively maintained shaped asset | Yes |
| `HM_EXHB` | Exhibition Grade | Competition or display quality | Yes (premium) |
| `HM_DORM` | Dormant / Suspended | Winter or stress dormancy | No |
| `HM_DEAD` | Deceased Asset | RIP. Write-off pending. | No |
| `HM_QUAR` | Quarantine | Pest/disease isolation | No |

> **NOTE:** `HM_DORM` should NOT be auto-transitioned from `HM_SHPD` without a manual supervisor override. Lena's ticket #441 from September is still open on this. The current code does the transition automatically and it's causing invoice gaps. Sorry.

---

## 2. Growth Stage Enum

These map to the `GrowthStage` enum in `src/registry/types.rs`. Or they're supposed to. I wrote this doc before Dmitri refactored the registry in March and haven't fully reconciled it.

| Variant | Value (u8) | Description |
|---------|-----------|-------------|
| `Seedling` | 0 | Germinated, pre-potting |
| `Juvenile` | 1 | Potted, 6–18 months |
| `Adolescent` | 2 | Transplant-ready |
| `Establishing` | 3 | First season in-ground |
| `Mature` | 4 | Full canopy development |
| `Peak` | 5 | Maximum viable shaping density |
| `Veteran` | 6 | 10+ years, legacy status |
| `Terminal` | 7 | Decline phase, salvage eval recommended |

The Rust registry actually has an `Overextended` variant between `Peak` and `Veteran` that I forgot to add here. Value is 6 which means `Veteran` is actually 7 and `Terminal` is 8. **Do not use the u8 values above for serialization.** Use the named variants. CR-2291 tracks fixing this properly.

---

## 3. Species Classification

Partial list. Full taxonomy is in `data/species_taxonomy.toml` which is authoritative. This table is vibes-based.

| Species Code | Common Name | Typical Form | Notes |
|-------------|-------------|-------------|-------|
| `BUXUS_SEM` | Common Boxwood | Any | Industry standard. Boring but reliable. |
| `BUXUS_MIC` | Japanese Boxwood | Compact forms | Better for small peacocks |
| `TAXUS_BAC` | English Yew | Walls, arches | Load-bearing favorite. Slow. |
| `TAXUS_MED` | Anglojap Yew | Walls | Faster than T. baccata, Rodrigo loves it |
| `THUJA_OCC` | Eastern Arborvitae | Columns, towers | Freezes badly, see JIRA-8827 |
| `ILEX_CRE` | Japanese Holly | Animal forms | This is what you use for peacocks, please |
| `LIGUST_OVA` | Privet | Maze walls only | Do NOT use for exhibition. Smells. |
| `LONICERA_NIT` | Box Honeysuckle | Dense forms | Underrated. Fatima keeps pushing for this. |

---

## 4. Armature Health States

This is where it gets messy. The Rust registry (`src/registry/armature.rs`) has a different set of states than what I documented here in August. I think the registry was updated for the v0.4 release and nobody told docs. Shocking.

### 4a. What This Document Says (may be wrong)

| State | Code | Description |
|-------|------|-------------|
| `Nominal` | `ARM_OK` | Armature intact, no intervention needed |
| `MonitorOnly` | `ARM_MON` | Minor deformation, watch cycle |
| `AdjustmentDue` | `ARM_ADJ` | Scheduled tightening overdue |
| `StressLoad` | `ARM_STR` | Unexpected load detected (wind event, vandalism) |
| `Failed` | `ARM_FAIL` | Structural failure, immediate replacement |
| `Removed` | `ARM_REM` | Armature extracted, plant free-standing |

### 4b. What the Rust Registry Actually Has

Copied from `src/registry/armature.rs` on 2024-11-06. God knows if Dmitri's touched it since.

```
pub enum ArmatureHealth {
    Nominal,
    MonitorOnly,
    TensionDue,       // ← this is AdjustmentDue above, renamed at some point
    StressEvent,      // ← StressLoad, also renamed
    PartialFailure,   // ← NEW, not in my table above
    TotalFailure,     // ← this was just "Failed" before
    Decommissioned,   // ← this was "Removed", different semantics actually
}
```

So there are **7 states in the registry** and **6 in this document** and they don't match cleanly. `PartialFailure` is completely missing from the doc. `Decommissioned` has different semantics than `Removed` — Removed means the frame came out, Decommissioned means the whole asset record is being archived. These are not the same thing and someone (Kenji??) decided to overload this enum without a migration plan.

Tracking in JIRA-8827 but that ticket is already too big.

---

## 5. Maze Topology Metadata

Every `HM_INST` and `HM_SHPD` asset that's part of a maze layout has an attached `MazeNodeMeta` record.

| Field | Type | Description |
|-------|------|-------------|
| `node_id` | UUID | Same as asset UUID |
| `maze_id` | UUID | Parent maze identifier |
| `is_load_bearing` | bool | True if removal would violate path continuity |
| `adjacency_list` | Vec<UUID> | Neighboring nodes |
| `visitor_face` | enum `Facing` | Which face is "public" |
| `maintenance_access` | bool | Can groundskeeping reach this from behind? |
| `last_surveyed` | DateTime | Last topology survey timestamp |

The `Facing` enum has values `North, South, East, West, Interior, Ambiguous`. `Ambiguous` is used for roundabouts and the peacock tail sections. I wanted to call it `Cursed` but was overruled.

---

## 6. Exhibition Asset Extensions

For `HM_EXHB` type assets, additional fields are tracked:

| Field | Type | Description |
|-------|------|-------------|
| `form_category` | enum | See below |
| `competition_eligible` | bool | Meets current show standards |
| `last_judged` | Date? | Nullable — not all exhbn assets compete |
| `judge_score` | f32? | 0.0–100.0, nullable |
| `provenance_chain` | Vec<UUID> | Lineage from rootstock UUID |
| `signature_artist` | String? | Named topiarist if applicable |

`FormCategory` variants: `Geometric`, `AnimalAvian`, `AnimalMammal`, `Architectural`, `AbstractModern`, `Figurative`, `Novelty`.

`AnimalAvian` is 90% peacocks. We built this system for peacocks. That's fine. Je ne regrette rien.

---

## 7. Audit Trail

Every state transition is logged in the `asset_events` table (Postgres). Schema is in `migrations/0019_asset_events.sql`. The event payload is free-form JSON which was a mistake but it's too late now, we have 2.3M rows.

Kenji wants to migrate to typed events. Blocked since March 14. See #441.

---

## Open Questions / TODOs

- [ ] Reconcile armature health states with Rust registry (JIRA-8827)
- [ ] Add `Overextended` growth stage to this doc (CR-2291)
- [ ] Figure out if `HM_DORM` auto-transition is intentional or a bug (#441)
- [ ] Ask Dmitri what `Decommissioned` actually means vs `Removed`
- [ ] Does `competition_eligible` get cleared automatically when `judge_score` comes in below threshold? I think yes but nobody documented it
- [ ] Fatima's proposal for Box Honeysuckle form category support — where does it go in `FormCategory`? `Novelty`? She'll be upset.
- [ ] The `adjacency_list` can theoretically be circular (roundabouts). Is that handled? I think yes. Pretty sure. Maybe.

---

*— V.K.*