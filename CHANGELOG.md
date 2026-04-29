
## [2.9.3] - 2026-04-29

- **Fix — `/todo` crash with null optional parameters**: optional `str` parameters in all 5 Google Tasks tool functions changed to `str | None` so Agno's schema validator accepts `null` from the LLM without raising a validation error.

## [2.9.2] - 2026-04-29

- **Refactor — sidebar agent cleanup**: `renderSidebarAgents()` now removes only dynamically-injected items (identified by `data-agent-id`) instead of trimming to a hardcoded count.

## [2.9.1] - 2026-04-29

- **Fix — Google Tasks tab disappears from sidebar**: `renderSidebarAgents()` trimmed the sidebar to the first 5 fixed items, removing the Google Tasks tab (6th). Fixed.
