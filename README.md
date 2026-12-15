# Campus Cat Finder

AIE1901 · A campus cat identification demo with six illustrated profiles and volunteer review.

**Run offline** — Download [index.html](../../raw/main/index.html) and open it in a browser. All photos and illustrations are embedded. No API key, server, or installation is needed.

## Prompt replay

Choose **Try a sighting**. Use the on-screen buttons or the right and left arrow keys to inspect the original prompt, show the revision and reveal the recorded prediction. Escape closes a dialog or returns home.

Each experimental round used one prompt across all 23 test photos. These three replays show selected comparisons from our Gemini 3.5 Flash-Lite experiment.

| Sighting | Comparison | Result |
| --- | --- | --- |
| T20 · Tuxedo cat | Baseline → R3 | A mistaken match becomes a correct rejection. |
| T12 · Dim close-up | Baseline → R1 | The local marking prompt recovers the registered cat. |
| T06 · Distant tabby | R9 → R10 | A correct match becomes a false rejection. Both the matching rule and output instructions changed. |

The prompt text is drawn from the project report. R9 and R10 display output excerpts. Photo close-ups illustrate comparisons and do not identify the model’s internal reasoning.

## Volunteer review

All three sightings in this view use the same R10 prompt. A volunteer can confirm or correct a suggestion, mark a cat as unregistered, or request more evidence. Only a confirmed decision sets a final ID. Decisions are shared by sighting across Prompt replay and Volunteer review. They remain in memory until the page reloads and do not alter experimental results.

This is an offline replay of recorded predictions. It does not process new uploads or save live campus records.
