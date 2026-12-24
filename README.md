# Focus Timer

A small, self-contained browser timer for focused work. This is a portfolio demo, not client work.

## Features

Choose a duration from 1 to 120 minutes, start or pause a session, resume it, and reset. A status message indicates progress and completion. The countdown uses a deadline to reduce drift while the page remains open.

## Run locally

Download `focus-timer.html` and open it in a modern browser with JavaScript enabled. There is no build step or external dependency.

## Notes

The timer does not persist across reloads and has no sound or desktop notification. Background tab scheduling may delay the visible completion message until the browser runs the page again.

## Testing

Manually smoke-tested in Safari: duration changes, start, pause, reset, invalid zero input, and a one-minute completion.
