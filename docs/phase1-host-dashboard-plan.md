# We-Photobooth Pro — Phase 1 Event Management Dashboard

## Business model
Support multiple events managed by one host. The host can create, view, edit, and switch between events. Each event has independent details, appearance, guest QR settings, and album/print configuration.

## Development safety
- Work only on `feature/theme-library` in `shirlin-art/We-Photobooth-Preview`.
- Do not change the original `shirlin-art/We-Photobooth` repository.
- Do not merge into `main`.
- Preserve the existing camera, layouts, frame rendering, editing, download/share, Cloudinary album, QR sign, and print-station behavior.
- Keep event configurations isolated; changing one event must never silently change another event.
- No secrets, passwords, or private customer data in public theme JSON or guest URLs.

## Phase 1 scope
1. Host dashboard entry point, separate from the guest start screen.
2. Multiple-event list with a clear selected-event state.
3. Create a new event using safe defaults.
4. Edit and save each event independently: event type, names/title, date, tagline, theme colour, paper size, logo, and cloud album settings.
5. Event-specific appearance summary and link to existing frame/theme selection.
6. Event-specific guest QR generation and copy/print actions.
7. Event-specific album and print-station shortcuts.
8. A compatibility/migration path for existing single-event settings stored under `pbcfg2`, so current users do not lose their setup.

## Data and URL principles
- Introduce a versioned local event registry with a stable event ID per event and one selected event ID for the host dashboard.
- Keep the current `pbcfg2` configuration readable during migration; do not delete it until the migrated event has been verified.
- Guest URLs must resolve to one specific event configuration, using an event ID or a backward-compatible configuration payload as appropriate.
- Existing legacy guest URLs must continue to work.
- Keep public theme JSON limited to non-sensitive visual settings.
- Treat browser localStorage as local preview storage, not secure multi-device/cloud persistence.

## Not in Phase 1
- Password authentication, expiring access, or single-use QR enforcement (planned for the security phase and requires server-side enforcement).
- Full drag-and-drop visual frame editor (planned for the frame-designer phase).
- Host accounts, staff roles, cross-device synchronization, or a backend/database.
- Payment processing.

## Acceptance checks
- Dashboard can list and switch between multiple events.
- Creating or editing one event does not alter another event.
- Each event generates a guest QR/link that opens the correct event.
- Existing legacy guest links and `pbcfg2` setup remain usable.
- Existing custom theme query parameter and theme loader continue to work.
- Existing photo capture, edit, save/share, album, QR sign, and print station remain available.
- No secrets or private customer data are added to public theme files or guest URLs.

## Implementation approach
Implement incrementally on the preview branch. First establish and verify the event data model and legacy migration, then connect the dashboard UI and event-specific guest routing. Keep changes small and validate syntax and compatibility after each step.
