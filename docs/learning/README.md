# Learning and teaching plan

**Proposal, edition 1.0** | Kai Djuric | [Print the plan](HSE-Plan.pdf)

Make the space between lessons useful. A learner should leave today knowing what to try tomorrow. A teacher should hear what changed next week.

> **First priority**<br>
> Try one exercise across two lessons. Start with “One note, many shapes.” A voice, a horn or a single key is enough to practise a deliberate ending.

## Start here

| I want to | Open |
| --- | --- |
| Try the seven-minute exercise | [Student card](student-card.md) or [print just the card](HSE-Student-Card.pdf) |
| Teach it across two lessons | [Teacher guide and blank worksheet](teaching-pilot.md) or [print the packet](HSE-Teaching-Pilot.pdf) |
| Decide what to build | [First 90 days](#the-first-90-days), [first engineering task](#first-engineering-task) and [release checks](#release-checks) |
| Evaluate learning | [Pilot measures](#pilot-measures) and [six-week harmony unit](#a-six-week-harmony-unit-to-try-next) |

The paper exercise is ready to try. The guided Learn experience and offline packs are proposals in separate pull requests. [PRD-001](../PRD-001.md) defines the approved product scope. See [the roadmap](../../FUTURE_PLANNING.md) for its relationship to this plan.

## Six priorities for one engine

| Priority | Design decision | Where to start |
| --- | --- | --- |
| Learn | Offer a guided entry at any level. Keep caregiver support independent of skill. | [Seven activities](#seven-activities-across-five-levels) |
| Practice | Help learners resume, hear a difference and choose one change. | [A seven-minute session](#a-seven-minute-session-on-a-phone) |
| Teach | Reuse the same objective in the demonstration, handout and next lesson. | [Teacher guide](teaching-pilot.md) |
| Create | Let learners transform an idea and explain a musical choice. | [Six-week unit](#a-six-week-harmony-unit-to-try-next) |
| Collaborate | Give a group complementary parts to play together in the room. | [Group adaptations](#use-the-same-material-in-different-rooms) |
| Accessibility | Provide visual, audible and physical ways to respond. Check language, input, screen size and equipment needs. | [Release checks](#release-checks) |

## What would make people come back?

| Who | Reason to open the engine | Evidence of value |
| --- | --- | --- |
| Student | I hear the goal, try it and decide what to change on my next attempt. | I can do it again later with a different ending. |
| Teacher | I model the exercise once and leave a useful assignment in under two minutes. | What I hear next week changes what I teach. |
| Independent player | I can resume a short study and carry its idea into music of my own. | I can identify where I used the skill in a new phrase. |
| Group leader | Everyone works on one musical idea, with different parts and levels of support. | The group can swap roles and still finish together. |

### Three decisions to make now

1. **Start with three teaching studios.** Recruit three teachers and twelve learners for a two-lesson trial. Include voice, a transposing instrument and a shared-device setting. Test the paper version immediately.

2. **Keep one engine.** Add Learn as a guided entry to the existing modes. Let returning musicians jump directly to Étude, Explore or Compose. Keep the familiar tools and existing links working.

3. **Test learning before expanding.** Look for returning learners who can demonstrate the skill independently. Defer accounts, class rosters and automatic marks until evidence justifies the cost.

Timelines assume the staffing described below. All targets are proposed. No classroom results are reported here.

## What we can build on

The first milestone connects a learner’s initial attempt to a useful second lesson. The snapshot below describes the repository at [the reviewed revision](#implementation-references).

### Available at the reviewed revision

Étude, Explore and Compose share a music engine. Practice has looping, tempo controls, a recent-take history and feedback for supported inputs. Ear drills and concept explanations can support review. Existing book and score exporters offer a starting point for printed materials.

GitHub Pages publishes from main. At `b173615` the [Pages workflow](../../.github/workflows/pages.yml) and [Playwright tests](../../e2e/play-route.spec.ts) covered Play, Stop, return navigation and shared-link stability. Those checks observe the interface. A silent output could still pass.

### Work under review

| Work | What exists | Decision before release |
| --- | --- | --- |
| [Draft #8](https://github.com/kajica2/harmonic-study-engine/pull/8) - Ultimate Exercise | Seven activities, five open levels, English and Serbian Latin, caregiver help, a loop studio and local backup. | Keep the work. Resolve its conflict with main and test both hosting paths. Learn is still a draft. |
| [Draft #9](https://github.com/kajica2/harmonic-study-engine/pull/9) - Recovery | Targets the #8 branch. Preserves unreadable progress and offers explicit recovery. | Review it against #8 first. Prove that an edit, reload or failed restore cannot destroy the original. |
| [Draft #6](https://github.com/kajica2/harmonic-study-engine/pull/6) - Offline support | Proposes installation and caching for the app. | Evaluate separately. A saved lesson on a device does not guarantee a cold start without a network. |
| Existing test runs | Pages passed. Separate CI and test workflows did not pass at the same revision. | Reproduce the browser failures and the cancelled macOS run. Check overlap with #7 before changing assertions. |

> **Recording and assessment**<br>
> The main app has recording tools. The draft learning room still needs a way to record, reopen and compare a take for a particular lesson. Its checklist records what a learner reports.

Scope follows PRD-001. Keep the core experience usable without a login, a microphone or a school integration. A server is unnecessary for the first pilot.

## From first sound to next lesson

Proposed entry points are Start a lesson, Continue and Open studio. A teacher’s link opens its own preview. Nobody has to choose a musical persona before hearing the task.

### A seven-minute session on a phone

| Time | What the student sees | What the student does |
| --- | --- | --- |
| 0–1 min | One note, many shapes - “Leave a clear space after each sound.” | Tap Listen. Hear the whole example and see eight pulses. Replay or slow it down. |
| 1–2 min | “Echo on one comfortable sound.” | Hum, use an instrument or hold the touch pad. Skip singing if that works better. |
| 2–4 min | “Which ending did you mean?” | Try twice. Keep the beat steady. Listen back locally if available, or ask a partner to point to the gap. |
| 4–6 min | “Change only the last sound.” | Shorten it by one beat and let the remaining pulse continue silently. Try without the model. |
| 6–7 min | “What changed? What will you try next?” | Choose a next action. Keep a private note or mark the paper card. See what will be saved before leaving. |

### Three questions for the next visit

- **Where did I stop?** Offer the same lesson, step, tempo and language on a private device. On a shared device, start a fresh guest session without exposing another learner’s reflections.

- **Can I still do it?** Offer a short attempt before replaying the example. Give help immediately if requested. A missed day never locks a student out.

- **Where else can I use this?** At the next lesson, try a different rhythm with the same deliberate silence. A solo learner can record or describe the difference, then make a two-bar idea in Explore.

> **Why this exercise**<br>
> The musical target is control of space. A student can demonstrate it without matching a particular pitch, reading staff notation, granting microphone access or owning an instrument.

## Seven activities across five levels

Use the seven draft activities as a small teaching collection. Let people choose a starting point by what they want to do. These are proposed teaching routes through the existing material.

| Starting point | Activity and teaching focus | Demonstration away from the model |
| --- | --- | --- |
| First sounds | Tap the swing - Feel a steady pulse under a long–short call. | Answer with a changed ending. Keep the pulse going through a silent beat. |
| First sounds | A room full of sound - Notice how two sounds decay. | Make a two-sound groove. Change position and describe what changed. |
| Foundation | One note, many shapes - Separate the release from the next attack. | Change the length of the last sound and keep the same beat. |
| Foundation | The bass is a melody - Hear a root and fifth as a part. | Trade pulse and bass roles. Re-enter together after one silent bar. |
| Intermediate | Pentatonics, an open door - Hear a line above an open voicing. | Answer with three pitches. Explain how the bass changes what you hear. |
| Advanced | Move the motive - Change the point of entry. | Move the entrance and ask a partner which part of the idea stayed recognizable. |
| Open study | Your own small world - Arrange a short original idea. | Make two versions. Play them for a listener and explain one choice. |

### Make the harmony audible

For the intermediate study, start with concert D minor pentatonic. A B-flat trumpet reads E minor pentatonic. Hear the D–A–E backing before naming it. Ask what changes when one voice drops out. Test pitches and octaves before printing parts.

### Release a lesson only when it can be taught

Require a stable ID and revision, an original or cleared model, one objective, a worked example, a simpler response, a creative variation and an independent check. Have a musician and a language reviewer verify each edition. Film the first three examples only after the activities work with a live teacher.

## Teaching in private lessons and groups

Give the teacher a short path from demonstration to next week’s decision. Start with a card and an in-person return. Add digital exchange after the local experience is reliable.

### Design the handoff around decisions

1. **Choose one target.** Pick a template and set one goal, the tempo and an optional challenge. Preview the sound, learner wording and printed part. Save the template locally without a student name.

2. **Send the smallest useful instruction.** Use the printed card now. Later, offer a checked lesson link or QR code alongside readable text. The teacher previews the exact student view in a fresh session.

3. **Let the learner decide what returns.** Bring a marked card, demonstrate live or explicitly select one take. Start with the goal, what changed and a question. Keep unrelated history and private notes on the device.

4. **Choose what to teach next.** Listen once without a cue. If the gap disappears, model the release and simplify. If it holds, change the rhythm. If it transfers, ask the student to teach the idea to a partner.

### Use the same material in different rooms

| Setting | Adaptation | Evidence |
| --- | --- | --- |
| Home or caregiver | Trade leader and echo roles. Ask “Where did you hear the quiet?” Let the learner choose the speed. | Learner leads the next call. Caregiver support stays optional at every level. |
| Mixed ensemble | In eight minutes, split into pulse, single-note and listening groups. Rotate roles and remove the pulse once. | Listeners point to the release. Players agree on the next entrance. |
| Independent study | Save a private reminder. At the next visit, try before listening, compare, then create. | Keep one sentence or a chosen take, with an option to delete it. |

> **How to describe progress**<br>
> “I tried it”, “the device detected a note” and “my teacher heard control” are three different observations. Keep their labels and never turn them into a single grade.

## The first 90 days

Assume one engineer, one music educator and part-time design and testing support. Treat these as planning windows. If time is tight, stop at a working local lesson and keep the paper trial.

| When and who | Deliverable | Exit test |
| --- | --- | --- |
| Days 1–10 - Product + teaching | Run the paper lesson first. Observe an unassisted start, the student’s own explanation and a new example at the next meeting. Audit drafts in parallel. | Write down where people needed help. Revise confusing prompts before building them. |
| Days 11–30 - Engineering + QA - UE-01 / 02 | Reconcile #9 with #8 and current main in a preview. Restore the learner’s chosen step, tempo and language. Add guest use and reliable return links. | Pass recovery, route and phone checks. A learner can leave and return without losing work on a private device. |
| Days 31–55 - Audio + QA - UE-10 | Record one optional local take. Replay, close, reopen, download and delete. Keep a no-mic path throughout. | Real Android and iPhone checks pass. Interruptions release the mic. Full storage offers a download. |
| Days 56–75 - Educator + audio - UE-20 | Replay one moment, prompt one change and try again. Begin with student-selected moments. Test analysis separately. | A learner can explain the change. Silence or noisy input yields a retry, never a low mark. |
| Days 76–90 - Product + teaching | Repeat with the same lesson on phones, using the printable card as backup. Compare with the first trial. Review evidence and choose one next investment. | Apply the [pilot decision rules](#pilot-measures). Record issues by device and access need. Keep unproven features out of release. |

### Beyond day 90, in dependency order

UE-30 / Connect editable notation and print to the same musical data. Verify that edits survive reopening and the sounding result matches the part.

UE-40 / Expand accessible packs and test offline reopen. UE-50 / Pilot teacher assignments and selective returns only after the destination, consent process and deletion rules are agreed.

> **If time is short**<br>
> Defer film production, extra languages, automatic analysis and managed classrooms. Protect the audible model, independent retry, recovery and accessible paper alternative.

## Reusable components and checks

Keep the existing modes. Add small, replaceable components around the same lesson and performance data. Keep changes to the main application shell small.

| Component | Reuse or extend | Acceptance example |
| --- | --- | --- |
| Lesson and routes | Use the draft catalog and model. Resolve every link against the app base. Emit a static Learn entry alongside Play. | Reload /learn/ and /play/ at the root and under the Pages project path. Open the engine at 52 BPM and return to the same step. |
| Practice setup | Keep ordinary shared URLs unchanged. Add an explicit, versioned assignment with a lesson revision, tempo, task and optional role. | A device saved at 120 opens an assigned 60. Leaving restores 120. An unknown version shows a readable fallback. |
| Local progress | Use the draft persistence boundary and #9. Keep guest data separate. Validate imports before writing. | Corrupt data survives an edit and reload. Cancel leaves it intact. Only a confirmed replacement or validated restore changes it. |
| Recording and review | Implement the draft recorder, take storage and review interfaces independently. Save audio in IndexedDB with the lesson revision and actual format. | Deny permission, interrupt, stop twice, fill storage and delete. Compare compatible takes only. A backup lists what it excludes. |
| Notation and print | Use one sounding pitch model. Reuse score and book exports through the notation interface. Preserve expressive timing separately. | Concert D4 reads E4 for B-flat trumpet and B4 for E-flat alto. Confirm written range, screen, print, playback and reimport. |

### Decide what the engine handoff means

Only two of the seven draft activities specify an engine path. Label related material “Try a related study”. Reserve “Play this exact exercise” for a verified match of events, tempo and instrument. Never silently replace a missing study with the last one opened.

> **Privacy by default**<br>
> Keep names, recordings, reflections and contact details out of links and analytics. Use an explicit preview for any export. On shared devices, provide a clear end-session action and verify the next learner cannot see prior work.

## Pilot measures

Run two lessons about a week apart with three teachers and four learners each. Proposed thresholds guide a small pilot. They are neither population estimates nor current results.

### Can the learner use the skill independently?

At lesson two, give a new rhythm once, then remove the model. Count a learner as independent if they deliberately change the last release and keep the pulse without a further cue. Count each learner once. Show absent, unobserved and supported attempts separately.

| Question | Measure | Proposed decision rule |
| --- | --- | --- |
| Can they use the skill later? | Independent transfer divided by all 12 enrolled. Also report the number assessed. | Aim for at least 8 of 12. If fewer, review missed visits separately from musical difficulty. |
| Is starting easy? | From opening the card or lesson to the first purposeful response, with no extra adult guidance. | At least 10 of 12 within 60 seconds. If slower, shorten the first instruction and retest. |
| Do learners come back? | Learners reporting a second practice day before lesson two. Label this self-report. | Aim for 9 of 12. If low, improve the reminder and make resuming simpler. |
| Would teachers reuse it? | Time from template selection to a ready handout. Ask who actually assigns it again. | Median under two minutes across three teachers. At least two reuse it without prompting. |
| Can everyone participate? | Record barriers by input, language and device. Capture assistance without identifying the learner. | Stop release for any data loss, private disclosure, incorrect part, silent model or blocked essential task. |

### Interpret the result before adding features

If students return but the pulse collapses, revise the demonstration and response gap. If learning is strong but teachers spend too long preparing, improve templates. If both succeed and safety checks pass, test one contrasting lesson in a different setting.

Use the [blank tally sheet](teaching-pilot.md#pilot-worksheet). Obtain appropriate permission before involving learners, including guardian and school approval where required. Start without student accounts, recordings or tracking. Set a date to discard working notes and retain only the agreed summary.

## Release checks

Keep the first public release small enough to test thoroughly. Give teachers something they can use immediately and a clear reason to return with a second group.

### What must pass before inviting a class

1. **Real sound and real devices.** Keep the Chromium checks. Add a deterministic audio render with a non-silent reference and a quiet interval after Stop. Listen on iPhone Safari and Android Chrome, including interruption, mute, headphone changes and a second play.

2. **Access without special equipment.** Check a 320-pixel layout, 200% zoom, keyboard, visible focus, screen reader names, reduced motion and non-color cues. Aim for WCAG 2.2 AA. Offer a visual pulse, text description and an equivalent timing task. Verify with users.

3. **Musical correctness.** Test count-in, tempo changes, joins and a sub-loop wrapping repeatedly over changing chords. Verify pitch in the intended octave. A musician signs off on the model, the simpler version and the printout.

4. **A reversible release.** Keep previews separate. Run type checks, unit tests, both builds and relevant browser checks. Verify the live revision and deep links. Roll back a failing build while preserving saved work. Never force a storage reset.

### How the first ten teachers find value

Start with the three pilot teachers. After the pilot passes, invite seven more through opt-in demonstrations. Give each a seven-minute example, a printable card and a reusable template. Ask for a second assignment and one observed difficulty before expanding the catalog.

Keep one complete starter lesson available without signup. Consider studio packs or school support only after teachers repeatedly request a specific time-saving service. Keep practice history independent of any purchase.

> **This week**<br>
> Print the companion card. Ask a learner to start from the card first. Then let the teacher model the eight beats and watch the learner try again. Book the second lesson before they leave. Use the first hesitation to choose the first edit.

## Months 4 to 12

If the pilot works, test whether teachers can build a term from the same tools. Expand along two dimensions, musical depth and teaching context. Review the evidence at each step.

### A six-week harmony unit to try next

| Weeks | Common musical question | Different ways to answer |
| --- | --- | --- |
| 1–2 - Ear and pulse | “Can I feel when the bass comes home?” First sing or tap the arrival. Compare a held bass with a moving one. | A beginner marks the beat of arrival. A bass player chooses the approach. A pianist plays both versions for a partner. |
| 3–4 - Harmony | “Which voice makes the change clear?” Hear G7 resolve to C major. Isolate B rising to C and F falling to E. | Sing one line. Trade the two lines with a partner. An advanced player keeps the resolutions while changing the voicing. |
| 5–6 - Creation | “Can I make a new ending sound settled?” Invent a short phrase. Practise a related Étude and compare two original endings in Compose. | Perform, tap the arrival or present an arrangement. Try another key or register without the example. Explain the choice to a listener. |

### What to build as the audience widens

1. **Months 4–6 / A teacher can make a variant.** Duplicate a reviewed template, change one constraint, preview by instrument and export a readable part. Filter by goal, time, difficulty and equipment. Check that a second teacher can run the unit without its author.

2. **Months 7–9 / A group can rehearse together.** Test one projected view with a large count-in, role cards and offline access to a cleared pack. Observe a mixed-level group swapping parts without separate logins or individual devices.

3. **Months 10–12 / A studio can reuse a term.** Pilot a private collection of lesson versions and chosen examples. Ask which teaching decision requires saved data. Consider school accounts only after a separate security, safeguarding, support and cost review.

> **The longer-term test**<br>
> Would a teacher choose the engine again next term, and can a student take a musical idea into an unfamiliar piece without the app? Check both before expanding further.

## Implementation references

Check the linked pull requests for updates before starting a development branch. The review used main at [`b173615`](https://github.com/kajica2/harmonic-study-engine/commit/b173615eb88ca98f900cec2a66fd3fc3934f1c91), the learning draft at [`b35a1cc`](https://github.com/kajica2/harmonic-study-engine/commit/b35a1cc2badea46506263db5a764c734bdba5417) and recovery at [`5e0d429`](https://github.com/kajica2/harmonic-study-engine/commit/5e0d429dee82f36630cb936764ead35c374138dd).

### First engineering task

Keep the learner’s place across a trip to the engine. Verify these steps in a preview before publishing Learn.

- [ ] Review recovery in [#9](https://github.com/kajica2/harmonic-study-engine/pull/9) against its base in [#8](https://github.com/kajica2/harmonic-study-engine/pull/8). Preserve the project-relative Play route when resolving conflicts with `main`.
- [ ] Test direct loads and refreshes at both the domain root and the GitHub Pages project path. Confirm existing Play links and the return to the home screen still work.
- [ ] Open **One note, many shapes**, switch language, change 60 to 52 BPM and leave for related practice. Check that the engine receives 52 BPM.
- [ ] Return on a private device. Confirm the same lesson, revision, step, language and 52 BPM. Verify that ending a guest session leaves no prior work visible.
- [ ] Load an invalid save, edit the temporary session and reload. Verify the original bytes survive a cancelled replacement and a failed restore.

Include a clean browser, a returning device, an unreadable save and a guest session. Document the route and storage decisions in the existing backlog. Attach a short test record to the review. Do not merge drafts until their changes work together in preview.

### Product and implementation references

- [PRD-001 / Approved modes, exclusions and accessibility](https://github.com/kajica2/harmonic-study-engine/blob/b173615eb88ca98f900cec2a66fd3fc3934f1c91/docs/PRD-001.md)
- [Draft #8 / Ultimate Exercise and its development foundation](https://github.com/kajica2/harmonic-study-engine/pull/8)
- [Draft #9 / Progress recovery on the learning branch](https://github.com/kajica2/harmonic-study-engine/pull/9)
- [Learning backlog / UE-01 through UE-50](https://github.com/kajica2/harmonic-study-engine/blob/b35a1cc2badea46506263db5a764c734bdba5417/docs/ULTIMATE-EXERCISE-BACKLOG.md)
- [Seed catalog / Seven activities and reference events](https://github.com/kajica2/harmonic-study-engine/blob/b35a1cc2badea46506263db5a764c734bdba5417/src/learning/catalog.ts)
- [Practice URL rules / Defaults and saved settings](https://github.com/kajica2/harmonic-study-engine/blob/b173615eb88ca98f900cec2a66fd3fc3934f1c91/src/lib/practiceUrl.ts)
- [Draft #6 / Installation and offline caching](https://github.com/kajica2/harmonic-study-engine/pull/6)
- [PR #7 / Browser assertions to compare with the draft](https://github.com/kajica2/harmonic-study-engine/pull/7)

### Release evidence at the reviewed revision

- [Pages deployment / Passed](https://github.com/kajica2/harmonic-study-engine/actions/runs/52398654503)
- [CI / End-to-end test step failed](https://github.com/kajica2/harmonic-study-engine/actions/runs/52398653879)
- [Test workflow / Unsuccessful run with macOS job cancelled](https://github.com/kajica2/harmonic-study-engine/actions/runs/52398653876)

The companion pilot uses the eight-beat pattern from one-note-many-shapes. The teaching sequence, transfer prompt and pilot targets are proposals. No draft was published as part of this review.
