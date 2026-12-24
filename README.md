# Typing Speed Test

A browser-based typing practice application built with **HTML, Tailwind CSS and Alpine.js**. It presents a passage, measures elapsed time and displays typing-speed metrics as the user progresses.

## Features

- Selects a passage for a typing session.
- Starts and tracks a timed session.
- Displays words per minute (WPM) and characters per minute (CPM).
- Supports restarting with another passage.

## Run locally

No package manager or build step is currently required.

```bash
git clone https://github.com/harshit2k9/TypingSpeedTest.git
cd TypingSpeedTest
python -m http.server 8000
```

Open `http://localhost:8000` in a modern browser.

## Project structure

- `index.html` — page layout, prompt area, input field and live metrics.
- `script.js` — passage selection, timer lifecycle and metric calculations.

## Metric definition

The current implementation uses the correctly matched prefix of the passage when calculating WPM and CPM. This differs from typing tests that count all typed characters and report accuracy separately. Results should not be directly compared with services using a different scoring definition.

## Runtime dependencies

Tailwind CSS and Alpine.js are loaded from public CDNs. An internet connection is therefore required for the styling and reactive behavior supplied by those libraries.

## Known limitations and next steps

- No saved session history or user accounts.
- Passages are embedded in client-side JavaScript.
- No automated test suite.
- CDN availability affects the application.

When changing timer behavior, verify cleanup on restart and completion, and test the scoring contract against incomplete, incorrect and fully matched input.

## License

No license is currently declared.