# Contributing to OpenKit

Thanks for considering a contribution.

## Adding a tool

1. Keep the tool focused on one task.
2. Prefer browser-side processing and avoid adding a backend.
3. Add the tool definition to `assets/js/tools.js` using the existing shape: `id`, `name`, `category`, `icon`, `description`, `render()`, and optional `init()` / `tip`.
4. Use unique element IDs and attach event handlers in `init()`.
5. Add clear error and empty-input states.
6. Test at desktop and mobile widths.

## Guidelines

- Keep the interface consistent with the existing dark theme.
- Do not collect, transmit, or store user input without a clear reason and documentation.
- Do not include secrets or API keys in client-side code.
- Keep dependencies minimal and document CDN dependencies.
- Make controls keyboard-accessible and label inputs.

## Pull requests

Describe what changed, how to test it, and any new external dependencies.
