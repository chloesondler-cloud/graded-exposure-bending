# Graded Exposure: Overcoming Fear of Bending
**Hinge Health — Member-Facing Prototype**

A prototype for a graded exposure program targeting fear of forward bending in members with chronic low back pain. Designed for import into Figma Make.

---

## What This Is

Graded exposure is a systematic approach to reintroducing feared movements by gradually proving to the nervous system that those movements are safe. This prototype applies that framework to forward bending — one of the most commonly avoided movements in chronic low back pain — delivered as a member-facing activity in the Hinge Health app.

The program does not require members to identify themselves as "afraid of bending." Fear is inferred from the intake (avoided activities, modified movement patterns, pain beliefs) and the program is framed around confidence-building rather than fear treatment.

---

## Prototype Flow

```
Intake (Pain Story)
        ↓
Program Introduction
        ↓
Phase 1: Seated Pelvic Tilts          ← Always shown, every session
Phase 2: Seated Child's Pose          ← Always shown, every session
Phase 3: Seated Back Bend             ↑ Re-anchors safety on return visits
Phase 4: Standing Child's Pose
Phase 5: Forward Bend
        ↓
Repeat last completed movement (2–3x)
        ↓
Session Complete
```

**On return visits:** Member sees a recap of last session's progress, then works through the full progression from Phase 1. The program always re-anchors with the non-threatening early phases before advancing. Whatever phase the member reaches, they repeat that final movement 2–3 times before ending.

---

## Session Logic

| State | Behavior |
|---|---|
| First visit | Intake → Program intro → Work through phases sequentially → Repeat last completed movement |
| Return visit | Recap screen → Full progression from Phase 1 → Repeat last completed movement |
| Progress tracking | Phases completed per session, fear/confidence rating after each phase |
| Advancement | Member-driven; no phase is locked after prior completion |

---

## Files

| File | Purpose |
|---|---|
| `figma-make-prompt.md` | Full prompt to paste into Figma Make — describes every screen, layout, and interaction |
| `content/intake.json` | Intake questions and answer options |
| `content/exercises.json` | 5 phases: exercise name, education copy, confidence check |
| `content/screens.json` | All screen-level copy: headers, body text, CTAs, states |

---

## How to Use with Figma Make

1. Open Figma Make
2. Copy the full contents of `figma-make-prompt.md`
3. Paste as the generation prompt
4. Reference `content/screens.json` for exact copy in each frame
5. Use `content/exercises.json` for exercise screen content

---

## Clinical Notes

- **Education is embedded in exercise screens**, not delivered as separate screens. The goal is education-while-moving: brief reassurance tied to what the body is experiencing in that moment.
- **Fear/confidence check is post-movement only** (not pre). This captures whether the movement reduced perceived threat without front-loading the frame of fear before each exercise.
- **Repeating the final movement** consolidates gains at the top of the member's current exposure hierarchy — reinforcing safety through multiple successful exposures at the edge of their comfort zone.
- **The exercise library name "Seated Back Bend"** refers to a seated forward flexion movement in Hinge Health's exercise library. In the progression it functions as Phase 3: unassisted seated forward bend, bridging supported seated flexion and standing exposure.
