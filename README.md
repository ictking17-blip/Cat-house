Locked game spec
Board
	• Portrait 9:16 fixed aspect ratio board (vertical).
	• 12 numbered nodes in a 4×3 grid.
	• Cat House node H at top center.
	• Each node has a circle (radius R).
Turn system
	• Turn-based.
	• Picker taps a target number for the opponent.
	• Drawer must draw from the current node to the selected target.
	• After a valid move: turn switches and current node becomes the target.
Drawing rules
	• Drawing uses offset pen cursor:
		○ Always on
		○ Adaptive
		○ Relative to screen (not direction)
	• Drawing can go anywhere inside the board (boundary allowed).
Valid move rules
A move is valid only if:
	1. Start point is on the border of the current node circle (within tolerance).
	2. End point is on the border of the target node circle (within tolerance).
	3. Path must not enter any node circle (numbers or cat house), except:
		○ start node allowed only at the very beginning (exit area)
		○ end node allowed only at the very end (enter area)
	4. Path must not cross any previous line segment.
	5. Path must not touch/enter other numbers while drawing.
Cancel / undo
	• If the drawer lifts finger before reaching the target border → cancel attempt (no move saved).
No possible move
	• If a target is impossible: end match as draw (v1).
	• Practical v1 approach: a button “No move possible → Draw”.
Win
	• When the last remaining number is connected, that same player must connect back to H to win.

Tech choices (locked)
	• Build as plain HTML/CSS/JS first (free, beginner-friendly).
	• Host on GitHub Pages.
	• Online later with Firebase:
		○ Anonymous Auth
		○ RTDB
	• Online feature: both players see live drawing.
		○ Slight delay acceptable (Option A).
		○ Live stroke stored using Replace mode.
		○ Live stroke shown in final color immediately (your choice).
	• Fixed board only (no zoom/scroll).

The coding plan (do it in this exact order)
Phase 1 — Setup (GitHub Pages)
	1. Repo files in root:
	• index.html
	• style.css
	• app.js
	• README.md (paste this plan)
	2. Enable GitHub Pages:
	• Settings → Pages → Deploy from branch → main → /root.
Stop condition: You can open your game link on phone and see a blank canvas page.

Phase 2 — Offline prototype (the most important phase)
Goal: One complete match works locally without Firebase.
	3. Canvas + 9:16 board rectangle
	• Canvas fills screen.
	• Compute a centered boardRect with fixed 9:16 ratio.
	• All coordinates should support:
		○ normalized (0–1 inside boardRect)
		○ pixel conversion (for drawing)
	4. Draw board
	• Cat House H circle at top center.
	• 12 number circles in 4×3 grid.
	• Tap detection for selecting a number (highlight target).
	5. Offline turn flow
	• Fake two players locally:
		○ show “Picker” and “Drawer”
	• Picker taps target.
	• Drawer is the only one allowed to draw.
	6. Offset pen cursor (always on + adaptive)
	• Finger point (fx, fy) → pen point (px, py):
		○ default dy = -55
		○ if fy < 90 then dy = +55
		○ if near left edge dx = +25
		○ if near right edge dx = -25
	• Clamp pen point inside boardRect.
	• Show pen cursor at pen point.
	7. Drawing system
	• Collect pen points while dragging.
	• Sample points (store only if moved ≥ ~8px).
	• Render smooth curve (quadratic) for visuals.
	• If finger lifts before reaching target border → cancel.
Stop condition: Drawing feels controllable on phone and target selection works.

Phase 3 — Offline rules engine (validation)
Goal: Accept/reject moves correctly every time.
Put these in pure functions (no UI/Firebase).
	8. Validation order (must follow this order):
	9. Target selected?
	10. Start on current circle border (tolerance T)
	11. End on target circle border (tolerance T)
	12. Node collision:
		○ path segments must not enter any circle
		○ exceptions: allow start circle at beginning, end circle at end
	13. Crossing:
		○ new segments cannot intersect any previous segment
	14. On valid move:
	• Save to moves[] (store points + segments).
	• Update currentNodeId = targetId.
	• Remove target from remaining numbers.
	• Switch turns.
	10. Win logic:
	• When remaining numbers are empty:
		○ next required target is H
	• If valid connection back to H → win screen.
	11. Draw logic:
	• Add button “No move possible → Draw”.
Stop condition: You can play a full game offline with correct rules + win.

Phase 4 — Online multiplayer (no live drawing yet)
Goal: stable rooms and synced official moves.
	12. Add Firebase Anonymous Auth.
	13. Lobby:
	• Create room → invite code.
	• Join room → enter code.
	14. Sync room state:
	• players
	• turn
	• currentNodeId
	• selectedTargetId
	• moves
	15. Host-authoritative:
	• Only host commits official moves/state.
	• Drawer sends a move request.
	• Host validates using the same engine.
	• If valid → host writes into moves.
	• Both clients render moves.
Stop condition: two phones can play online with final moves syncing correctly.

Phase 5 — Live drawing (your requested feature)
Goal: watcher sees drawing with slight delay.
	16. Add liveStroke (temporary):
	• Drawer overwrites every ~100ms (Replace mode):
liveStroke = { byUid, fromId, toId, pointsNorm }
	• Watcher listens and draws it in the normal line color.
	• On finish:
		○ host validates and commits to moves
		○ clear liveStroke
	• On cancel/invalid:
		○ clear liveStroke
Stop condition: watcher sees live drawing and final committed move matches.

Phase 6 — Release readiness (later)
	17. Secure RTDB rules (no open read/write).
	18. Disconnect handling (onDisconnect).
	19. Rate limits / abuse prevention + room cleanup.
	20. Wrap into APK with Capacitor + Android Studio only after stable web.

Constants (good starting defaults)
	• Node radius R = 20px (small)
	• Border tolerance T = 10px
	• Line width = 3px (thin)
	• Sample distance = 8px
	• Live stroke update interval = 100ms

Your “do not break” workflow (because you rely on AI)
	• Keep layers separate:
		○ engine/ validation only
		○ input/ pointer + offset only
		○ render/ drawing only
		○ net/ firebase only
	• Work in a testing branch, keep main stable.
	• Add one feature at a time and test on phone after every change.
