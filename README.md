<div align="center">

<h1>Design QA</h1>

**A pre-ship design QA gate for Claude Code: check any screen's states, WCAG contrast, touch targets, breakpoints, and keyboard paths, and get a pass/fail table with a fix list before it merges.**

[![CI](https://img.shields.io/github/actions/workflow/status/humbleteam/design-qa/validate.yml?branch=main&style=for-the-badge&logo=github&label=CI)](https://github.com/humbleteam/design-qa/actions/workflows/validate.yml)
[![GitHub stars](https://img.shields.io/github/stars/humbleteam/design-qa?style=for-the-badge&logo=github&color=181717)](https://github.com/humbleteam/design-qa/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/humbleteam/design-qa?style=for-the-badge&color=339933)](https://github.com/humbleteam/design-qa/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/humbleteam/design-qa/blob/main/SKILL.md)

</div>

Design QA is a Claude Code skill that runs a fixed six-category gate -
states, contrast, touch targets, responsive behavior, keyboard access, and
copy - against a screenshot, a live URL, or a PR's HTML/CSS. It returns a
pass/fail table, a severity-tagged fix list, and one verdict line, so a
screen either clears the gate or gets a specific, checkable reason it didn't.

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Example output](#example-output)
- [How it works](#how-it-works)
- [How is this different from just asking the model?](#how-is-this-different-from-just-asking-the-model)
- [FAQ](#faq)
- [Related skills](#related-skills)
- [Who maintains this](#who-maintains-this)

## What it does

- Runs six fixed categories every time - states, contrast, touch targets,
  responsive behavior, keyboard access, copy - so a pass never skips one.
- Computes contrast against WCAG 2.2 SC 1.4.3 (text, 4.5:1) and SC 1.4.11
  (non-text, 3:1) with the relative-luminance formula, not by eye.
- Checks touch targets against SC 2.5.8's 24x24 CSS px floor, and flags
  anything under the 44px platform comfort size separately.
- Checks reflow at 320px width (SC 1.4.10), focus visibility (SC 2.4.7),
  and keyboard traps (SC 2.1.2).
- Marks any category the input can't support as "not verifiable" - a
  screenshot can't prove a hover exists.
- Tags every failure P0/P1/P2 and gives a fail-closed verdict: any P0
  forces a FAIL.

## Quick start

**Personal install** (available in every project):

```bash
git clone https://github.com/humbleteam/design-qa ~/.claude/skills/design-qa
```

**Project install** (checked into one repo, shared with your team):

```bash
git clone https://github.com/humbleteam/design-qa .claude/skills/design-qa
```

**Other agents** (Cursor, Codex, or any LLM agent): the skill is plain
[Agent Skills](https://github.com/humbleteam/design-qa/blob/main/SKILL.md) markdown.
Paste `SKILL.md` into the system prompt or a project rules file.

**Verify:** restart Claude Code, then ask it to list its available skills -
`design-qa` should appear, loaded from `~/.claude/skills/` or
`.claude/skills/`.

## Usage

- "QA this screenshot before we ship it" - runs the full gate against a
  pasted image; states and keyboard come back "not verifiable" with a note
  on what would unlock them, since one static frame shows one of the nine
  states and none of the keyboard behavior.
- "Run a design QA pass on this PR" - point it at the changed HTML/CSS
  files; every category is fully checkable from source.
- "Is humbleteam.com/pricing ready to ship at mobile width?" - point it at
  a live URL; if a browser tool is available it resizes the viewport and
  drives focus order directly.

## Example output

Two runs, both illustrative examples rather than real audits of any product. The first
reads HTML/CSS, where every category is checkable. The second reads one screenshot, which
is the input most of these runs actually get, and where the interesting part is what the
gate does with the categories it cannot finish.

### HTML/CSS input - full coverage

```
# Design QA - checkout-summary.html

| Category | Status | Evidence |
|---|---|---|
| Component states | FAIL | No `:disabled` or `.error` rule for the promo input |
| Contrast | FAIL | Body text #8a8a8a on #ffffff = 3.45:1 (needs 4.5:1) |
| Touch targets | PASS | All buttons >= 44x44 CSS px |
| Responsive | FAIL | Fixed `min-width: 400px` overflows at 320px |
| Keyboard | FAIL | `.promo-input:focus { outline: none; }`, no replacement |
| Copy | PASS | Error copy states cause and next step |

## Fixes

1. Body text fails contrast - P0
   Before: #8a8a8a on #ffffff = 3.45:1
   After: darken to #767676 (4.54:1) or #6b6b6b (5.33:1)

2. Summary card overflows at 320px - P0
   Before: `.summary-card { min-width: 400px; }`
   After: replace with `min-width: 0; width: 100%;` and let the grid handle sizing

3. Promo input has no visible focus state - P0
   Before: `outline: none` with no replacement
   After: add `:focus-visible { outline: 2px solid #2563eb; outline-offset: 2px; }`

4. Promo input has no error state - P1
   Before: invalid codes submit silently
   After: add an `.error` class with a red border and inline message

5. Promo input has no disabled state - P1
   Before: no `:disabled` rule - the field looks editable while the order
   is submitting, and typing into it is silently discarded
   After: add `:disabled { background: #f1f1f1; color: #6b6b6b; cursor: not-allowed; }`
   (4.72:1, still legible) and set the attribute for the duration of the request

**Verdict: FAIL** - 3 P0 issues (contrast, responsive, keyboard). The merge is
blocked until each is closed or recorded as an accepted breach. All three close
in this PR.
Coverage: 6/6 categories verifiable.
```

### Single screenshot - partial coverage

One frame of a settings panel, with the capture width stated as 1440px so targets can be
measured against a real scale. Three categories cannot be finished from an image at all,
contrast finds a failure and then runs out of sampleable pairs, and the run still returns
a verdict somebody can act on.

```
# Design QA - settings-panel.png

| Category | Status | Evidence |
|---|---|---|
| Component states | N/V | 2 of 9 states in frame (default, error); no hover, focus, active, disabled, loading, empty or overflow evidence in one image |
| Contrast | FAIL | 3 of 5 pairs sampleable from solid fills; helper text #9B9B9B on #FFFFFF = 2.78:1 (needs 4.5:1) |
| Touch targets | PASS | Capture width stated (1440px); all 6 controls measure 44x44 CSS px or larger, with clear spacing between adjacent ones |
| Responsive | N/V | One capture at 1440px, nothing at or near 320px |
| Keyboard | N/V | A static image shows no focus order, no focus indicator and no trap |
| Copy | PASS | 7 labels and 2 buttons legible: sentence case, verb labels, icon and label agree; the visible error names the cause and the next step |

N/V = not verifiable from this input.

## Fixes

1. Helper text fails contrast - P0
   Before: #9B9B9B on #FFFFFF = 2.78:1, on all 4 helper lines under the form fields
   After: darken to #757575 (4.61:1), the smallest change that clears SC 1.4.3

**Verdict: FAIL** - 1 P0 issue (contrast). The merge is blocked until it is
closed or recorded as an accepted breach. It closes in this PR.
Coverage: 2/6 categories verifiable. Not verifiable: component states (a hover, focus and
disabled frame, or the CSS), responsive (a capture at 320px), keyboard (the CSS/JS or a
drivable URL). Contrast ended FAIL with 2 of 5 pairs unresolved - the meaningful-icon and
focus-indicator pairs need the CSS or a frame with a control focused.
```

Component states reads N/V with two states verified, because a category is only as checked
as its least-checked item. Contrast reads FAIL on one pair while two others were never
sampled - a found failure stands whatever else is missing - and it counts toward neither
`2/6` nor the not-verifiable list, so the verdict line names it separately. Two categories
were finished, three could not start, one found a failure before it finished: six.

## How it works

- Six categories run every time so coverage doesn't shrink to whatever the
  input happens to make easy.
- Evidence beats inference. Contrast is computed with the WCAG
  relative-luminance formula from real hex values, not eyeballed. Target
  sizes are read from CSS or measured against a stated viewport, never
  assumed.
- A category with nothing to check against is reported as not verifiable,
  with a note on what would unlock it - a gate that rounds uncertainty up
  to "pass" isn't a gate. The verdict obeys the same rule: every run reports
  `Coverage: <n>/6`, and one or more P0 issues anywhere comes back FAIL at any
  coverage. The count qualifies every other rung and leaves that one alone,
  because a P0 blocks the merge whether six categories were checked or one.
  With no P0: PASS needs all six categories actually checked and nothing found
  at any severity, a fully covered run carrying a P1 or a P2 comes back PASS
  WITH FOLLOW-UPS, a clean run with gaps comes back PASS WITH GAPS, a run with
  findings and gaps comes back PASS WITH FOLLOW-UPS AND GAPS, and an artifact
  that supports no category at all comes back NOT VERIFIABLE.
- Every category lands in exactly one of three places, so the three always
  add up to six: counted (every box resolved), not verifiable (nothing to
  check against), or failed but unfinished (one box already failed while
  others were never read). The third is named on the verdict line with what
  is missing, because a failure found early is real but does not make the
  category checked.
- The same rule holds one level down, inside a category. Nine states and five
  contrast pairs roll up to a single status cell: any failure makes it FAIL,
  anything left unseen makes it not verifiable, and PASS means every item in
  it was checked and passed. The evidence column names the split - two states
  read, seven invisible - so a partly inspected category can't reach the
  verdict line looking like a clean one.
- Every failure gets a severity tag: P0 for a binary WCAG 2.2
  success-criterion breach, P1 for a real gap that isn't a legal-grade
  breach, P2 for polish. Only P0 forces the verdict to FAIL. Each of the nine
  component states maps to a tag, so a missing hover or disabled rule cannot
  be reported in the table and then quietly dropped from the fix list, and
  anything the map doesn't cover is P1 rather than an invented P0.
- Fixes follow a Before/After shape: Before is the specific, observable
  problem; After is a change implementable in under an hour. Where the real fix
  is larger, which a P0 inside a third-party component often is, After states
  the real fix at its real size instead of a workaround that fits the bound.
- FAIL blocks the merge, and the line says what unblocks it: every P0 closed,
  or the ones that cannot close here recorded as an accepted breach with an
  owner and the real fix. The gate does not decide whether to accept one - it
  decides that the record exists and still reads as a breach. A P0 is never
  unblocked by shrinking its fix to a workaround or by re-tagging it P1.
- A supplied design-token file is checked against first, ahead of generic
  heuristics.
- The full checklist stands alone as a manual reference:
  [references/qa-checklist.md](references/qa-checklist.md), including the
  contrast formula for hand computation.

## How is this different from just asking the model?

A bare "does this look okay" prompt returns a vibe, not a verdict - it
comments on whatever catches its attention and skips the rest, with no
fixed category list to keep it honest. It also tends to round an unclear
screenshot up to a pass instead of flagging what it can't check. This
skill pins six categories every run, forces a real contrast computation
instead of a guess, tags severity so a P2 note can't outweigh a P0
failure, and ends with one verdict line, not a paragraph to interpret.

## FAQ

**What should a design QA checklist include?**
At minimum: component states (hover, focus, active, disabled, loading,
empty, error), contrast against WCAG 2.2 SC 1.4.3 and SC 1.4.11, touch
target size against SC 2.5.8, responsive behavior at 320px width (SC
1.4.10), keyboard access and focus visibility (SC 2.4.7, SC 2.1.2), and
copy conventions. Those are the six categories this skill runs.

**How do I automate design QA?**
Point this skill at a PR's changed HTML/CSS files, or run it against a
staging URL before a release. It runs as a Claude Code skill;
`references/qa-checklist.md` also works as a manual gate with no agent
involved.

**What is the minimum touch target size?**
WCAG 2.2 SC 2.5.8 sets 24x24 CSS px as the minimum, with exceptions for
inline links and targets with an equivalent-sized alternative nearby. iOS
Human Interface Guidelines recommend 44x44pt for primary actions; Android
Material Design recommends 48x48dp - a legal floor and a usability bar,
not the same number.

**Can Claude check color contrast automatically?**
Yes, given two hex values - it applies the WCAG relative-luminance formula
and reports the exact ratio against the 4.5:1 (text) or 3:1 (large
text/non-text) thresholds. From a screenshot alone it only reports a ratio
it can state with confidence; ambiguous colors are marked not verifiable.

**Do I still need axe-core or Lighthouse?**
Yes, and they run in different places. Automated scanners are rule engines
against a rendered DOM: they catch missing alt text, unlabeled inputs, ARIA
misuse, and contrast on elements they can compute, and they run on every
commit without anyone deciding to look. What they cannot report is a state
that was never built, a tab order that follows the DOM but not the reading
order a person sees, or an error message that names the problem without
saying what to do next. Those are three of the six categories in this gate.
Keep a scanner in CI as the floor, and run this gate against the screens a
PR actually changes.

**What if a P0's fix takes longer than an hour?**
Then After says so and states the real fix. The hour bound in the fix shape
exists to stop "improve keyboard support" passing as a fix, not to decide what
gets reported, and P0 is the tag most likely to exceed it: a binary WCAG breach
is often structural. A keyboard trap inside a third-party widget is closed by
patching or replacing the widget, and a contrast breach carried by a
design-system token is closed in the token set and at every call site. Write the
real fix at its real size, and put any interim mitigation under it, labeled as
holding the line rather than closing it. What the shape will not accept is a
workaround small enough to fit the hour standing in as the fix, because the
verdict line directly below still blocks the merge on that P0 and the breach
would still be live.

The verdict line then names it, because a blocked merge over a fix nobody in
the PR can make is the one case where the two halves of the output have to be
read together:

```
**Verdict: FAIL** - 1 P0 issue (keyboard). The merge is blocked until it is
closed or recorded as an accepted breach. The trap is inside the vendor date
picker, so the fix is vendor-side and does not land in this PR.
```

Shipping anyway is a call the team makes, not one the gate makes. What the gate
requires is that it is recorded as an accepted breach - the criterion, the real
fix, an owner, and the mitigation if there is one - and that the record keeps
saying FAIL and P0, because a breach filed as a pass is a breach nobody tracks.

**Can I run it on a Figma design before any code exists?**
Yes, as a screenshot: export the frame and paste it in. It is then read like any
screenshot, so only static states are checked and anything the image cannot show
(hover and focus without a matching frame, keyboard paths, reflow) is reported as
not verifiable, with the frame or code that would finish it named. Export each
state you want checked as its own frame. A written description of a screen is not
enough to run the gate on.

**Can I run it on a screen recording instead of screenshots?**
Yes. A recording often shows what a set of stills cannot: hover, focus, loading
and error states as someone actually moves through the screen. Each state the
recording reaches counts as evidence for Component states and Keyboard, and the
report cites it by timestamp, the way it cites a screenshot by name. A state the
recording never reaches stays not verifiable, with the screenshot or code that
would finish it named. Contrast is the one place a recording is weaker than a
still: video compression shifts colors, so a pair is called only when it clears
or misses its threshold by a wide margin, and a pair close to the line stays not
verifiable until a still screenshot or the CSS gives the exact value.

**What if a PR changes several screens?**
The gate runs once per screen, so the report carries one table, one fix list and one
verdict line for each, headed by the screen's name. One table over three screens would put
a PASS earned on one screen beside a not-verifiable cell from another, with nothing saying
which screen either belongs to. Coverage stays per screen and is never added up: two
screens at 6/6 and one at 2/6 are not 14/18, they are one screen nobody finished. A
failure with the same cause on several screens keeps a fix line on each, and each line
points at the shared fix, so one change is not read as three. The report closes with one
line for the whole PR. If any screen's verdict is FAIL, that line says the PR is blocked
and names those screens. Otherwise it lists each screen's verdict and coverage, never one
word for all of them:

```
**PR verdict:** cart PASS WITH FOLLOW-UPS (6/6), checkout PASS (6/6), order
confirmation PASS WITH GAPS (3/6).
```

**What's the difference between this and a design review?**
This skill checks pass/fail criteria against fixed standards. A design
review judges subjective quality - hierarchy, polish, layout intent. Use
[design-review](https://github.com/humbleteam/design-review) for that second
kind of question.

## Related skills

Part of a 10-skill open-source kit for design teams by Humbleteam.

- [design-review](https://github.com/humbleteam/design-review) - structured UX critique with a 0-4 score, Before/After/Why fixes, and a citation for every claim.
- [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) - three distinct layout hypotheses as ASCII wireframes before any hi-fi work.
- [html-mockup](https://github.com/humbleteam/html-mockup) - census-first HTML mockups that match a reference screenshot: exact palette, item counts, component states.
- [extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) - pull palette, type, spacing, radii, and shadows from a URL or screenshot into CSS variables and JSON.
- [audit-design-tokens](https://github.com/humbleteam/audit-design-tokens) - find token drift in a codebase: raw hex values, off-scale spacing, near-duplicate colors.
- [design-handoff](https://github.com/humbleteam/design-handoff) - turn a finished mockup into a dev-ready spec: tokens, states, accessibility annotations, open questions.
- [accessibility-audit](https://github.com/humbleteam/accessibility-audit) - WCAG 2.2-grounded accessibility review with success-criterion citations and severity levels.
- [ux-writing](https://github.com/humbleteam/ux-writing) - interface copy that reads human: plain-verb microcopy rules and an AI-tell strip pass.
- [design-brief](https://github.com/humbleteam/design-brief) - extract a 5-bullet design brief from messy project inputs, with a gap report for what is missing.

## Who maintains this

[Humbleteam](https://humbleteam.com/) is a digital product design and AI-engineering studio: founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products for startups and enterprises in fintech, healthtech, sports, and AI, and we build AI infrastructure for design teams - agents, workflows, and skills like this one.

This skill is distilled from the internal playbooks we run on client work: the same checklists behind the case studies at [humbleteam.com/work](https://humbleteam.com/work), for clients like Tinder and Acronis.

- The full 10-skill kit: [Related skills](#related-skills) above, or all repos at [github.com/humbleteam](https://github.com/humbleteam)
- What we do with AI for design teams: [humbleteam.com/ai](https://humbleteam.com/ai)
- Design and AI writing: [humbleteam.com/blog](https://humbleteam.com/blog)
- LinkedIn: [linkedin.com/company/humbleteam](https://www.linkedin.com/company/humbleteam/)
- Talk to us: [hi@humbleteam.com](mailto:hi@humbleteam.com)

Issues and PRs welcome.

MIT - see [LICENSE](LICENSE).
