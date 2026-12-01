# Conference Timekeeper

A single-page timer for keeping a conference day to time. Live at
https://wells-wood-research.github.io/time-management/

## Use

1. Paste the day's schedule, one session per line, then click **Apply** (or press Ctrl+Enter):

   ```
   10:00–11:00 · Eugene
   11:00–12:00 · Marta
   12:00–13:00 · Lunch
   ```

   Format: `HH:MM-HH:MM`, a separator (`·`, `|`, `-`, `:` or just a space), then the session name.
2. The big display follows your computer's clock. It shows the current session and the whole minutes left.
3. Use **−5 / −1 / +1 / +5 min** to move the schedule. Tick *Shift only the current & upcoming sessions* to leave sessions that have already finished unchanged.
4. Press **F** or click the button for fullscreen. The schedule is saved in your browser.

## Colours

| Session length | Green | Orange | Red (striped) |
|---|---|---|---|
| 60 min | 60–21 | 20–11 | 10–1 |
| 30 min | 30–21 | 20–11 | 10–1 |
| 15 min | 15–11 | 10–6 | 5–1 |
| 3 min | 3 | 2 | 1 |
| 1 min | first 20 s | middle 20 s | last 20 s |

General rule: red covers the final third of the session (at most 10 min) and orange covers the third before that (at most 20 min left).
A third of 5 min or more rounds to the nearest 5 min, and a third of 1–5 min rounds to the nearest whole minute.
Sessions under 3 min are split into exact thirds, measured in seconds. Red shows moving stripes and orange shows dots, so you can tell them apart without colour.

## Sounds

There are two sound styles, which you pick in the sidebar. The day-end fanfare and confetti are the same in both.

| When | Retro arcade (default) | Chimes |
|---|---|---|
| First session of the day starts | 8-bit "ready, set, go!" with a power-up zoom | rising two-note chime |
| A session ends | bouncy 8-bit "stage clear" jingle | cheerful arpeggio |
| Last session ends | brass fanfare + confetti | brass fanfare + confetti |
| Green → orange | cartoon "uh-oh!" | single soft ping |
| Orange → red | "red alert" klaxon, three rising whoops | short two-tone alarm |

All sounds are original and generated in the browser, so there are no audio files.

Browsers only allow audio after you interact with the page, so click anywhere on the page once after opening it.
A "Click anywhere to enable sounds" reminder shows until you do. Use the sidebar to turn sounds on or off, set the volume, and test each sound.
Editing or shifting the schedule never plays a sound.
