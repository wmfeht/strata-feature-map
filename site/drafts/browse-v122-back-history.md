---
proposed: {page: reference/keyboard-navigation.md, section: Returning to a visited directory}
nodes: [browser/navigation/back-history]
reason: The Back button's back-history popover (right-click, press-and-hold, or Menu/Shift+F10 on Back in List and Icons) shipped in v1.2.2 and has no node entry in pagemap.yaml. Add browser/navigation/back-history to reference/keyboard-navigation.md in pagemap.yaml and merge under "Returning to a visited directory".
release: v1.2.2
---

### Back history menu

In List and Icons (in browser windows and the file chooser), when a tab has back
history, right-clicking the **Back** button, holding it down, or pressing **Menu** or
**Shift+F10** while it has focus opens a **BACK TO** popover directly below **Back**
without navigating or opening a context menu. In a fresh tab with **Back** disabled,
none of these gestures opens a menu; **Back** still carries the accessible description
**Right-click, hold, or press Menu / Shift+F10 to list the back history** (naming the
current binding).

The popover lists the tab's 50 most recent back entries, newest first (older entries
remain reachable by stepping with **Back**). Each row shows the folder name over its
dimmed path (`~` for Home and paths under it), with the name as its accessible name
and the path as its accessible description. Lists taller than 400 px scroll, keeping
the focused row in view while navigating with arrows or vim focus keys.

Choosing an entry jumps directly to it in one step and moves the folder you left plus
any skipped entries onto Forward history. A plain click on **Back** still goes back
one step, and releasing after holding **Back** open stays in the current folder.
**Escape** or **Backspace** closes the popover.
