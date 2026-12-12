---
description: >-
  A lightweight tool to explore and annotate source code. It helps you build a
  concise short-term mental model. Check out the starting guide and give it a
  try.
---

# Code annotation

Developers often keep TODO lists scribbled in notebooks or tucked away as comments in the code. These notes capture reminders to check alternative designs, guesses for potential causes of a bug, and delayed unit tests and refactorings.

Over time, though, these memos tend to drift. Some end up being wrong due to misleading assumptions. Others loose meaning as the code changes. A few become key hints and drive the change.

This tool is a container for your working notes, designed to enable a seamless code navigation. It lets you attach notes to blocks of code, just as easily as you can remove them. And it tracks your exploration journey.

## Short-term planning

Whether you’re preparing a prompt for an AI agent or weighing options for a code change, working on a large codebase involves frequent short-term plans. Developers spend most of their time exploring, drawing boundaries, following control flows, and setting pins.

They need to validate their initial assumptions. And even then, their decisions, constraints, and requirements, being unstructured and interdependent, must be expressed through the right tools to the machine.

It’s a round-trip process: developers shape the code then the code reshapes their understanding.

IDEs, compilers, and tests enforce logical consistency, but only after you’ve formed a mental model of what already exists and what needs to change. This tool steps in there. It helps structure your thinking from the very start of exploration.

By mirroring your thought process, it ensures that what eventually lands in source files or inside an AI prompt reflects what’s actually on your mind.

## Exploring in-context

A source file opened in the context of a well-specified task feels different from the same file opened in a vacuum. Context shapes perception.

That’s one reason continuous design is challenging. It’s also why design is done separately in the last phase of TDD, with a fresh and an unbiased mind. Decisions made during a code change can be perfectly reasonable in the moment. They change the behaviour and they keep things that change together next to each other. Yet, they still make future changes more difficult.

Designing can feel like sketching a room by touching its furniture in the dark. Good design emerges through frequent and small discoveries.

Code blocks have implicit and explicit inter-dependencies. Explicit dependencies mean imports, calls, usages, etc. Implicit dependencies include naming similarities, conceptual grouping, overlapping meanings, and frequencies of usages. This tool s built to help you surface both.

“Expand the context” is the main interaction. Every click reveals more of the surrounding structure. The result is an exploration experience that mirrors how understanding actually develops: incrementally, context by context.

The source file viewer is read-only. Clicking on a token opens a focused view showing both its semantic and literal usages. Selecting one of those usages takes you deeper into its context—where the relevant code is highlighted, along with its parents and neighboring blocks, while unrelated parts collapse out of view.

As you move, your navigation history is recorded, allowing you to retrace your steps or branch into unexplored paths.

You can create notes by selecting a portion of code and attaching text to it.

Clicking a note brings its associated block into focus, again emphasizing its structural context. Related notes within the same file are highlighted as well, helping you see clusters of thought.

## Short-lived notes

Notes are disposable. They exist to support thinking in motion.

Ideas tend to emerge more frequently than code changes. This tool designed to start empty each session. Sessions are short, focused, and frequent: a meeting, a feature branch, a pair-programming session, or a code review.

During a session, you capture observations, assumptions, and questions as they arise. The resulting notes list becomes a lightweight reference for your immediate next steps. As your mental model solidifies, you’ll add fewer notes and remove more of the early.

When the task is done, clear the list. Start fresh next time.

## What’s next

We’re just getting started. This tool is currently in beta.

Check out our guide and subscribe to our newsletter to stay informed about updates, improvements, and upcoming features.

If you run into any issues, feel free to reach out to us directly or open an issue in the repository. We’d love to hear about your experience.

At the moment, this tool supports JavaScript-family source files only (`.js`, `.ts`, `.jsx`, `.tsx`, and `.vue`). More is coming. We plan to support more common languages in the next release.

Performance hasn’t been fully optimized yet, but that’s high on our roadmap, and improvements are coming.

The tool runs completely offline, and all notes are stored locally.
