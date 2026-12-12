---
description: I reimplemented the editor in canvas 2D.
---

# A canvas 2D editor

I  added a new editor implementation using canvas2d alonside the react implementation.

I’ll keep both implementations for now.

They're still simple. The advantage provided by the option that I can settle later for one of them outweighs the cost of maintaining them.

The editor is highly interactive and don't offer code text editing. Backgrounds and colors change frequently and span over random ranges of tokens.

They should be fast.

While virtual scrolling and using layers solves a great deal of the issues I’m concerned about, the heavy diff computations for simple changes in the model, the heavy computations on the main thread during relayouting and rerendering are still slow.

And thus the latency for responding to user interactions like click and selection for highlighting and enriching visible tokens, specially when combined with scrolling and resizing is problematic.

I want to take these away from blocking the main thread and to make use also of the off screen canvas.

No free lunches though, drawing the editor manually means implementing basic text behaviors like selections copy/paste, zoom, and find manually. It also means implementing scrolling behaviour manually.

I'll see where this takes me.

## What’s next

By now you must have a clear idea of where you want to use to this tool.

Being a lightweight tool, cheap to bootstrap, used for a short time, sparingly, and with a small scope, this tool shifts the focus from solving to exploring and evaluating, and from initiating a change to reorienting and driving it.

While the app is ready for use, it's still in its beta stage.

We do believe there’s a room for improving the editor and supporting more languages before a 1.0 release.

That being said, we’ll focus next on simplifying the navigation of large content, think tens of notes, hundreds of l usages, and big source files.
