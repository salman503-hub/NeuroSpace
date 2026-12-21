# NeuroSpace Premium | Virtual study room

[Open the live application](https://neurospace-study-ue.vercel.app/) · [Download the project](https://github.com/salman503-hub/NeuroSpace/archive/refs/heads/main.zip)

A browser-based HCI and Computer Graphics mini project. The 3D room and the toolbar are two routes to the same study tools. No account, build step or external asset server is needed.

## Launch

Extract the source ZIP and open index.html in a browser with WebGL enabled. All assets are embedded. A local server is optional.

## Guided demo

1. Enter the room. Drag to orbit, right-drag to pan and scroll or pinch to zoom. Arrow keys and +/− also move the camera. Escape returns to the desk. H hides the interface.
2. Select the laptop, add a task, and click its name. The checkbox records completion separately.
3. Choose Timer, then 30s demo and Start. The demo leaves study totals unchanged. The standard focus session is 25 minutes. Custom sessions accept 1–180 minutes. Breaks last 5 or 15 minutes.
4. Click a book to see its category and study prompt. The 53 numbered volumes use six sample topics. Use Notes to write and Board to draw. Test Undo before leaving the board.
5. Toggle the lamp and adjust its brightness. Choose Customize for room materials, daylight, weather, artwork and desk finish. Reset room preserves study records.
6. Try Study Mode for warm lighting and fewer distractions. It temporarily overrides weather and lighting. Switch it off to restore the previous scene.
7. Open Sounds, select a soundscape and press Play. Audio is synthesized locally and starts silent. Try the mute and volume controls. Click the wall clock for local time or move the chair through Objects.

## Architecture

The four script blocks inside index.html contain the bundled Three.js engine, the 3D scene, study tools and interaction handlers. CSS, fonts and licence notices are embedded. The docs directory contains a standalone copy for optional Pages hosting.

The nsStudy localStorage entry holds tasks, notes, board image, totals and preferences in the current browser. No cloud sync. Timers stop on reload. Clearing browser data can remove work. The room uses stylised procedural geometry. Test performance on the presentation laptop. If rendering fails, check WebGL and hardware acceleration.


## Hosting

The root index.html is deployed directly to the neurospace-study-ue Vercel project. Redeploy after changing files. The live application requires no user account.
