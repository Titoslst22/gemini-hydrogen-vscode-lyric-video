---
name: vscode-lyric-video-v1
description: Build an interactive 9:16 vertical lyric music video player and offline zero-lag MP4 exporter in the style of a Dark OLED 3D Macro-Camera VS Code TypeScript Editor. Use when the user asks to make a VS Code lyric video, code-editor music video, or 3D code-typing lyric animation from an audio file or words.json timestamps.
---

# VS Code Lyric Video

Build a self-contained, interactive 9:16 HTML5 Canvas lyric music video player and offline zero-lag MP4 exporter styled as a floating Dark OLED 3D Macro-Camera VS Code TypeScript editor.

## When to Use

- The user asks to create a VS Code lyric video, code-editor music video, or 3D code-typing animation from a song.
- The user uploads an audio file (`.mp3`, `.wav`, `.m4a`) with or without a `words.json` word-timing file.

## Workflow

### Step 1: Ask for Input Files First

Before writing any code or generating the player, stop and ask the user (in their language) for:

1. **The song audio file** (`.mp3`, `.wav`, or `.m4a`) - required.
2. **`words.json`** (word-level timestamp JSON formatted as `{"words": [{"word": "Token", "start": 0.0, "end": 0.52}, ...]}`) - optional.
3. **Song title, artist name, and preferred Dark OLED accent color** - optional (default to Dark OLED Pink `#ff2a85` or mood-adaptive Indigo-to-Crimson).

Wait until the user provides the files before proceeding:

- If the user provides **both** the audio and `words.json`, proceed directly to Step 2 and Step 3 using their exact timestamps.
- If the user **only uploads the audio file** without `words.json`, transcribe the sung lyrics and generate accurate word-level `words.json` timings, then display the lyrics to the user for verification before building the player. (If copyright rules block full lyric transcription for a commercial track, briefly explain and ask the user to upload `words.json` or paste the lyrics with timestamps.)

### Step 2: Map Lyrics into Compact TypeScript Code

Transform the confirmed word tokens in exact chronological order into clean TypeScript code:

- Wrap the sequence inside `export async function <camelCaseSongTitle>() {` and close with `return true;` and `}` at the end.
- **Preserve every word token in exact order** regardless of total song duration. Never drop words or invent extra lyric words.
- **Clean Contraction & Vocal-Stutter Handling:** Convert contractions cleanly (`"I'm"` -> `im`, `"I'd"` -> `id`, `"don't"` -> `dont`, `"won't"` -> `wont`, `"can't"` -> `cant`). Merge consecutive vocal stutters on a single pronoun (`"I'm", "I'm"` or `"I", "I", "I"`) into one clean identifier (`im` or `i`) spanning from the first stutter's `start` to the last stutter's `end`.
- **Adaptive Line-Wrapping Budget (`<= 28 chars` per line):** Keep every code line around 28 characters or fewer (including indentation) by wrapping longer lyric phrases across 2 to 3 short lines so every character, popup, and badge stays comfortably inside the zoomed 9:16 viewport without overflowing the right border.
- **Overlapping Vocals Rule:** Only route tokens into the bottom VS Code `TERMINAL` panel if backing vocals or a choir overlap simultaneously with a sustained main vocal line. Otherwise, keep all lyrics inside the main `.ts` editor and use the `TERMINAL` panel at the end strictly for clean sync status logs (`✓ Synced 100%`).

### Step 3: Build the Interactive 9:16 Canvas Player Directly

Render and open the interactive HTML5 `<canvas>` application directly in Canvas / live preview. Never output raw `.html` files or downloadable `.html` code unless explicitly requested.

Build the player (`9:16` vertical aspect ratio, native `1080x1920` resolution) with these exact layout, camera, and rendering mechanics:

1. **Strict Geometry Clipping & Boundaries:**
   - Apply `ctx.roundRect(editorX, editorY, editorW, editorH, 24)` and `ctx.clip()` on the offscreen `editorCanvas` so no text, IntelliSense dropdown, or `TERMINAL` panel ever bleeds outside the editor border.
   - Anchor the bottom `TERMINAL` panel flush with `editorY + editorH` inside the clipped editor window.
2. **Screen-Space Fixed Watermark:**
   - Draw the top-left dark translucent pill `Edit by gemini 4 Hydrogen` in fixed screen coordinates (`x = 40, y = 52`) after restoring the 3D camera transform so it never zooms or crops off-screen.
3. **Buttery-Smooth Line Transitions:**
   - Compute a continuous eased floating-point `smoothLineIndex` (`easeOutCubic` over `240ms`) so the active-line highlight bar slides smoothly between lines, the inverted OLED mirror reflection (`scale(1, -1)`) cross-fades cleanly (`220ms`), the cursor glides smoothly on carriage returns (`180ms`), and vertical scroll follows `smoothLineIndex` with exponential damping.
4. **Balanced 3D Macro Camera & Anti-Jerk Horizontal Tracking:**
   - Project `editorCanvas` onto the 9:16 stage using true 3D perspective (`perspective = 900px`), macro zoom (`1.28x` to `1.36x`), and continuous gentle gimbal motion (`rotateX` `8deg` to `15deg`, `rotateY` `-12deg` to `+12deg`, `rotateZ` `-3.5deg` to `+3.5deg`).
   - Lock horizontal camera focus (`camX`) near the center of the code block with heavy damping (`<= 18%` cursor influence) so the camera never jerks sideways when returning to column 1.
   - During the final 6 seconds, smoothly unwind tilt to `0deg` and zoom out to `0.94x` to reveal the full editor frame and slide open the bottom `TERMINAL` panel.
5. **Zero-Lag Performance & Neon Aesthetics:**
   - Never use per-frame `ctx.filter` blur. Pre-cache the pitch-black OLED backdrop (`#030205`), ambient radial phosphor glow, and static editor chrome onto offscreen canvases at startup, and simulate macro depth-of-field using fast distance-based opacity falloff from `smoothLineIndex`.
   - Render dark IntelliSense autocomplete dropdowns clamped inside editor bounds, and place inline diagnostic pills (`✕ Err: ...` / `⚠ Warn: ...`) at `lineEndX + 16px` so they never overlap code text.
6. **External Controls Outside the 9:16 Frame:**
   - Place all UI controls outside the 9:16 stage: `Load Audio` button (auto-binding uploaded audio when available), Play/Pause + timeline scrubber, `Sync Offset (ms)` slider (`-500ms` to `+500ms`), `Fullscreen Stage` button, and `Render MP4 (Zero-Lag)` offline frame-by-frame exporter (`720x1280 Fast HD` and `1080x1920 Full HD`) powered by WebCodecs (`VideoEncoder` + `AudioEncoder`) and `mp4-muxer` with `MediaRecorder` fallback.
