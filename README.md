# NeuroSpace

[Open the 3D study room](https://neurospace-study-ue.vercel.app/) · [Download the source](https://github.com/salman503-hub/NeuroSpace/archive/refs/heads/main.zip)

NeuroSpace is a Human–Computer Interaction and Computer Graphics mini project. A student can select a task on a virtual laptop, start a focus session and draw on a whiteboard while the timer runs. The bottom toolbar provides another way to reach the same tools.

## Run locally

Extract the source ZIP and open index.html in a desktop browser with WebGL enabled. Three.js is embedded, so no package installation, account or network connection is required. For a local HTTP origin, run `python -m http.server 8000` in the extracted folder and open http://localhost:8000.

## Classroom walkthrough

1. Drag to orbit, scroll to zoom and click the laptop. Select a task by its name. The checkbox marks it complete.
2. Press Escape, choose **30s demo** and start the timer. A normal focus session takes 25 minutes.
3. Open the bookshelf to write a note. On the whiteboard, draw a line and try Undo. Escape returns to the room.
4. Click the headphones to mix rain and music. The lamp switches the desk light. The top controls change weather and time of day.
5. Review the completion panel. Only completed 25-minute sessions increase focus totals and grow the plant. Breaks last five minutes.

## Implementation

The second script in index.html contains the application. Three.js builds the scene from primitives and canvas textures. The frame loop interpolates the camera, updates the clock and animates precipitation. Raycasting maps pointer input to named meshes. HTML controls, Canvas 2D and Web Audio provide the tools.

The browser stores tasks, notes, board image and totals under `nsStudy` in localStorage. Data stays in the current browser and origin. File URL storage may vary. Refreshing cancels the active timer. No cloud sync or shared accounts.

## Checks and limitations

Test on desktop first. If the scene cannot start, check graphics acceleration and WebGL support. Small screens and assistive technologies require further evaluation. Confirm that a drawing survives reload, deleting a task asks for confirmation, and demo sessions leave totals unchanged.

## Deployment and attribution

Serve index.html as a static site without a build step. The current Vercel deployment was uploaded directly. Redeploy after editing the source. The bundled Three.js library is covered by [its MIT license](THREE-LICENSE.txt).
