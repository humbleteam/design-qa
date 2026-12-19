# Changelog

## [1.18.0] - 2026-12-19

- `README.md` FAQ: new answer on a PR that changes several screens. One table, fix list and verdict line per screen; coverage stays per screen and is never added up; a failure with the same cause on several screens keeps a fix line on each and points at the shared fix; one closing PR line, blocked and naming the screens if any is FAIL, otherwise each screen's verdict and coverage listed. The README now carries the rule `SKILL.md` gained in 1.17.0.

## [1.17.0] - 2026-12-14

- `SKILL.md` edge case: a PR that changes several screens. The gate runs once per screen, with its own table, fix list and verdict line; coverage stays per screen and is never summed; a cause shared across screens keeps a fix line on each screen and names the shared fix; one closing PR line is blocked if any screen is FAIL and otherwise lists each screen's verdict and coverage rather than merging them into one word.

## [1.16.0] - 2026-12-09

- `README.md` FAQ: new answer on running the gate on a screen recording instead of screenshots. States the recording reaches are evidence for Component states and Keyboard, cited by timestamp; states it never reaches stay not verifiable; contrast from a compressed frame is called only far from its threshold, and a near-threshold pair waits for a still or the CSS. The README now carries the rule `SKILL.md` gained in 1.14.0 and the checklist in 1.15.0.

## [1.15.0] - 2026-12-04

- `references/qa-checklist.md` Contrast box: every pair is sampled from a still screenshot or read from the CSS. A pair sampled from a compressed video frame is ticked only when it clears or misses its threshold by a wide margin; a pair close to it stays unticked until a still or the CSS confirms the value. The manual checklist now carries the screen-recording rule `SKILL.md` gained in 1.14.0.

## [1.14.0] - 2026-11-29

- `SKILL.md` edge case: a screen recording as input. States reached in the recording count as evidence, cited by timestamp; states it never reaches stay N/V; contrast from a compressed frame is called only when it clears or misses the threshold by a wide margin.

## [1.13.0] - 2026-11-24

- `README.md` FAQ: new answer on running the gate against a Figma design before code exists. An exported frame is a screenshot input (Step 1), so it gets the static-state coverage Step 2 allows, states the image cannot show are reported as not verifiable with the frame or code that would finish them, and a description alone still does not run the gate.

## [1.12.3] - 2026-11-19

- `SKILL.md` and `references/qa-checklist.md` both place every category in one of three buckets - counted, not verifiable, and failed but unfinished - and require the three to add up to six. The README's how-it-works section named only the first two, so a reader working from it alone had nowhere to put a section that found a failure on its first box and never read the rest, and could take it as counted. Logged on 11-06 and taken today.
- The section now carries a bullet naming all three buckets, what puts a category in each, and why the third is named separately on the verdict line. The second worked example already shows the case (Contrast, FAIL with two pairs unsampled) and needs no change.
- Patch: nothing about the gate moved. No rung, severity or coverage rule changed.

## [1.12.2] - 2026-11-06

- The README's verdict ladder keyed all five rungs it named to coverage and left FAIL out of the list, so the one rung coverage does not qualify was the one the ladder never stated. Read on its own the bullet was not merely incomplete, it was wrong on the case that matters most: "a run with findings and gaps comes back PASS WITH FOLLOW-UPS AND GAPS" takes a P0 as a finding, so a merge-blocking breach found in a partly checked screen reached a pass word, in the same bullet that opens by saying a gate rounding uncertainty up to "pass" isn't a gate.
- `SKILL.md` and `references/qa-checklist.md` were both already right, which is why the defect sat in the README alone. The rung list in Step 4 gives FAIL as "one or more P0 issues anywhere" with no coverage condition and carries "no P0" on each of the other five, and the reference's roll-up table says it in words under itself: coverage qualifies both columns and FAIL is the one word it leaves alone, because a P0 blocks the merge at any coverage.
- The bullet now states FAIL first, as the rung one or more P0 issues reaches at any coverage, says the count leaves that rung alone and why, and puts the remaining five under an explicit "with no P0", which is the condition that makes them exclusive. The five keep their own wording and order.
- Patch rather than minor: nothing about the gate moved. The verdict logic, the six rungs and their conditions are unchanged in SKILL.md and in the reference, and no example's verdict line changes - the three worked examples already read FAIL with their P0 counts.

