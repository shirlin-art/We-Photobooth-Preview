# We-Photobooth Pro — Phase 1 Host Dashboard

## Goal
Create one host-facing dashboard for managing one active event at a time, while preserving the existing photobooth guest flow and tools.

## Development safety
- Work only on `feature/theme-library` in `shirlin-art/We-Photobooth-Preview`.
- Do not change the original `shirlin-art/We-Photobooth` repository.
- Do not merge into `main`.
- Keep the existing camera, layouts, frame rendering, editing, download/share, Cloudinary album, QR sign, and print-station behavior working.
- Reuse existing event settings and storage where practical; avoid creating a second conflicting source of truth.

## Phase 1 scope
1. Host dashboard entry point that is clearly separate from the guest start screen.
2. Single active event overview and event status.
3. Event details management: event type, names/title, date, tagline.
4. Appearance summary and link to the existing frame/theme selection.
5. Guest QR settings entry point using the existing QR generator.
6. Shortcuts to the existing photo album and print-station settings.

## Not in Phase 1
- Multiple simultaneous events or customer accounts.
- Password authentication, expiring access, or single-use QR enforcement (planned for the security phase).
- A full visual frame editor (planned for the frame-designer phase).
- New backend/database services.

## Acceptance checks
- Dashboard is reachable from a host-only route/control and is not shown as a guest action.
- Existing event settings continue to save and load correctly.
- Existing theme query parameter and custom theme loader continue to work.
- Existing photo capture, edit, save/share, album, QR sign, and print station remain available.
- No secrets or private customer data are added to public theme JSON files.

## Implementation approach
Start with a small host dashboard shell and connect it to the existing event settings workflow. Add features incrementally and test each change before proceeding.
