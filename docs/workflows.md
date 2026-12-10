# Cases from real sessions

These come from the agent's development sessions on the game, summarized and
stripped of game content.

## 1. Gray screen in the build, fine in the editor

**Report:** the tester build stayed on a gray screen after the Unity logo.

**What happened:** the agent traced it to the build's first scene, an empty one
left over from project creation. Play mode in the editor started directly in the
game scene, so the bug never showed there.

**Fix:** only the game scene is in the build, and the build script now refuses to
build if it is not first. The agent launched the new build and checked its log
before delivering it.

**Why it matters:** turn a bug into a check that stops it from coming back.

## 2. A new 3D prop

1. The agent has a 2D reference image made with Gemini and sends it to me.
2. It states the Meshy credit cost and the current balance, and waits.
3. After my approval, Meshy generates the model.
4. The agent imports it into Blender to check and adjust it, then into Unity.
5. It takes an in-game screenshot, checks the console, logs the spend and commits.

**Why it matters:** rejecting a 2D image costs much less than rejecting a 3D
model.

## 3. Visual glitches on characters and buildings

The agent first wrote audit scripts (C#, run through the Unity CLI) to list what
was wrong across the scene, then fix scripts for what the audit found.

**Why it matters:** an audit covers every object, not only the one in the
screenshot.

## 4. "What depends on this?" before touching a core mechanic

For a script at the heart of the gameplay, the agent asked the code graph which
other scripts were linked to it: tools, progression, scene events and the debug
menu. Some links are inferred by the graph, so they are worth confirming in the
code.

**Why it matters:** the list of things to retest comes before the change.

## 5. Frame rate drop

**Report:** the frame rate collapsed during one sequence.

**Cause:** the whole terrain was repainted every frame.

**Fix:** repaint it progressively and use a much lighter texture for the large
background object.

## 6. A build for testers

- native code (IL2CPP) and no debug symbols in the zip
- debug menu reduced to what testers need
- a separate save file, so testing never touches the developer's save
- a short read-me inside the zip, and a check of the zip's contents