## [1.12.1] - 2026-10-28

- The README's how-it-works bullet on the verdict named four of the six rungs - PASS, PASS WITH GAPS, PASS WITH FOLLOW-UPS AND GAPS, NOT VERIFIABLE - with FAIL stated in two other bullets, which left PASS WITH FOLLOW-UPS as the one rung the README never stated. Logged on 10-23 and taken today.
- The missing rung is the commonest result a full-coverage run on a real PR reaches: six categories checked, no P0, a P1 or two in the fix list. That bullet is the only verdict ladder a README reader meets, so a reader working from it alone had nothing to call that run but PASS.
- With the rung absent, PASS's stated condition did not have to be exclusive, and it was not. "PASS needs all six categories actually checked" is equally true of PASS WITH FOLLOW-UPS, and the two are separated by findings rather than by coverage. The bullet now carries the clean half as well - all six checked and nothing found at any severity - which is the condition the rung list in SKILL.md and the roll-up table in `references/qa-checklist.md` both already state.
- Nothing about the gate moved. No rung, condition, severity or coverage rule changed, and the reference checklist's roll-up table already named all six rungs correctly, which is why the defect sat in the README alone.
- Seen and not taken, for the next run on this repo: the bullet now lists five rungs and keys every one of them to coverage, without saying that FAIL is the one the count leaves alone. `references/qa-checklist.md` says it in words under its table and SKILL.md says coverage qualifies every rung whose first word is PASS, so the README is the only place the ladder can still be read as six rungs the count all moves.

## [1.12.0] - 2026-10-23

- `N/V` was expanded once, in Step 2, and then printed bare in every place a reader actually meets it: the Step 4 status table, the second worked example, and the roll-up rule in `references/qa-checklist.md`. Logged on 10-18 and taken today.
- Distance to the key was not the problem; the key was absent from the artifact. The report is written to be pasted into a PR description or a ticket, and the checklist says at the top to copy its tables into a PR or a ticket and work them by hand. In both of those places the skill is nowhere in reach, so a reader meeting the output first has nothing to expand the abbreviation from.
- The output now carries its own key. One line under the status table, `N/V = not verifiable from this input`, printed whenever a status cell reads N/V and dropped when none does. The condition sits in the template rather than in a note about it, because a key to a symbol that is not on the page is the other way to make a reader stop.
- The second worked example gains the line, where three of six cells read N/V. The first does not: its six cells are PASS and FAIL only, checked rather than assumed.
- `references/qa-checklist.md` expands the abbreviation at its first use in the coverage reference, in the same parenthetical form Step 2 uses, since that file travels on its own.
- Nothing about the gate moved. No rung, severity, roll-up rule or coverage count changed, and the verdict line is untouched - it spells "Not verifiable" out in words, which is why the status table was the one place the short form stood alone.
- Seen and not taken, for the next run on this repo: the README's how-it-works bullet on the verdict names four of the six rungs - PASS, PASS WITH GAPS, PASS WITH FOLLOW-UPS AND GAPS, NOT VERIFIABLE - and FAIL is named in a later bullet, which leaves PASS WITH FOLLOW-UPS, the result of a fully covered run that found a P1 or a P2, as the one rung the README never states.

## [1.11.0] - 2026-10-18

