# Decision: Volant ICP and Market Strategy — Path C with Path A Beachhead

**Date:** 2026-05-26
**Made by:** Aarav

---

## Decision

Volant is a fleet operations platform for commercial drone and eVTOL operators — scoped by operations complexity (centralized, multi-aircraft, compliance-heavy), not by vehicle type. Beachhead: drone delivery and commercial UAS operators. Long-term: eVTOL as that market commercializes.

## Context

Pyka discovery call (May 19) broke the "one MVP fits all" assumption. Pyka uses 1 aircraft per farm with distributed, non-centralized ops — none of Volant's features applied. This forced a re-examination of the actual ICP. Nathan White's exact words: "The value is when it's hard to keep track of where planes are and what they're doing." That's an operations complexity signal, not a vehicle type signal.

## Options Considered

1. **Path A — Drone delivery ops software only**
   - ICP: Zipline, Flytrex, DDC, DEXA, Matternet
   - Market exists now. Real pain confirmed.
   - Risk: narrow, competitors exist (FlytBase, AirData), bridge to eVTOL unclear

2. **Path B — eVTOL-first**
   - ICP: Pre-commercial eVTOL operators building ops infrastructure now
   - Strong long-term vision. Good investor pitch.
   - Risk: no paying customers exist today. Market 2–3 years from commercial scale.

3. **Path C — Operations-complexity-gated, vehicle-agnostic (with Path A beachhead)**
   - ICP: any operator running 5+ autonomous/semi-autonomous aircraft, centralized ops, compliance burden
   - Includes drone delivery now, eVTOL as it commercializes
   - Excludes single-aircraft operators, traditional airlines, consumer drones
   - Beachhead = drone delivery and Part 135 UAS (market exists now)
   - Vision = eVTOL fleet ops standard before anyone else sets it

## Why We Chose This

Path C preserves the long-term eVTOL vision (what makes the company interesting to investors and accelerators) while giving a real beachhead market that exists today. The ICP filter is operations complexity — not vehicle type — which is defensible and derived directly from the Pyka call. Path A alone gives up the vision. Path B alone gives up near-term revenue.

## What We Rejected and Why

- **Path A alone:** Narrows vision too much, makes the eVTOL story feel bolted on later rather than built-in.
- **Path B alone:** No paying customer possible today. Accelerators and investors need traction signals. Market doesn't exist at scale until 2028–2030.
- **"One size fits all" original positioning:** Pyka proved it doesn't work. Vehicle type is not the right filter.

## What This Changes

- **Positioning statement:** Updated in `Strategy/Positioning.md`
- **ICP definition:** Centralized ops + 5+ aircraft + compliance burden. NOT: vehicle type.
- **Outreach priority:** Tier-1 targets are centralized drone delivery operators (Zipline, DDC, Flytrex, DEXA, Matternet). eVTOL companies pitched as vision / future customer.
- **_BRIEFING.md:** Updated to reflect Path C framing.

## Open Risks

- Discovery calls may reveal drone delivery operators also don't have centralized ops pain (e.g., if they all run proprietary internal software)
- eVTOL market may take longer than expected to commercialize, extending the runway requirement
- FlytBase / AirData already serve drone operators — must differentiate on compliance depth and eVTOL-readiness

---

_Validate this decision against first 3 operator discovery calls from outreach batch._
