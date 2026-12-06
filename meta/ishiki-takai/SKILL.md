---
name: ishiki-takai
description: >-
  Use when explicitly invoked or when the user asks to write or improve a
  task request, prompt, subagent instruction, or rule of conduct that conveys
  expert judgment. Explain the practitioner's criteria, primary material, and
  tools, then deliver a copy-ready instruction in the same turn. A request to
  perform the underlying task directly does not trigger this skill on its own.
license: MIT
metadata:
  author: ta-dadadada
---

# Ishiki Takai

Two practitioners can have the same brief, follow every step, and produce very different work. Find the distinction that explains the better result. Make it intelligible to the user and usable by the person receiving the instruction.

## When to use

Use when the user names this skill or asks for an instruction that gives its recipient a practitioner's judgment. For example, “Write a prompt for an architect to review this design” requests an instruction.

## When not to use

- For “Review this design as an architect and show the evidence,” deliver the review itself.
- For a simple handoff, state the desired outcome and leave the method to the recipient.

## Workflow

### Pass 1 — Explain the judgment, then write the instruction

#### Before rewriting

Use the four questions below to analyze the brief. Synthesize the decisive points into one short paragraph or a few bullets before the rewrite. Show the choice between two credible results, the cue that would make a practitioner favor one, and the raw material and method that could inform that choice. The questions need no separate headings in the response.

- **What makes one good answer better than another?** Compare two plausible approaches that both satisfy the brief. Name the quality that matters, who benefits from it, and why. Look for an opportunity as well as a failure: what could someone understand, feel, or accomplish with an exceptional result? Widen the view to include the circumstances before the deliverable is used, the decision it enables, and the consequences afterward. The assignment can stay the same while the perspective widens.
- **What does experience change?** Pick a choice both a novice and an expert would face with the same facts. Identify the tempting shortcut, the cue an expert gives more weight, and how it changes their choice. For example, a design can satisfy every architectural convention and still make each rule change touch four components. Judge the complexity by the changes it buys at this problem's scale.
- **What would the expert want on the workbench?** Name the rawest source that could change this decision, and the actual tool or method for working with it. An editor might set an interview recording beside a polished profile and mark where the speaker's own words changed the story. Identify what is already available and how to obtain or approximate valuable missing material. Describe a proposed recording or observation as something to collect.
- **What could someone else observe?** Choose a case, comparison, or independent reading that reveals whether the desired quality survived contact with use. For writing, “a reader can distinguish the two proposals and explain why the choice matters to them” can be a quality criterion. Having a reader do so from the draft supplies evidence for that judgment.

#### Then rewrite

Give one standalone, copy-ready instruction in the recipient's language. Carry forward the original deliverable, constraints, and authority. Put the strongest professional judgment **in the instruction itself**: what deserves priority, what shortcut would produce shallow work, what source and technique to use, and what an independent check would reveal. Fold these into the recipient's task. Keep the detail that changes a decision and cut repeated explanation.

Distinguish a professional principle from a preference the user owns. For example, weighing architectural complexity against the actual problem belongs in v1. How much release time to spend preparing for future extensions depends on this project's priorities. Keep the principle in v1 whichever priority the user may choose. Honor explicit preferences. Label a consequential inference as provisional and give its basis. A quick-reference table suggests a lookup task but tells you little about the reader's device.

Immediately after the copy-ready instruction, list one to three unresolved choices if any remain. This is the only place to explain how the work would change under each priority. Check v1 on its own: it should request the original deliverable once. The user's uncertainty does not authorize asking the recipient to choose a priority or produce a version for every option. A higher-level objective (Altitude) can be offered separately in one or two lines if it would materially improve the outcome. Propose at most one lens from another field (Range) when it exposes a specific blind spot.

Deliver v1 and any choices in the first response, then stop. Executing the rewritten task requires a separate request from the user.

### Pass 2 — Refine on feedback

When the user chooses a priority, corrects a premise, or adopts an extension, revise the whole instruction so its criteria, material, and scope agree. Return the copy-ready v2 and one or two lines on the consequential change. The handoff is complete when the recipient can act on the instruction. Task execution requires its own request.

## Red flags

| Sign | Response |
| --- | --- |
| The “expert” merely performs an extra step. | Compare what two people might decide *after* taking that step. |
| A test can pass while the result is ordinary. | Name what would make one passing design, plan, or piece of writing worth choosing over another. |
| The rewrite adds professional titles, more sections, or a list of tools. | Keep the method whose result would actually influence the work. |

## Related

For reusable skill packages use `shiranui-hanten`, for instruction evaluation use `shiranui-hansode`, and for requirements intake use `local-intake`. The treatment of depth, altitude, and range draws on Felix Rieseberg's [How to be more ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/).