- The verdict line ended `Fix P0s before merge.` and 1.9.0 had already established the case where that instruction cannot be followed: a P0 whose real fix is larger than the merge - a keyboard trap inside a vendor date picker, a contrast breach carried by a design-system token - where Step 3 asks After to state the real fix at its real size. The skill named the conflict in two places and took no position on it, deferred twice before this run.
- Both ways of making the old line read true were already failures the skill names elsewhere, which is what settles it. Shrinking the After until it fits the hour bound is the workaround Step 3 rules out, and re-tagging the P0 as P1 so the verdict leaves FAIL breaks the rule that a tag tracks the criterion breached and not the calendar its fix lands on. With neither available, the instruction was the thing that had to move.
- The line now states the condition and names the one exit: the merge is blocked until each P0 is closed or recorded as an accepted breach - the criterion, the real fix at its real size, an owner, and the interim mitigation where Step 3 produced one. Accepting a breach is the team's call and the gate does not make it; the gate's output is that the record exists and still reads as a breach. A P0 written at its real size is also named on the verdict line with where its fix lands, so a blocked merge is not read against a fix list that does not contain the blocker.
- An accepted breach moves nothing else. The verdict stays FAIL, the tag stays P0, the fix line stays in the list, and coverage is untouched, because the screen was inspected exactly as well either way. A breach filed as a pass is a breach nobody tracks, which is the workaround failure arriving one line further down.
- `Verdict logic - first match wins` is now `Verdict logic - the six rungs`. 1.10.0 made all six rungs mutually exclusive and said in the paragraph below that the order of the lines cannot decide a run, which left the heading promising a property nothing depends on and telling a reader the order matters.
- New edge case, a new How it works bullet, and a `What FAIL asks of the merge` section in both `SKILL.md` and `references/qa-checklist.md`, the reference carrying it as four boxes. The FAQ answer on a P0 larger than an hour now renders the verdict line in that shape, since neither worked example has a structural P0 and the branch had no rendered instance anywhere in the repo.
- Both worked-example verdict lines carry the new wording and say their P0s close in the PR. No severity rule, roll-up rule, ladder rung or coverage count moved - verified.
- Seen and not taken: the N/V abbreviation is expanded on first use in Step 2 and used bare in the Step 4 template and the edge cases, while the rendered examples print it in the table with no key, so a reader meeting the output before the skill has nothing to expand it from.

## [1.10.0] - 2026-10-13

- A run with findings and a coverage gap has its own verdict, `PASS WITH FOLLOW-UPS AND
  GAPS`. Coverage vetoed one word only: `PASS` needed `Coverage: 6/6` and a clean run
  below six came back `PASS WITH GAPS`, while every run with a P1 or P2 and no P0 came
  back `PASS WITH FOLLOW-UPS` at any coverage. So one P2 found in the one category a
  screenshot can finish took the same four words as a screen that cleared all six, and the
  words are what a merge gate reads. The count was printed on the verdict line in both
  runs, which is why the gap was easy to miss and did not make it harmless: the number
  said the screen had not been looked at and the word said it had passed with follow-ups.
  The ladder now states a coverage condition on every rung, so its six rungs are mutually
  exclusive and first-match-wins cannot decide a run, and the two questions it answers -
  did anything fail, and was everything looked at - have one word each per outcome. The
  coverage reference table in `references/qa-checklist.md` carried the asymmetry in plain
  sight, with the issues-found column giving one answer on all three coverage rows while
  the no-issues column changed on every one; both columns now change at the 6-of-6 line,
  and `FAIL` is the one word coverage leaves alone, because a P0 blocks the merge whatever
  else was seen. The partly inspected category edge case gains the findings branch, and
  the README's verdict bullet names the new rung. No severity rule, roll-up rule or
  coverage count changed, and both worked examples end `FAIL`, so neither moved.

## [1.9.0] - 2026-10-06

- A P0 whose fix is not an hour of work now has somewhere to be written. The fix shape
  asked for an `After: <concrete fix, implementable in under an hour>` with no branch for
  the case where the real fix is larger, and P0 is the tag most likely to be larger,
  because a binary criterion breach is often structural: a keyboard trap inside a
  third-party widget is closed by patching or replacing the widget, and a contrast breach
  carried by a design-system token is closed in the token set and at every call site. So
  the one severity that forces the verdict to FAIL and blocks a merge was the one severity
  whose fix the output shape could not describe.
- The three ways out were all wrong. Dropping the line is already illegal twice over, in
  the severity rules (`the category already reported FAIL, so a fix list without it
  contradicts the table directly above it`) and in `references/qa-checklist.md`. Writing a
  workaround small enough to fit the bound reports a P0 as fixed while the breach is still
  live, directly under a verdict line that says to fix P0s before merge. Stretching the
  bound silently leaves it meaning nothing anywhere it is applied.
- The bound now reads as what it is. `After` takes a fix implementable in under an hour,
  or the real fix at its real size when it is larger, stated with what it touches. The
  hour is there to keep a fix concrete - `improve keyboard support` is not a fix - and it
  is not a test a finding has to pass to be reported. An interim mitigation may ride along
  on the same line, labeled as holding the line rather than closing it, under the real fix
  and never in place of it.
