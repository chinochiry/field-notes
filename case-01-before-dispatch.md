# When more agents stopped meaning more progress

**Topic:** Business analysis · Human–AI collaboration  
**Context:** My personal knowledge workspace  
**Status:** A working method refined through actual use

[← All field notes](README.md)

## The situation

I was exploring a workflow in which an AI coordinator could receive problems, involve specialist agents, and bring the results into a knowledge system. Several activities could happen at once: investigation, design, implementation, testing, and documentation.

The difficulty appeared when the activity grew faster than my understanding of it. I could see agents working, but it was hard to connect an activity to the original problem and the action I had agreed to. Some tasks described administrative follow-up while I expected work that would resolve the visible issue.

## The question I brought back

Before anyone starts, can I see what you think the problem is, what you are assuming, who will do what, and what each person will deliver?

I wanted space for the AI to contribute ideas. I also needed a shared plan that made those ideas understandable and discussable.

## How I broke it down

1. **Locate the problem.** Identify the project, the affected behavior, and the situation being reported.
2. **Separate knowledge from assumptions.** Show what the conversation establishes and what still needs investigation.
3. **Describe the actions.** Name the agent, its task, and the output expected from it.
4. **Show the sequence.** Explain which results unlock the next action and who will consolidate them.
5. **Discuss before dispatch.** Resolve feedback in the plan before assigning the agreed work.

## A small task contract

| Field | What it needs to answer |
| :--- | :--- |
| Problem | What happened, and why does it matter? |
| Context | Which project and behavior are involved? |
| Known / unknown | What do we know, and what needs checking? |
| Action owner | Who will do this work? |
| Action | What exactly will they do? |
| Expected output | What will they hand back? |
| Dependency | What must happen before the next step? |
| Summary owner | Who will combine the results? |

## One screenshot, two different questions

I reported a filter panel so narrow that it cut off the options. **Where else could someone run into this?**

The AI design and engineering agents reproduced the clipping on two screens. On a third screen, the panel opened at a usable width. The same button label turned out to be a poor predictor of the bug.

I wanted the team to be able to answer a second question after the repair. **How many of the affected screens now pass the same check?**

| Planned handoff | What I would ask for |
| :--- | :--- |
| Tester surveys the screens | List each screen and window width. Mark clipping, no clipping, or untested. Attach evidence for each failure. |
| Developer uses the list | Match each change to the affected screens and flag any still open. |
| Tester checks the repair | Repeat the original steps at the same widths. Pair each result with its earlier observation. |

We stopped the wider survey before we had a complete inventory. The two confirmed failures were a starting point. The total affected and the number fixed remained unknown.

One code change might fix several screens. That's why I would use the same list for discovery and retesting. It gives the person who reported the bug a way to see exactly what improved and what still needs attention.

## What changed

Through discussion, we made this sequence explicit: agree on the interpretation and plan, record it, turn each action into a specific assignment, and connect the work sessions and results back to those actions.

That is the method this case captures. It does not mean every agent or every part of the system consistently followed it. In fact, the gaps between the agreed workflow and actual use were what made the requirements clearer.

## What I learned

More parallel activity can increase coordination cost. A useful coordinator makes the work easier to understand and keeps new discoveries visible before they expand the task.

For my next project, I would start with a small, clear task contract and test it in real use before adding more workflow machinery.

**Evidence boundary:** This reflection comes from my direct conversations about the personal workspace. The private task history is not included, and no throughput improvement is claimed.
