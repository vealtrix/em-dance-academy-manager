**English** | [Español](DESIGN.es.md)

# 01 · Designing the academy app

**April 24 · Two perspectives.** A student needs to know what happens next. An instructor needs the itinerary and the student’s learning history. Both should see changes to the same booking.

**June 26 · The third perspective.** The office needs to know who paid, which instructor is responsible and whether a credit was used. The 21-page functional brief also adds a path for people who buy recorded courses without scheduling a home visit.

## Screen map

| Area | Home screen | Actions and detail |
| --- | --- | --- |
| Student | Next lesson, instructor, status | Book or reschedule, buy a package, upload payment proof, check balance and expiry, review feedback, history and videos |
| Instructor | Today and week | Review assignments, accept or decline, mark travel, arrival, start and finish, share practice material and report incidents |
| Administration | Global calendar and dashboard | Manage users, assign staff, approve payments, set prices and expiry, handle exceptions, publish courses, review reports and audit changes |

Students see their own learning feedback. Private operational notes stay with the office. The proposed design shows a travel status first. A live map would require a separate decision about consent and visibility.

## A private lesson from start to finish

1. A student selects a package and uploads proof of payment. The office checks it before activating credits.
2. The student requests a time. The system checks available credits and expiry. The office assigns an available instructor and confirms the booking.
3. The instructor marks **On the way → Arrived → Started → Finished**. The system records credit usage and closes the booking.
4. The instructor shares feedback. The student sees a summary and can rate the lesson.

**Change of plans.** The proposed policy allows rescheduling with at least three hours’ notice. A late cancellation costs one credit unless an administrator records an exception. An acceptance test should check the exact three-hour boundary because the brief also uses “more than three hours” in one flow.

**Recorded courses.** Payment approval unlocks a program with modules and lessons. Students can watch videos, mark lessons complete and resume later. Course progress and private lesson balances are separate.

## July 2 · Visual direction

The selected concept kept the academy’s original mark, with “Dance Academy” crossing the EM initials. The welcome screen changed from a ballet soloist to a dancing couple. The preferred palette is black and gold. The original logo references below document the brand, not finished screens.

[Black logo](em-black.jpeg) · [Gold logo](em-gold.jpeg)

## What to build first

On June 30 the proposed starting point was a responsive web app with role-based views, a basic dashboard, manual payment review, scheduling, credits and course access. A payment gateway, live maps and internal chat were later options. The Python work began with the smaller questions of whether to authorize a class and what a balance means.

## Gallery

**July 2, 2026 · Interface mockups**  
Three boards show how the proposal evolved. Option 3 was selected.

| Initial exploration | Brand revision | Selected direction |
| --- | --- | --- |
| [![First concepts](01-concepts.png)](01-concepts.png) | [![Brand alternatives](02-brand.png)](02-brand.png) | [![Welcome screen with a couple](03-premium.png)](03-premium.png) |
| Light and dark alternatives | Logo composition revision | Black and gold with a dancing couple |

### Option 3 walkthrough

1. **Welcome.** A couple introduces the dance experience and the EM brand.
2. **Introduction.** The preview covers scheduling, packages, lesson status, virtual programs and progress.
3. **Choice.** The student chooses between private lessons and a recorded program.
4. **Access.** The design proposes email, social sign-in, registration and guest exploration.

[Open the selected design at full size](03-premium.png)

These four screens cover student onboarding. Instructor and administration views are described in the functional map.

---

[Overview](README.md) · [Design](DESIGN.md) · [Timeline](HISTORY.md) · [Python](PYTHON.md) · [Tests](TESTS.md)
