# MindForge — Memory Training

A daily workout for working memory, recall and retention. MindForge is a single self-contained HTML file: open it in a browser and train. No accounts, no servers, no build step — exercises generate fresh practice material every session and all progress stays in your browser.

## Getting started

1. Download or clone this repository.
2. Open `src/index.html` in any modern browser.
3. Choose today's focus and press **Begin workout**.

A full workout takes about 12–15 minutes and contains six to eight short exercises.

## Workout modes

- **Mixed workout (recommended)** — alternates working-memory and long-term-memory exercises.
- **Working memory** — extra sequence and N-back drills.
- **Long-term memory** — extra learning, association and recall drills.

## Exercises

| Exercise | Category | What you do |
| --- | --- | --- |
| Reverse sequence | Working | Memorise a digit sequence, then enter it backwards |
| 2-back updating | Working | Decide whether each digit matches the one shown two turns earlier |
| Mental updating | Working | Keep a running total and apply operations in order |
| Dual N-back | Working | Track both grid position and letter simultaneously against N turns earlier |
| Learn & encode | Long-term | Study randomly selected fact pairs |
| Association & chunking | Long-term | Group a long number into chunks, then recall it |
| Memory palace | Long-term | Bind vivid objects to rooms, clear short-term rehearsal, then recall in shuffled order |
| Delayed recall | Long-term | Recall the facts you studied earlier in the workout |

Difficulty adapts slightly to your history: sequence length grows as your accuracy improves.

## Tracking progress

The **Your progress** panel on the dashboard tracks your practice:

- **Sessions · last 7 days** — sessions completed per day, shown as a bar chart.
- **Working-memory accuracy · 7-day** — per-day accuracy for working-memory exercises, with your all-time average kept alongside.
- **Long-term recall accuracy · 7-day** — the same 7-day view for long-term exercises.
- **Recent sessions** — your last five workouts with mode and overall accuracy.

Charts always show the rolling last seven days (today last), so older sessions age out of the view naturally while your all-time averages are preserved.

## Your data

- Everything is stored locally in your browser via `localStorage` — nothing leaves your device.
- **Reset history** on the dashboard deletes all stored sessions.

## Notes

- MindForge is a practice tool, not a medical assessment. Scores describe performance on these exercises, not a clinical measure of memory.
- Clearing site data in your browser deletes your history.
