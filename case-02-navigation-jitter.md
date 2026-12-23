# The interface moved. Was animation the problem?

**Topic:** Product investigation · UX · Verification  
**Context:** Navigation in my personal knowledge workspace  
**Status:** Desktop improvement reported; narrow-screen verification remained partial

[← All field notes](README.md)

## The situation

I had asked for lightweight animation in the interface. Design and implementation work had already been reported as complete, but a recording still showed an uncomfortable jump while moving between tabs.

The experience mattered more than the completion labels. I asked for a plan tied to the existing problem, with a clear path from investigation to implementation and review.

## What needed checking

It was tempting to treat the movement as an animation issue. That was only one possible explanation. We needed to check what the page actually displayed during the transition: did it briefly become empty, lose its project navigation, or rebuild the layout?

## The investigation and handoff

- **My contribution:** Identify the visible discomfort, supply the recording, question the apparent completion, and agree on the investigation and repair scope.
- **Technical contribution:** Reproduce the transition in a browser, sample its intermediate states, inspect the rendering sequence, and implement a scoped change.
- **Designer contribution:** Review the exact implementation and check whether the transition and navigation behavior met the agreed criteria.

The technical investigation reported an intermediate empty state: the current view was removed and a generic shell appeared while new data was loading. The repair kept the existing problem view and project context present until the next view was ready.

## What counted as a useful result

The review needed to check more than whether the transition looked smoother:

- The content should remain present during the transition.
- Project navigation and layout should stay consistent.
- The selected tab should match the URL.
- Back and Forward should continue to work.
- Screen sizes with incomplete verification should remain explicitly marked.

## Outcome and limits

**What would a screenshot of the finished page miss?**

My AI engineering partner sampled the page during a tab switch. In the reported trace, the content area was empty at 226 ms and 306 ms. By 398 ms, the requested tab was visible. A check at that last moment alone would have missed the problem.

| Reported check | What the reviewer saw |
| --- | --- |
| Engineering retest after the change | No blank content in 20 samples. The URL matched the active tab. Back and Forward worked. |
| AI design review on desktop | Content stayed visible and the layout held steady across 90 samples. |
| AI design review on a narrow screen | No blank content in 30 samples. Scroll behavior was only partially checked. |

Each sample was a moment during navigation. A single tab switch can produce several samples. These counts cannot tell us how often a user would encounter the bug.

## What I learned

A request about visual polish can uncover a state-management problem. The useful move was to connect the visible symptom to intermediate browser behavior, then review the same build against explicit criteria.

For future work, I want the handoff to explain what was observed, what changed, and where the evidence stops. That is more useful to me than a general statement that the UI is done.

**Evidence boundary:** This account summarizes my report and the technical/design results shared in conversation. The local recording, browser traces, and private artifacts are not published here, so readers cannot independently reproduce the result from this note alone.
