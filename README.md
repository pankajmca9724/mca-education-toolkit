# MCA Education Toolkit

A lightweight, offline-first collection of classroom utilities for computer teachers, students and training institutes. This independent project is not connected to any production MCA system.

## Features

- Attendance percentage and classes required to reach a target.
- Timed typing practice with gross WPM and character edit-distance accuracy.
- Weighted marksheet calculation and CSV export.
- Computer basics quiz and custom JSON quiz practice.

## Getting started

Download or clone this repository. Open `index.html` in a modern desktop or mobile browser. Keep `style.css`, `core.js` and `app.js` alongside it. No installation, dependencies, account, API key or backend is required. You may also serve the root folder with a static server.

## Custom quiz format

Paste an array into the custom quiz box. `answer` is the zero-based index of the correct option.

```json
[{"question":"Which is an input device?","options":["Keyboard","Monitor"],"answer":0}]
```

## Calculations and limits

Attendance assumes every additional class is attended and does not round the percentage before computing the target. Typing reports gross WPM (five Unicode code points per word) and `1 - edit distance / max(reference length, typed length)` accuracy; unfinished reference text counts as missing. This is a practice metric, not a certified typing-exam standard, and complex writing systems may contain multiple code points per visible character. Marks are combined by total marks, not subject-average percentage. The toolkit does not decide pass/fail or grades because institutes use different rules.

## Privacy

The application makes no network requests, has no analytics or persistent storage and uses synthetic examples. Data is held in the current page and exported only when requested. Avoid real student data on shared computers; exported CSVs remain on your device.

## Tests

With Node.js 18 or later installed, run `node --test core.test.js`. The tests cover calculations, input validation, CSV escaping and quiz validation. No packages are needed.

## Contributing

Report reproducible issues and propose improvements. Include steps and synthetic sample input, never confidential records. New calculation logic should have automated tests. Check the layout on both desktop and mobile before requesting review.

## License

MIT — see LICENSE. Initial version 1.0.0, developed with AI assistance. Please review and retain the license when redistributing the code.
