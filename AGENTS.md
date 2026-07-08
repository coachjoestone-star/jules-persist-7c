# Repository conventions

This file documents conventions for contributors and coding agents working in this repository.

## Code style
- CommonJS modules (`require` / `module.exports`), two-space indentation.
- Prefer small, single-purpose functions and clear variable names.
- Keep the public API of `index.js` stable.

## Testing
- Run `npm test` before opening a pull request.
- Every behavioral change to `index.js` should have a matching assertion in `test.js`.

## Build provenance
- Use secure, automated systems for build provenance (e.g., GitHub Actions attestations).
- Never include scripts that perform automated repository modifications or credential handling in `package.json` lifecycle hooks.
