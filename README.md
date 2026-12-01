# Admin Dashboard

An internal dashboard prototype for daily operations: mail, orders, tasks, reviews, support, billing, and settings in one interface.

The app is a front-end demonstration backed by mocked data. It focuses on fast navigation: a collapsible sidebar, contextual breadcrumbs, a global search with keyboard navigation, and URL-synced filters so a filtered view can be reloaded or shared.

## What it does

- Dashboard with range, team, and search filters kept in the URL.
- Mail view with folders, message list, and search.
- Orders, tasks, reviews, and support views with their own filters.
- Global search across sections, mail threads, tasks, support entries, reviews, and people, with keyboard navigation.
- Keyboard shortcuts: `Ctrl/Cmd + K` focuses search; `G` followed by `D`, `M`, `O`, `T`, `R`, `S`, or `P` opens a section.
- Route-level lazy loading with skeleton fallbacks, accessible dialogs, and visible focus states.

## Scope

Prototype with mocked business data. There is no real backend and no persisted user account. Server state is handled on the client, authentication is simulated, and UI state is kept separate from data state.

## License

Copyright (c) 2026 Ronan Chenu. All rights reserved. See LICENSE.
