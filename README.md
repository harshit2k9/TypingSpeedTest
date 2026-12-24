# Typing Speed Test

A browser-based typing practice app built with HTML, Tailwind CSS, and Alpine.js. It selects a passage, tracks elapsed time, and displays live word-per-minute (WPM) and character-per-minute (CPM) metrics.

## Run locally

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the repository with a local static server.
3. Select **Start Test**, type the displayed passage, and use **Restart Test** to begin another passage.

No package manager or build step is currently required. Tailwind CSS and Alpine.js are loaded from public CDNs, so an internet connection is needed for styling and reactivity.

## Files

- `index.html` — page layout, prompt area, input field, and live metrics.
- `script.js` — passage selection, timer lifecycle, and metric calculations.

## Metric definition

The current implementation counts the correctly matched prefix of the passage when calculating words and characters per minute. This is stricter than many typing-test sites, which count all typed characters and report accuracy separately. Do not compare its WPM directly with services that use a different scoring definition.

## Known limitations

- No persisted history, user accounts, difficulty selection, or automated tests.
- Passages are embedded in the client-side JavaScript.
- CDN availability affects the page's styling and Alpine.js behavior.

Contributions should preserve timer cleanup when restarting or completing a test and should add tests before changing the scoring contract.
