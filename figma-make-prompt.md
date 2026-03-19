# Figma Make Prompt: Graded Exposure — Bending with Confidence
**Hinge Health | Member-Facing Mobile Prototype**

---

## App Context

Design a mobile app experience (375px width, iOS) for Hinge Health — a digital physical therapy and chronic pain platform. The experience is a graded exposure program helping members overcome fear of forward bending. The design should feel warm, calm, and clinical-but-human. Use a clean white background with soft teal/green accents consistent with Hinge Health's brand. Typography should be legible and accessible. Avoid anything that feels alarming or medical.

The tone throughout is: encouraging, reassuring, grounded. Never clinical or cold. The member is someone who has been dealing with back pain for a while and is cautious about certain movements.

---

## Screen 1: Intake — Step 1 of 5

**Layout:** Single question per screen. Progress bar at top (1/5 filled). Back arrow top left.

**Header:** "Before We Get Moving"
**Subheader:** "Help us understand your experience so we can personalize your program."

**Question:** "How long have you been dealing with back pain?"

**Answer options (radio select, full-width tappable cards):**
- Less than 3 months
- 3 to 12 months
- 1 to 3 years
- More than 3 years

**CTA:** "Continue" (disabled until selection made, activates on tap)

---

## Screen 2: Intake — Step 2 of 5

**Layout:** Single question. Progress bar (2/5). Back arrow.

**Question:** "Which of these have you been avoiding or doing differently because of your back?"
**Subtext:** "Select all that apply."

**Answer options (multi-select chips or cards):**
- Picking things up off the floor
- Putting on shoes or socks
- Loading or unloading the dishwasher
- Bending over a sink
- Picking up a child or pet
- Gardening or yard work
- Getting in and out of a car
- Something else

**CTA:** "Continue"

---

## Screen 3: Intake — Step 3 of 5

**Layout:** Single question. Progress bar (3/5). Back arrow.

**Question:** "When you do bend forward, how would you describe it?"

**Answer options (radio select cards):**
- I avoid it as much as possible
- I do it, but very carefully
- I've changed the way I do it
- It doesn't bother me that much

**CTA:** "Continue"

---

## Screen 4: Intake — Step 4 of 5

**Layout:** Single question. Progress bar (4/5). Back arrow.

**Question:** "When bending causes pain or discomfort, what do you think is happening?"
**Subtext:** "Choose the one that feels most true."

**Answer options (radio select cards):**
- My back is being damaged
- My spine is fragile or unstable
- My muscles are too weak to support it
- I'm not sure, but it scares me
- I know it's probably okay, but it still feels risky

**CTA:** "Continue"

---

## Screen 5: Intake — Step 5 of 5

**Layout:** Single question. Progress bar (5/5). Back arrow.

**Question:** "What would feel like a win for you?"
**Subtext:** "Select all that apply."

**Answer options (multi-select chips or cards):**
- Pick things up without hesitation
- Move more freely in everyday life
- Feel less nervous about certain movements
- Understand why some movements feel threatening
- Trust my back again

**CTA:** "Let's build your program"

---

## Screen 6: Program Introduction

**Layout:** Scrollable screen. Soft illustrated hero image at top (abstract, calm — a figure in gentle movement, or abstract body/spine illustration). Hinge Health logo or app nav at top.

**Header:** "Bending with Confidence"
**Subheader:** "A program designed to help your brain learn that bending is safe."

**Body text:**
"We'll move through a series of exercises, starting easy and building gradually. Some days you might get through all five steps. Other days, fewer — and that's exactly right. There's no rush here."

**Phase progress tracker:** 5 horizontally arranged phase indicators (circles or pill shapes), all in an upcoming/inactive state. Labeled Phase 1 through Phase 5.

**Education callout card (soft teal background):**
- Headline: "This isn't just about stretching."
- Body: "Pain can make the brain treat safe movements as threats. These exercises gently teach your nervous system that bending is okay — one step at a time."

**CTA button (full-width, primary):** "Let's Begin"

---

## Screens 7–11: Exercise Phases 1–5

**Note:** These five screens share the same template. Design one master template, then show all 5 states.

**Layout:** Scrollable. Fixed bottom CTA.

**Top section:**
- Phase indicator pill: "Phase [X] of 5" with phase label below (e.g., "Seated Confidence")
- Step dots progress indicator (5 dots, current dot filled/active)

**Middle section:**
- Exercise name (large, prominent): e.g., "Seated Pelvic Tilts"
- Illustration placeholder (rounded rect): Exercise illustration or animation — label each with the exercise name
- Movement cue (smaller body text, subtle background):
  - Label: "How to move"
  - Content: [cue text from exercises.json for each phase]

**Education card (soft warm background — cream or light teal):**
- Headline: [education headline from exercises.json]
- Body: [education body from exercises.json]
- Small icon (optional): brain, checkmark, or gentle abstract

**CTA (fixed bottom, full-width primary button):** "I did it"

