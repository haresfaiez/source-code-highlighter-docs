---
description: >-
  You can now explore commits, annotate code directly in comments, and visualize
  diffs in context.
---

# Code review

The speed of thought is faster than the speed of changing code.

But thinking is actually slower than the time it takes me to decide what to change and how to change it.

Changes expand and shrink the state space. That’s all the possible states a program can be in, every variable and its possible range of values. You can also think about it as all the possible pixel combinations on the screen while using a website or playing a game.

The limitations of LLMs can also be framed as state transactions. The amount of information in a prompt, combined with its context, should match the informational difference between the current state space of a program and its next one.

To keep the state in check, I refer to pair-programming and I change the code through small steps.

That being said, the changes most worth reviewing are often large. Bugs go unnoticed because those modifications touch a state space much larger than what we can hold in mind.

## Review context

Presentation matters because it shapes how we focus on a change.

A merge request preview shows a concise summary of the changes. That view offers a fresh perspective.

This tool adds navigation, search, and annotation to this view. Those features already existed in the last release, but I added a navigation bar to switch between the commits.

A common workflow is to start a session from the commits of a merge request. You can then navigate between commits and explore each change independently.

You can also select the first and last commit and explore all the changes in between at once.

## Annotations as reviews

Subnotes from previous releases have been repurposed as comments.

You can now select and annotate a piece of code, then save it as a comment under the focused note.

This keeps discussions short and informationally dense. Thoughts about changes are short-lived and meant to spark conversations or direct authors toward specific parts of the codebase.

The selection behavior remains the same: click, then drag and drop. You can now also select multiple parts of a source file for a single note. When the note creation input appears, you can simply ignore it and select another piece of code, or pin it and continue making selections.

I also added a shortcut for selecting an entire line at once. When hovering over a line, a checkbox appears, and you can check it.

## What’s next

I fixed a couple of bugs and added explicit session navigation in this release.

I haven’t improved the editor much yet. It’s okay, but still not fast enough.

The design philosophy of this tool remains the same despite the new additions. A whole screen is optimized around a single small piece of information (a diff, a note, …). And everything that matters is visible with little to no scrolling or menu opening needed to access deeper knowledge.

The app is still in beta and will remain that way until it supports more programming languages.

Try the new version on npm and let me know what you think.