- Both surfaces that stated the bound moved together: the fix template in Step 3 and the
  README's `How it works` restatement. New FAQ answer, `What if a P0's fix takes longer
  than an hour?`, carries the case for readers who never open SKILL.md. No severity,
  verdict or coverage rule changed - a P0 is still a P0, the verdict is still FAIL, and the
  fix list still carries a line for every failure in the table.

## [1.8.0] - 2026-09-30

- The fix list is ordered, not capped. Step 3 closed with `Cap the list at the
  most-impactful items if there are many`, one paragraph after the severity rules call
  dropping a reported failure the illegal move: `the category already reported FAIL, so a
  fix list without it contradicts the table directly above it`. Step 2 says the same of the
  nine component states, `references/qa-checklist.md` says nothing that failed is left out
  of the fix list, and the README says a missing state cannot be reported in the table and
  then quietly dropped. The cap was the only surface out of step, it was the instruction
  nearest the output shape a reader copies, and `if there are many` carried no number in a
  skill that replaced judgment calls with rules everywhere else.
- Most-impactful now decides order instead of membership: P0 first, then P1, then P2, and
  inside a tag the category order of the table above. Grouping stays as the one move that
  shortens the list, because one fix closes every element it names; failures needing
  separate fixes keep separate lines however many there are.

## [1.7.0] - 2026-09-22

- The verdict-line template in Step 4 carries the third group. It offered two slots -
  `Coverage: <n>/6` and a not-verifiable list - while the prose two paragraphs below it, the
  coverage reference in `references/qa-checklist.md`, and the partial-coverage example in the
  README all require a third: a category that ended FAIL with items still unchecked counts
  toward neither, and the three groups are meant to add up to six. The template was the one
  place a reader copies, and its single `<If n < 6, add:>` condition introduced only the
  not-verifiable list, so a run whose coverage fell short purely because a category failed
  before it finished had to write an empty list or write nothing and leave the numbers short.
- That case is now an edge case, where a reader meets it. The list already carried its
  sibling - a category where some items pass and others cannot be checked - and not the one
  where a failure is found before the category is finished, which is the case the verdict
  line has to report separately and the one the README example spends its closing paragraph
  on.

## [1.6.0] - 2026-09-16

- PASS now asks for `Coverage: 6/6` instead of "all six categories produced
  evidence". The two are different tests, and the difference is the whole point of
  the roll-up rule added in 1.4.0: a category that resolved two of nine states
  produced evidence while counting nothing toward coverage. The verdict ladder is
  first-match-wins with PASS above PASS WITH GAPS, so on the commonest partial run -
  a screenshot, nothing wrong in what could be seen - the loose condition matched
  first and the run reported PASS under a table showing an N/V cell, with PASS WITH
  GAPS reachable only when a category resolved nothing at all. `references/qa-checklist.md`
  has keyed both verdicts to the coverage count since 1.4.0 and the README says PASS
  needs all six categories actually checked; SKILL.md was the file out of step.
- PASS and PASS WITH GAPS are stated as exclusive conditions, so the order of the two
  lines can no longer decide a run, and the edge case for a half-checked category now
  names the verdict it produces.

## [1.5.0] - 2026-09-11

- The README gains a second worked example: one screenshot, partial coverage. Every
  version since 1.2.0 has written rules for the run that cannot finish - the coverage
  veto, the roll-up precedence, the split evidence cell, `Coverage: 0/6` against NOT
  VERIFIABLE - and the only rendered output in the repo was an HTML/CSS run where all
  six categories resolve. The input the skill documents as its most common one had no
  example of its output anywhere. The new block shows a category reading N/V with two of
  nine states verified, a category reading FAIL on a pair it sampled while two others
  were never sampleable, `Coverage: 2/6`, and a verdict that is still actionable.
- Writing that example truthfully turned up a hole in the verdict line. Coverage counts
  only categories finished to the last item, and the not-verifiable list names only
  categories that are N/V, so a category that ended FAIL with items still unchecked
  appears in neither: `Coverage: 2/6` printed above three named N/V categories leaves a
  fourth unaccounted for, and the reader cannot tell whether it was missed or never
  existed. Step 4 now names those categories on the same line, kept separate from the
  N/V list, so counted plus not verifiable plus failed-before-finishing comes to six.
- `references/qa-checklist.md` carries the same reconciliation under Coverage reference.

## [1.4.0] - 2026-09-06

- A category whose items disagree now resolves by a stated rule. Every category
  checks several things - nine states in category 1, one row per pair in
  category 2, every target in category 3 - and the output table has one status
  cell per category, with no rule for the mixed case. The two available moves
  were both wrong: PASS on a category where two states were read and seven were
  invisible claims a check that never ran, and N/V erases the items that did
  resolve. Status now rolls up by precedence (FAIL if anything failed, else N/V
  if anything is unchecked, else PASS), and the evidence cell names the split.
- Coverage counts the same way. A category counts toward `<n>/6` only when no
  item in it is left unverifiable, whatever its status cell says, so a screenshot
  run can no longer report full coverage on a category it saw one frame of. This
  is the coverage veto the 1.2.0 verdict rules applied between categories, now
  applied inside one.
- `references/qa-checklist.md` carries the roll-up rule under Coverage reference,
  where the nine boxes of section 1 make the mixed case concrete for a manual run.
- `Coverage: 0/6` and the NOT VERIFIABLE verdict are now stated as different
  tests. Under the stricter count a run can read a few items across several
  categories, finish none of them, and report 0 while having found something
  real, so NOT VERIFIABLE is now reserved for the run where no item anywhere
  resolved. Without that split, a P1 found in a half-read category would have
  been reported as a gate that never ran.
- The README's screenshot usage line said states and keyboard come back "mostly"
  not verifiable, which was the ambiguity in one word. Under the roll-up rule
  they come back not verifiable, and the How-it-works list says why.

## [1.3.0] - 2026-08-18

- Every component-state failure now has a severity bucket. Step 2 checks nine
  states and mandates a FAIL when an interactive component has no rule for one
  of them, while Step 3 named only two: focus (P0) and loading/empty/error
  (P1). Hover, active, disabled and long content matched nothing, so a stated
  FAIL had to be dropped from the fix list or promoted to P0 by citing a
  success criterion that does not cover it. Added a state-to-severity map and a
  P1 default for anything it does not name, with promotion to P0 ruled out.
- `references/qa-checklist.md` carries the same map under Severity reference.
- Corrected the contrast ratio in the README example: #8a8a8a on #ffffff is
  3.45:1, not 2.8:1, by the relative-luminance formula this repo ships in
  `references/qa-checklist.md`. The suggested fix now states the ratio of each
  replacement color it names.
- The README example listed a missing `:disabled` rule as evidence for the
  component-states FAIL and then had no fix line for it - the bug above in
  miniature. It gains one.

## [1.2.0] - 2026-08-11

- Verdict logic now depends on coverage, closing a hole that let a fail-closed
  gate return PASS without checking anything: an artifact supporting none of
  the six categories produced no issues, and "zero issues across every
  category that had evidence" was vacuously true. Two verdicts added -
  NOT VERIFIABLE (no category produced evidence) and PASS WITH GAPS (clean run,
  some categories not verifiable) - and PASS now requires all six categories to
  have been checked.
- Every verdict line carries `Coverage: <n>/6 categories verifiable`, whatever
  the verdict.
- Edge case: a screenshot at an unstated scale with no legible text and no
  sampleable fill supports no category - the empty fix list means nothing was
  checked, not that nothing was wrong.
- `references/qa-checklist.md` gains a coverage reference table mapping
  coverage against findings to the five verdicts.

## [1.1.0] - 2026-08-05

- FAQ: answer where this gate sits next to axe-core and Lighthouse - scanners
  stay in CI as the floor, this gate covers the three categories a rule engine
  cannot report (states never built, tab order that reads wrong, error copy
  that omits the next step).

## [1.0.0] - 2026-07-12

- Initial release: six-category QA gate (component states, contrast, touch
  targets, responsive, keyboard, copy) with a pass/fail table and a
  severity-tagged Before/After fix list.
- Fail-closed verdict logic - any P0 issue forces a FAIL; categories with no
  supporting evidence are reported as not verifiable, never rounded to pass.
- `references/qa-checklist.md` - the full gate as a standalone copy-paste
  markdown checklist, including the WCAG relative-luminance contrast formula.