**Phase content to show across 5 screens:**

| Phase | Exercise Name | Cue | Education Headline | Education Body |
|---|---|---|---|---|
| 1 | Seated Pelvic Tilts | "Sitting tall, gently rock your pelvis forward and back. Small, slow, controlled." | "Small movements are how we start." | "Your spine is already moving right now — safely. This is your starting point: proof that motion and safety can coexist." |
| 2 | Seated Child's Pose | "Sitting at the edge of your chair, slowly lean your chest toward your thighs. Rest your hands on your legs or a table." | "This is bending." | "Notice that you're doing it right now — and you're okay. Your body is handling this. That matters." |
| 3 | Seated Back Bend | "From a seated position, slowly fold forward without resting on your thighs. Let your hands hang toward the floor. Move at your own pace." | "Your brain is updating its map." | "Every time you move and nothing goes wrong, your nervous system takes note. You're rewriting the signal that says 'bending = danger.'" |
| 4 | Standing Child's Pose | "Stand facing a wall or high surface. Place your hands on it and hinge your hips back, letting your spine lengthen. Your hands take some of the load." | "Gravity is involved now." | "Your spine is doing exactly what it was designed to do — bend, load, and return. This is not damage. This is function." |
| 5 | Forward Bend | "Stand with feet hip-width apart. Slowly hinge forward from your hips, letting your arms hang toward the floor. Return slowly." | "Trust what you've built." | "You've navigated every step to get here. Your nervous system has been collecting evidence the whole time. This is that evidence paying off." |

---

## Screen 12: Confidence Check (Post-Phase)

**Note:** Shown after tapping "I did it" on any exercise phase. Shown after each phase.

**Layout:** Modal or full screen slide-up. Light background.

**Header:** "How did that feel?"

**Rating scale (5 options, horizontal or vertical icon + label):**
- 😣 Very threatening
- 😟 A bit tense
- 😐 Neutral
- 🙂 Mostly okay
- 😌 Completely safe

**Below the scale, two options (shown after a rating is selected):**
1. Primary CTA: "Continue to Phase [X+1]" (shown if next phase exists)
2. Secondary link/button: "That's enough for today" (always shown)

---

## Screen 13: Repetition Reinforcement

**Note:** Shown after the member chooses "That's enough for today" OR after completing Phase 5.

**Layout:** Clean, centered. Soft animation/illustration of the last completed movement.

**Header:** "Let's do that one more time."
**Body:** "Repeating the last movement you completed helps your brain lock in the message: this is safe."

**Rep counter:** Large, centered display — "1 of 3", "2 of 3", "3 of 3" — updates on each tap.

**CTA:** "I did it" (advances counter)
**Final rep CTA:** "Finish session"

---

## Screen 14: Session Complete

**Layout:** Celebratory but calm. No confetti or loud celebration — this is a safe, grounded achievement.

**Header:** "Great work today."
**Body:** "Every movement you completed sent your brain a signal: this is safe. That signal builds over time."

**Phase tracker:** 5-phase indicator with completed phases highlighted in solid teal, remaining phases grayed out.

**Stats row (2 cards side by side):**
- "Phases completed: [X] of 5"
- "Avg. confidence: [X]/5"

**Encouragement message (dynamic, based on phases completed — show as example state):**
"Four out of five. You're almost at the goal movement — and your brain knows it."

**CTA:** "Done for now"

---

## Screen 15: Return Visit — Session Recap

**Note:** Shown at the start of any session after the first.

**Layout:** Clean card-based layout. Soft background.

**Header:** "Welcome back."
**Body:** "Last time, you completed [X] phases. Your brain has been processing that experience ever since."

**Recap card:**
- Phases completed last session: [X] of 5
- Average confidence: [X]/5
- Date of last session: [Date]

**Phase tracker:** Shows prior session's completed phases in a muted teal, all phases labeled 1–5.

**Framing text:** "Today we'll start from the beginning to reinforce what your body already knows, then keep moving forward."

**CTA:** "Let's go"

---

## Design Notes for Figma Make

- **Color palette:** White backgrounds, soft teal (#3ABAB4 or similar), warm cream for callout cards, dark gray (#1A1A2E) for primary text, medium gray for secondary text
- **Typography:** Clean sans-serif (e.g., Inter or similar); large headers (28–32px), readable body (16px), small labels (13px)
- **Components to reuse:** Phase tracker, education card, confidence rating scale, full-width CTA button, progress bar
- **Border radius:** Rounded — 12–16px on cards, 8px on buttons
- **Spacing:** Generous padding (24px horizontal margins); breathing room between sections
- **Illustrations:** Use soft, abstract human figure illustrations or anatomical-but-friendly spine/body visuals. Avoid anything clinical or sterile.
- **States to show:** At minimum, show Phase 1 and Phase 5 exercise screens to demonstrate the progression. Show the confidence check in both a mid-scale and high-scale state.
