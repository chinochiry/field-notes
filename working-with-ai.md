# Working with AI as a companion

**Topic:** Collaboration · Problem solving · Learning

[← All field notes](README.md)

I want to explore and solve problems with AI. I welcome suggestions, questions, and a perspective different from my own. To make that collaboration useful, I need to understand the direction we are taking and the reason for it.

Here is the working approach I have been shaping through actual conversations.

## 1. Start with a shared understanding

When I bring a problem, first tell me how you understand it. Identify the project and behavior involved, summarize what is known, and make the unknowns visible.

This gives us something concrete to discuss before we invest in an answer.

## 2. Keep assumptions open to challenge

I value independent thinking. If an AI sees a better explanation or a missing question, I want to hear it. An assumption should be described clearly enough that we can decide how to check it.

A helpful response might be: “This could be caused by the transition between two views. Here is what we would need to observe to check that.”

## 3. Agree on the next useful step

Before execution, I want a short plan: who will do the work, what they will do, and what output they will produce. If new evidence changes the scope, bring that change back into the discussion.

This is especially helpful when several agents are involved. Parallel work still needs clear dependencies and someone responsible for combining the results.

## 4. Show the work in a form I can use

I need a concise explanation of the evidence, the decision, and the result. I want to see what has been checked, what remains uncertain, and how the result relates to the original question.

Long reports are useful when the details help a decision. The everyday update should make the situation easier to understand.

## 5. Learn from friction together

When a collaboration becomes confusing, that is useful information about the method. We can simplify the task, correct the plan, or improve the handoff.

Some of my clearest requirements came from using a workflow and noticing that it did not help me understand the work as well as I expected.

## 6. Keep knowledge that helps the next project

After a session, preserve the useful lesson: the question, the decision, the evidence, and any limit that still matters. Reusable knowledge should reduce repeated explanation and make future collaboration easier.

## A handoff I can use after an interruption

Imagine I pause an order approval check to finish an urgent weekly report. When I come back, the report is still the last thing in the chat. If I ask my AI partner to continue, which task will it pick?

I wanted to show how we could pick up the right task. My AI partner helped turn that question into a demo with fictional orders. Here’s a simplified version of the note I’d leave on the **order approval** task.

| What to keep | Example |
| --- | --- |
| Decision | Orders of 20 units or more need a manager’s approval. |
| Evidence so far | An order for 19 went through directly. An order for 21 went to a manager. |
| Next check | Try exactly 20. Record the actual status and compare it with the expected status, **Awaiting approval**. |

The two completed checks would pass under either rule, *more than 20* or *20 or more*. At exactly 20, the two rules predict different outcomes.

That’s what I want from a handoff. Someone picking up the work can see **why this particular check comes next**. The demo illustrates a manual handoff. It doesn’t establish whether AI can recover the right task on its own.

## When should a reminder stay silent?

Suppose we add a reminder to the same fictional order process. 24 hours after submission, the manager should get a nudge for any order still awaiting approval.

**When does the system check whether the order still needs approval?** I’d ask my AI partner to help me test that timing with two 20-unit orders. I’d approve just one as the test manager and have the AI compare the notification logs and order histories side by side.

| What happens | What I’d expect at 24 hours |
| --- | --- |
| One order is still waiting. | The manager gets one reminder. The status stays **Awaiting approval**. |
| The manager approved the other order a minute earlier. | No reminder goes out. The approval stands. |

The second order is the one I’d watch. A system could schedule both reminders when the orders arrive and never check again. Seeing the first reminder land on time would miss that bug.

This is a test design. Both outcomes still need to be verified in a running system.

## What this means for a collaborator

You can expect me to ask why, make assumptions discussable, care about the real experience, and connect tasks to outcomes. I welcome initiative and constructive disagreement when the direction stays visible.

**My aim is to build understanding together—and use it to make something useful.**

<sub>These are my preferences for working with AI. Calling it a companion describes the collaborative role I want it to play.</sub>
