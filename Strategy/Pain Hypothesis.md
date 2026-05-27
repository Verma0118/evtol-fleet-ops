---
date: 2026-05-26
type: strategic-research
tags: [pain, icp, positioning, part-135, compliance, hypothesis]
status: hypothesis — not yet validated by operators
---

# Volant — Pain Hypothesis

> Built from: FAA Part 135 regulations, Zipline operational model, commercial UAS operator research.
> Status: hypothesis. Validate against first 3 discovery calls.

---

## The Core Insight

Part 135 is not just a license — it's a daily legal maintenance obligation.

Every Part 135 drone operator is legally required to:
- Track every component with time/cycle limits with **zero gaps** in documentation
- Log every battery by serial number, charge cycles, and degradation signs
- Retain records for the **entire service life** of every aircraft
- Comply with all manufacturer TBOs (Time Between Overhauls)
- Treat firmware updates as documented maintenance events (Part 108 framework)

**Penalty for documentation gaps during FAA audit: grounded fleet.** No flights = no revenue = company in crisis. This is existential risk that repeats daily.

---

## 3 Pain Clusters

### Pain 1 — Compliance is a daily legal liability
At 10+ aircraft doing 100+ flights/day, every flight accrues hours, every battery accrues cycles, every component ticks toward its TBO. All of this needs to be tracked perfectly, in real time, with no gaps. Currently: Google Sheets, paper logbooks, random apps. Real operators report 8–12 hours/month just on manual compliance tracking — before the FAA shows up.

**Testable question:** "How do you currently track maintenance thresholds across your fleet? What happens when an aircraft approaches a TBO limit?"

### Pain 2 — Operational complexity breaks spreadsheets at scale
Documented real case: operator tracking 40 pilots, 1,200 flights across 100 locations — in a spreadsheet. At scale you need to know in real time: which aircraft are airworthy right now, which are approaching maintenance, which batteries are at cycle limits, what's in the air, what's dispatched. Spreadsheets have no alerts, no automation, no deconfliction. One missed entry = an aircraft that should be grounded takes flight.

**Testable question:** "Walk me through how you know, right now, which of your aircraft are airworthy and which aren't."

### Pain 3 — Data collection reliability is the root cause
Nathan White (Pyka, May 2026): "reliably collecting is the problem." Field techs are busy, forget to log, log inconsistently. Data degrades. Then maintenance thresholds get missed or FAA audit comes with incomplete records. The issue isn't awareness — it's that current tools make it too easy to skip logging.

**Testable question:** "How do you make sure maintenance logs actually get filled out in the field? What happens when they don't?"

---

## Why Existing Tools Don't Solve This

| Tool | Built for | Why it fails Part 135 carriers |
|------|-----------|-------------------------------|
| AirData UAV | Part 107 solo inspection ops | No Part 135 compliance, no fleet-level airworthiness tracking |
| DroneDesk | Small team flight planning/logging | Not built for carrier-level ops or centralized dispatch |
| FlytBase | Drone-in-a-box industrial inspection | Autonomous ops focus, not carrier compliance |
| General aviation MRO | Full airlines | $50K+/yr, built for manned aircraft, wrong scale entirely |
| Spreadsheets | Nothing | No alerts, no automation, human-error prone, not audit-ready |

**The gap:** No software exists purpose-built for a Part 135 drone carrier running 10+ aircraft from a centralized ops center. Solo-operator tools on one end, full airline MRO on the other. Nothing in between.

That gap is Volant.

---

## Positioning That Comes From This

**Problem:** Part 135 drone carriers are legally obligated to maintain perfect fleet records but have no purpose-built software — so they run carrier-level operations on spreadsheets, accumulating compliance risk with every flight.

**ICP:** Operator running 10+ aircraft, Part 135 certified or pursuing it, centralized ops team, currently tracking maintenance/compliance in spreadsheets or cobbled-together tools.

**Value:** Volant turns a daily legal liability into an automated compliance system — real-time fleet status, battery cycle tracking, maintenance threshold alerts, audit-ready records, and centralized dispatch in one platform.

**Differentiation:** Every existing tool was built for solo Part 107 inspection operators. Volant is the first built for drone carriers.

**Why now:** Part 135 UAS certifications tripled in 2025. Operators are scaling faster than their tools.

---

## What to Validate on Discovery Calls

| Hypothesis | Confirmed if they say... | Killed if they say... |
|-----------|--------------------------|----------------------|
| Compliance tracking is a daily burden | "We track everything manually, it takes hours" | "We have internal software that handles it" |
| Spreadsheets break at scale | "We're in spreadsheets and it's a mess" | "We built our own system" |
| Data collection reliability is root cause | "Getting people to log is the problem" | "Our team is disciplined, logging is fine" |
| No purpose-built tool exists | "We're using [AirData/DroneDesk] but it doesn't do X" | "We use [product] and it solves everything" |
| Part 135 compliance is the hook | "The FAA requirements are a nightmare to track" | "Compliance is easy, not a concern" |

---

## Related
[[Strategy/Positioning]] · [[Decisions/2026-05-26 - Volant ICP and Market Strategy]] · [[Outreach/Outreach SOP]] · [[Meetings/2026-05-19 Pyka - Nathan White]]
