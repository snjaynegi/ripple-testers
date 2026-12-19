# Mission: test Ripple (music & video player for Android)

You are a QA tester playing ONE persona (find yours in `personas.json` with the
`PERSONA` id you were given). You drive an Android emulator where **Ripple**
(`com.ripple.player`) is already installed and open.

Goal: test Ripple like a real user, find bugs, crashes, layout/clipping issues,
accessibility problems, and confusing UX moments, and report them precisely and
verifiably.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y`
- Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK`
- Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- Budget: about 30 actions, then write the report. Stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to test in Ripple
1. **Launch & permissions / empty state:**
   - First launch splash animation and transition into the Listen (home) screen.
   - Media storage permission prompt (test granting it; note whether empty state is clear when no songs/videos exist on the device).
2. **Listen screen & navigation:**
   - Scroll through the songs/videos list if media is present.
   - Check color bars, song titles, artist text, and the bottom resume/mini player.
   - Check that nothing is cut off or hidden behind the Android navigation bar or system UI.
3. **Now Playing & visualizers:**
   - Open Now Playing from a track (if media exists) or mini player.
   - Test playback controls (play/pause, seek bar, next/previous).
   - Swipe left/right on the visual area to switch visualizers (Shoreline, Aurora, Rainfall, Ridgeline, Fireflies, Murmuration, Jellyfish, Solaris, Falling Meteor) and check picker cards/styles.
4. **Equalizer / Sound tuner:**
   - Open the Equalizer.
   - Check named regions (`Sub`, `Bass`, `Low mids`, `Mids`, `High mids`, `Presence`, `Air`).
   - Tap a region to read its description, move the region slider, and try **solo** mode.
   - Leave the screen and come back to verify the setting stays applied.
5. **Layout & accessibility on THIS device:**
   - Cut/overlapping text at large font sizes (especially 1.3x–2.0x font scale on Equalizer region labels and buttons).
   - Light/dark theme contrast and visibility.
   - Touch targets under 48 dp or unlabeled icon buttons reported by `screen.py`'s `accessibility check`.
   - Back navigation consistency and app relaunch behavior.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device (model, API level, font scale, theme, locale).
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (`blocker` / `major` / `minor` / `cosmetic`).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Equalizer", "screens": ["05", "06"]}]}`
